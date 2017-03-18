
### Table of Contents
i. [Neato LIDAR](#neato_lidar)  
ii. [Algorithm Overview](#algorithm_overview)  
iii. [CAN Interface](#can_interface)

<a name="neato_lidar"></a>
## I. Neato LIDAR

**Last Updated:** 01/21/2017

_Based on information from [XV11 Hacking Wikispaces](https://xv11hacking.wikispaces.com/)_

#### 1. Hardware

The Neato LIDAR units that we have are the 5V models. The red wire is the
5V power supply, the black wire is the GND, the brown wire is the serial RX,
and the orange wire is the serial TX. These colors should be kept consistent
when extensions are added to the wires. Note that the RX wire is probably
optional in most cases, as there is not a need to send data to the LIDAR.

The unit should spin at approximately 240RPM (4Hz, or approximately 1440
degrees per second), which can be achieved for testing purposes by connecting
the motor to 3.3V. Eventually, a PID loop should be used for this. The LIDAR
outputs speed data.


#### 2. Software

The serial connection is 115200 baud, with the fairly standard 8 bits, no parity,
and 1 stop bit. This can be established in Arduino with `SerialX.begin(115200)`.

As the connection is 115200 bits per second, 12800 bytes per second can
be transferred. Data from the sensor arrives in packets of size 22 bytes, with
each packet containing data for 4 angles. As the sensor covers 1440 degrees
per second, transmitting angles 4 at a time using 22 bytes for this, it needs to
transfer 7920 bytes per second. This is possible with the baud rate that it uses.

The 22 byte transmission containing 4 angles is referred to as a packet. In
addition to the angle data, the packet includes an encoder reading and some
indexing bytes.

```
<start> <index> <speed_L> <speed_H>
<distance_L> <distance 13:8 + flags> <signal strength_L> <signal strength_H>
<distance_L> <distance 13:8 + flags> <signal strength_L> <signal strength_H>
<distance_L> <distance 13:8 + flags> <signal strength_L> <signal strength_H>
<distance_L> <distance 13:8 + flags> <signal strength_L> <signal strength_H>
<checksum_L> <checksum_H>
```

The `<start>` byte is `0xFA`. This can be used to locate the beginning of a
packet. Note that while this works in almost all cases, there is a small chance
that it will lead to errors on the first packet if distance happens to be `0xFA`.

`<index>` is the index of the packet. There are 90 packets, beginning with
0xA0 and ending with `0xFA`. The index can be converted into the first angle
by the calculation `(<index> - 0xA0) * 4`, and this will be an angle aligned
with "forward" on the LIDAR.

`<speed_L>` and `<speed_H>` provide the current rotation speed of the LIDAR.
This can be used to adjust the LIDAR motor voltage in order to maintain
240RPM more precisely. The speed can be calculated by

```c
uint16_t speed = <speed L> | (<speed H> << 8)
```

The packet then has 16 bytes of data for the distances and metadata about
the distances. Each angle has 4 bytes. The distance data is split across the first
two bytes. The second half of the second byte is used for some warning flags.
Distance can be calculated as

```c
uint16_t distance = <distance_L> | ((<distance_H> & 0x0F ) << 8)
```

The error flag can be checked with

```c
bool error = (<distance_H> & 0 x80 ) > 0
```

Signal strength data can be used to find more subtle errors or make estimates
of the material type (e.g. more reflective surfaces have higher signal strength).
Finally, the data includes a checksum in order to determine if the data has
been corrupted. Calculations for this can be found elsewhere.
The LIDAR processing does not currently use signal strength or checksum data.
This does not appear to have caused problems.


#### 3. Serial Interfacing

The Teensy default serial buffer size is 64 bytes. If the LIDAR is writing at
the full 12800 bytes per second, this buffer will be filled in 5 milliseconds. If
the LIDAR is writing at the expected 7920 bytes per second, this buffer will be
filled in 8 milliseconds. Therefore, the code should try to read from the LIDAR
at least once every 4 milliseconds.

<a name="algorithm_overview"></a>
## II. Algorithm Overview

**Last Updated:** 01/21/2017

The LIDAR processing algorithm (2017) has 6 stages:

1. Interpolation  
2. Transfer to Linked List  
3. Adjacent Point Blurring _(x3)_  
4. Conversion to Cartesian  
5. Line Finding  
6. Boiler Locating  

#### 1. Interpolation

In order to deal with the occasionally lost distance, the algorithm first attempts to add missing points.
This is done by looking for up to two points missing among five points with similar slopes.

```
[25][26][  ][  ][29]
         |
         v
[25][26][27][  ][29]
```

It then uses the similar slope to fill in the center missing point.


#### 2. Transfer to Linked List

In order to simplify the later steps in the algorithm, which should only be applied to non-zero points, the non-sero points are moved into a circular doubly linked list.
As LIDAR data is circular and it is often useful to traverse forwards and backwards amongst nearby points, this improves computation speed as well.

See [Wikipedia](https://en.wikipedia.org/wiki/Linked_list) for more information in linked lists in general.

#### 3. Adjacent Point Blurring

The LIDAR data can be slightly rough and inconsistant, so it is helpful to smooth points by averaging their distances with that of adjacent points.
In order to prevent excessive errosion of interesting features, the average is only applied when the two points are within 1/16th of the total distance from the sensor.
At the moment, the blurring process is applied three times.

#### 4. Conversion to Cartesian

In order to simplify line finding calculations, the points are then converted from polar coordinates to Cartesian coordinates.
The sensor remains at the point 0,0.

#### 5. Line Finding

The line finding subalgorithm uses the following procedure to find lines:

1. Start at an arbitrary point.
Set the beginning and the end of the line to this point.
Set the slope of the line to the slope between that point and the next data point.
Set the expected distance between points on the line to the distance between the first point and the next data point.
2. Move the beginning of the line backwards one point.
Check if the slope and expected distance between points have changed significantly _(Significantly is a tunable parameter)_.
If they have, set the beginning of the line to the last good point.
If they have not, keep moving the beginning of the line backwards.
3. Move the end of the line forwards one point.
Check if the slope and expected distance between points have changed significantly _(Significantly is the same tunable parameter)_.
If they have, set the end of the line to the last good point.
If they have not, keep moving the beginning of the line forwards.
4. Set the new start to one past the end of the previous line.

Lines are generated into a second circular doubly linked list.

#### 6. Boiler Locating

To find boilers, the algorithm compares adjacent pairs of lines.
Since lines are in the linked list in the order that they were found in the points, this remains possible _(the efficiency of the circular doubly linked list is most likely related to this being possible)_.
It first verifies that following:

* both lines are longer than 25.6cm.
* the endpoints of the line are within 1/128th of the distance from the sensor to the first endpoint.
* the angle between the lines is &pi;/4 (45&deg;), + or - &pi;/24.

<a name="can_interface"></a>
## III. CAN Interface

**Last Updated:** 03/17/2017

There are three pieces of data provided by the Teensy attached to the LIDAR sensor.

* A CANEncoder providing the rotation speed of the LIDAR sensor, as read by the unit itself
* 4 bytes of data for the angle and 4 bytes of data for the distance to a location slightly in front of the center of the boiler
* 4 bytes of data for the angle and 4 bytes of data for the distance to the center of the front of the boiler

These are provided at seperate CAN message IDs.

The first piece of location data allows to robot to rotate and then drive to a location from which it can then rotate and drive to the flush against the front of the boiler, which is the optimal location for operating our ball launching mechanism.
