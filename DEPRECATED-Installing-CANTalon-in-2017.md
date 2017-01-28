**Time Required:** 5-10 minutes

**Prerequesites:** Local WPILIB for 2017 or Higher.

If you're here. It's 2017. No surprise. That's when this was written. You probably need to install CTRE's library to use CANTalons. I'm going to show you how.

### Download the CTRE Library

Navigate to the CTRE website: (http://www.ctr-electronics.com/hro.html#product\_tabs\_technical\_resources)
![Picture of Full Page](images/cantalon-2017/fullpage.png)
![Installations](images/cantalon-2017/Lastestinstaller.png)

Choose the link WITHOUT the installer
![Correct Download Link](images/cantalon-2017/correctlink.png)

When it has finished downloading, go to your downloads.
![Picture of my downloads](images/cantalon-2017/downloads.png)

Unzip the file on the top of your downloads (double click it to do so). It should be named `CTRE_FRCLibs_NON-WINDOWS_v4.4.1.9.zip`

Next, open another finder file and go to your home directory. Then, while in your home directory, go to `wpilib/user/`.

![Picture of the users folder open](images/cantalon-2017/usersfolder.png)

Inside of your user file, there should be two folders. `cpp`, for C++, and `java`, for java.

#####For Java

For Java, open up the folder created when you unzipped `CTRE_FRCLibs_NON-WINDOWS_v4.4.1.9.zip`.

![Picture of the CTRE folder](images/cantalon-2017/CTREthingy.png)

Then, open the java folder in your `wpilib/user/java/`. It should be empty, with just an empty lib folder. If it isn't, that's fine, and you should no what it is.

If it's empty, replace your current java folder with the java folder from `CTRE_FRCLibs_NON-WINDOWS_v4.4.1.9`. If it isn't, take the contents of the `docs` file and put in the 'docs' file of your user, and do the same thing with `lib` file.

###Put the CTRE Library into Eclipse

Open Eclipse.

Right click on the file you want to install the library to, select `Build Path >
` and `Configure Build Path...`

![Picture of Installing the Library](images/cantalon-2017/configurebp.png)

Click on `Add External JARs...`.

![Picture of the button of adding external JARs](images/cantalon-2017/addexternaljars.png)

Open your user file, and go to `wpilib/user/java/lib/`.

![Picture of the file path](images/cantalon-2017/addingjar.png)

Select the .jar file, and click `Open`.

![Picture of opening jar](images/cantalon-2017/openingjar.png).

Click `Apply`, and then click `Ok`.

###Importing the CANTalons.

Add `import com.ctre.CANTalon;` to your file, and everything will work!

##You're Done!

Now you have the CTRE Library, and you can use CANTalons for 2017.

By Billy with help from AJ