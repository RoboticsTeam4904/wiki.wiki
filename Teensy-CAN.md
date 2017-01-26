### Table of Contents
i. [CAN Overview](#overview)  
ii. [CAN Electronics](#electronics)  
iii. [CAN RoboRIO Programming](#roborio_code)  
iiii. [CAN Teensy Programming](#teensy_code)

<a name="overview"></a>
## I. CAN Overview

**Last Updated:** 01/24/2017

CAN (controller area network) is a system for allowing many devices to
communicate in electrically noisy environments in real time. Devices that
we use that use CAN in FRC are the RoboRIO, the PCM, the PDP, and Talon SRX
motor controllers, in addition to the Teensy CAN boards. A device connected
to the CAN bus is occasionally referred to as a CAN node or a node.

<a name="electronics"></a>
## II. CAN Electronics

**Last Updated:** 01/25/2017

### General CAN Electronics

The CAN bus is the pair of green and yellow wires that connect to each node.
The wires are connected to each node in parallel, and are twisted together
in order to aid in noise reduction. One end of the wires must be at the RoboRIO,
and in most cases the other end should be at the PDP. While it is possible to
have the wires branch (which is referred to as the "star topology"), this is
not recommended and adds noise.

One of the key differences between CAN and many protocols is that CAN uses
a differential voltage. Instead of representing a signal as the difference
between ground and some other wire, CAN represents a signal by two wires
being at the same voltage or at different voltage.

![Image of CAN signal](http://1.bp.blogspot.com/_2kyRWM6UW8E/TKjahIEYBFI/AAAAAAAAATA/YBT-QuV-PNo/s1600/canbus_waveform_2.jpg)

When the voltages are different, some device is transmitting a 0.
When the voltages are the same, some device is transmitting a 1.

### Teensy CAN Electronics

Most CAN connection systems have two components: a CAN controller and a CAN interface. The
CAN controller converts the signals from a common microcontroller protocol (SPI and serial
are popular) to the CAN protocol. The CAN interface then converts the CAN protocol signals
(which are sent as voltages between 0-5V) to the CAN differential voltage. The Teensy 3.1,
3.2, 3.5, and 3.6 each have a CAN controller built in, and only require an external CAN
interface. The MCP2551 chip is that CAN interface.

![Image of CAN chips](images/CAN_microchips.png)

Here is a diagram of the connections between the relevant chips. TX/RX and CAN TX/CAN RX signals
are relative to ground. Note that simultaneous TX and RX is not possible (as a node is either
reading or writing to the CAN bus, not both); this is drawn here only for the purpose of showing
that there can be signals on those wires.

The Teensy to MCP2551 connections should be based on the pinouts available at [pjrc.com](https://www.pjrc.com/teensy/teensy32_front_pinout.png)

#### MCP2551 Wiring

The MCP2551s we use are in DIP-8 packages. Here is a pinout for one of these:

![MCP2551 Pinout](http://www.learningaboutelectronics.com/images/MCP2551-CAN-transceiver-pinout.png)

The TXD and RXD pins are for commmunicating with the CAN controller (TXD to TX and RXD to RX).
VSS and VDD are ground and power (5V) respectively.
CANH and CANL connect directly to the CAN bus high (yellow) and low (green).
If the MCP2551 is at the end of the CAN bus (which should not happen for typical FRC wiring),
a ~120 Ohm resistor should be placed between CANH and CANL.
Rs is the slope control pin. This allows the speed at which the MCP2551 transistions between
sending 1s and 0s to change. The speed decreases as the resistance between this pin and ground
increases. If at 5V, write is disabled. As the RoboRIO CAN bus operates at high speed mode,
this pin needs to be grounded to have maximum speed.

<a name="roborio_code"></a>
## III. RoboRIO Programming

**Last Updated:** 01/25/2017

On the RoboRIO side, the lowest level class is the CANJNI class. This class provides a
`FRCNetCommCANSessionMuxSendMessage` and a `FRCNetCommCANSessionMuxReceiveMessage` function.
The `FRCNetCommCANSessionMuxSendMessage` takes in a message ID, 8 bytes of data, and a retransmit
period. The `FRCNetCommCANSessionMuxReceiveMessage` takes in a message ID, a mask for a message ID,
and a timestamp ByteBuffer. The RoboRIO (in apparent violation of the CAN standard) uses one 32 bit
integer for the message ID (and cares about bits between 11 and 28). This is true for both sending
and recieving. The retransmit period allows one to tell the RoboRIO to keep sending a message with
a certain interval, in milliseconds. The transmission can be stopped by calling the function with
the same message ID and the retransmit period set to -1. The mask for receive message allows one to
ignore certain bits in the message ID. Typically, this should be set to 0x0FFFFFFF, as there is
usually only one message ID one is looking for. Bits 29-32 should not be set.

In order to simplify usage of these, the `CustomCAN` class provides a simpler and safer interface.
`CustomCAN` requires a name and an ID for construction, and provides 8 byte read and write methods.
There is also a protected function that returns a ByteBuffer, which can more easily be converted
into other datatypes.

The `CANSensor` class extends `CustomCAN` and provides a function to read a pair of integers from
a CAN device. Most sensors that use CAN will send their values as two integers.

<a name="teensy_code"></a>
## IIII. Teensy Programming

**Last Updated:** 01/25/2017

On the Teensy side, the lowest level code is the (FlexCAN)[https://github.com/teachop/FlexCAN_Library]
library. This code provides a variety of functions, the most significant being a write and read function,
each of which take in a special `CAN_message_t` struct.

The TeensyCANBase class provides a simpler interface to FlexCAN. It uses a callback system for reading,
which can be interacted with either through setting function pointers for certain CAN message IDs via
`CAN_add_id` or by passing AbstractTeensyCAN objects to `CAN_add`. It is important to call `CAN_update`
frequently to run all of the callbacks. Writing is done through the `CAN_write` function.
