
# Happy Hare Wiki
<p align="center">
  <img src="https://github.com/moggieuk/Happy-Hare/blob/main/doc/happy_hare_logo.jpg" alt='Happy Hare KlipperScreen' width='30%'>
</p>

## ![#f03c15](https://github.com/moggieuk/Happy-Hare/blob/main/doc/f03c15.png) ![#c5f015](https://github.com/moggieuk/Happy-Hare/blob/main/doc/c5f015.png) ![#1589F0](https://github.com/moggieuk/Happy-Hare/blob/main/doc/1589F0.png) Documentation and basic walkthrough for successfully setting up your MMU.
This wiki serves to provide a logical set of instructions and FAQs to help you delve into the wonderful world of multi-material printing controlled by the extensive software suite Happy Hare.

## ![#f03c15](https://github.com/moggieuk/Happy-Hare/blob/main/doc/f03c15.png) ![#c5f015](https://github.com/moggieuk/Happy-Hare/blob/main/doc/c5f015.png) ![#1589F0](https://github.com/moggieuk/Happy-Hare/blob/main/doc/1589F0.png) How to get help
The best way is to speak up on the [Voron ERCF Discord channel](https://discord.com/channels/460117602945990666/909743915475816458). There is a lot going on there, so be patient and persistent. Don't give up and someone will certainly help you.
Another avenue is the [the ERCF V2 Github Discussion Board,](https://github.com/Enraged-Rabbit-Community/ERCF_v2/discussions), however, it is not as well monitored as the Discord channel.  

When you ask for help you should be prepared to provide the following information:
- klippy.log
- mmu.log
- version information (copy output from `MMU_STATUS SHOWCONFIG=1`)
- specific error text (copy and paste out of Mainsail would work)
- a detailed description of what has occurred
- details about what was happening when the error occurred
- detailed pictures of the issue if it is physical in nature

Also, **be respectful**. The team works diligently to advance the hardware and software. Direct messaging them is frowned upon and you'll not be moved to the front of the queue by doing so.

Hint:
The easiest way to get logs is to download them through Mainsail. Click the "Machine" tab, then in the dropdown at the top, select "logs". Then look for the chosen log file and RIGHT click and select download.

## ![#f03c15](https://github.com/moggieuk/Happy-Hare/blob/main/doc/f03c15.png) ![#c5f015](https://github.com/moggieuk/Happy-Hare/blob/main/doc/c5f015.png) ![#1589F0](https://github.com/moggieuk/Happy-Hare/blob/main/doc/1589F0.png) Organization
The Wiki is organized to be as organic in nature as possible. The goal is to help you go step by step from having the MMU hardware built to a fully functioning setup. Since Happy Hare is intended to work for multiple MMUs, please consult the respective resources for hardware sourcing, building, and printed parts requirements.  

Supported MMU types:
* ERCF v1.1
* ERCF v2.0
* Tradrack v1.0
* Generic MMU (basic setup files only)

### General overview of the configuration and setup process:

```mermaid
flowchart LR
    A[Fully Built ERCF] --> B
    B(Software Installation) ---> C
    C(Configuration Files) --> D
    D(Hardware Calibration) --> E
    E(Slicer Setup) --> F
    F(Final Setup) --> G
    F --> H
    F --> I
    F --> J
    G(Process Tuning)
    H(Blobifier)
    I(EREC)
    J(Customization)
    B --- subB
        subgraph subB [Installation Steps]
            direction LR
            B1[/MMU Type/]
            B2[/Filament Blocks/]
            B3[/Number of Gates/]
            B4[/Control Board Type/]
            B5[/Control Board Address/]
            B6[/Selector Touch Operation/]
            B7[/LED Options/]
            B8[/Servo Options/]
            B9[/Clog Detection/]
            B10[/Tool Gate Mapping/]
            B11[/Finalization/]
        end
```
On the right of the page is an index of pages for each step in the process. Navigate to them for a breakout description of the step and instructions to accomplish each step.

## ![#f03c15](https://github.com/moggieuk/Happy-Hare/blob/main/doc/f03c15.png) ![#c5f015](https://github.com/moggieuk/Happy-Hare/blob/main/doc/c5f015.png) ![#1589F0](https://github.com/moggieuk/Happy-Hare/blob/main/doc/1589F0.png) Commonly used terms, abbreviations, and their meanings.
This is just a list of some common terms that are thrown around the 3D printing community and by Linux geeks. Now, you'll kinda know what they're talking about!
- rpi: Just a short name for [Raspberry Pi](https://en.wikipedia.org/wiki/Raspberry_Pi), which is a single board computer which runs Klipper.
- ssh: This stands for "[Secure Shell](https://en.wikipedia.org/wiki/Secure_Shell)". It's a remote terminal, or a way to access one computer remotely. Basically, using [PuTTY](https://putty.org/) or even [Windows Power Shell](https://learn.microsoft.com/en-us/powershell/scripting/learn/remoting/ssh-remoting-in-powershell?view=powershell-7.4), you can log into the rpi computer and run it as if you were actually plugged in with a keyboard and monitor.
- git: [Git](https://en.wikipedia.org/wiki/Git) is a version control system which helps track changes between computers. For us in the 3D printing community, this means we can keep our local files up to date with the latest files released. Git seems difficult at first, but it makes things so much easier in the long run.
- GitHub: [GitHub](https://en.wikipedia.org/wiki/GitHub) is a development platform which allows users to store, manage revisions, and collaborate. It uses git software and has a web interface.
- aplhabetized list: A device which puts different items in a list which is logical for humans to understand. This isn't one of those.
- bash: [Bash](https://en.wikipedia.org/wiki/Bash_(Unix_shell)) is a Linux shell which handles user inputs and translates them from one confusing language (Linux commands) to another far more confusing language (computer machine code). If you want to see which shell you're using, just type `echo $0` at the prompt, and it will likely return `bash`.
- bash script: A file containing a bunch of "scripted" commands, which the shell executes in order.

## ![#f03c15](https://github.com/moggieuk/Happy-Hare/blob/main/doc/f03c15.png) ![#c5f015](https://github.com/moggieuk/Happy-Hare/blob/main/doc/c5f015.png) ![#1589F0](https://github.com/moggieuk/Happy-Hare/blob/main/doc/1589F0.png) Software Installation

This section deals with installing Happy Hare to the host computer (most commonly the Raspberry Pi).

### Happy Hare General Operation
First, let's take a moment to understand what Happy Hare is and gain a basic understanding of how it works.  

Happy Hare software is modular in nature and works as a "["State Machine"](https://en.wikipedia.org/wiki/Finite-state_machine)" in that it manages the state of the MMU and the transitions between states. This means that most parameters can be changed during runtime, or if you will, while in operation.  

If you're not a software and automation expert, you can think of Happy Hare as a browser plugin and Klipper as the browser. Just like Chrome, Edge, et. al. functionality can be expanded with plugins, Happy Hare expands the functionality of Klipper. In the same way that an ad blocker doesn't change how the browser works internally, but filters out annoyances buy __changing the state__ of the data the browser uses, Happy Hare works with Klipper to change the state of the ERCF hardware. That's the basic idea of how Happy Hare works.

### Software Installation Steps
Let's install the software now.
Basically, the installation proceeds as with any other git based software, indeed like Klipper itsself.

#### Cloning into Happy Hare
The first step is to clone the Happy Hare repository onto your Raspberry Pi. If you're unfamiliar with cloning, it just copies all the data in the git repository to your local computer. Since the Happy Hare git has all the necessay software, we use the `git clone` functionality to pull everything from github to the local computer (the rpi, in most cases of Klipper). So, go ahead and log into your rpi via ssh.

In power shell, and with Mainsail, this will look like this:  
```ssh pi@mainsailos.local```  

 - *You will notice in the following pictures the bash prompt is `pi@brokkr:~`. Yours won't look like that. It will be `pi@<hostname.:~` where the hostname is likely "mainsailos" or the ip address. No need to worry. I have more than one printer running Klipper, so I had to change the name to keep them separate.*

Alternatively, you can use your Klipper ip address, which will look something like this:  
```ssh pi@192.168.0.256```  
(You'll need to change the ip address.)  
<p align="center">
  <img src="https://github.com/IRTrail/Happy-Hare/assets/53546870/834e3a13-6b8f-47a4-ae5a-5e4da6716bbf" />
</p>

From there, you're going to clone Happy Hare software to your rpi:  
```
cd ~
git clone https://github.com/moggieuk/Happy-Hare.git
```  
(it's ok to click the copy icon and right click in the ssh terminal to paste or just type it out if you want.)  
Let that finish. It should only take a few seconds, and you'll now have your very own copy of Happy Hare stored on your rpi!
<p align="center">
  <img src="https://www.icegif.com/wp-content/uploads/2023/07/icegif-431.gif" alt="YESSS" width="110" height="102" />
</p>

Now, you're going to change to the Happy Hare directory using the `cd` command (`cd` is Linux Geek for "change directory"):  
```cd Happy-Hare```  

Here is a picture of the previous steps successfully performed:
<p align="center">
  <img src="https://github.com/IRTrail/Happy-Hare/assets/53546870/4bd059da-4da3-4b44-9e39-52f87c7aad2c" alt="Successful Steps" width="700" height="347" />
</p>

#### Running the installation script
Finally, you'll install Happy Hare using a bash script which contains all the commands necessary to install Happy Hare:  
```./install.sh -i```  

 - *Here, we're using the `-i` switch (switch is more Linux Geek for "option") to activate an interactive install. This will help guide you through setting most basic options for your MMU. This is generally only needed for the first install. Upgrading can be done by `./install.sh` with no switches.*   

You'll be asked a series of questions pertaining to your hardware and options.
##### 1.  MMU Type
Choose from the list. The options will from here out based on what you choose:   

* ERCF v1.1
    - "stock" ERCF v1.1 (Threaded rods, support blocks between every 3rd gate, etc.) 
* ERCF V2.0
    - This includes the "ThumperBlocs" mod. However, you'll need the "Thicker" ThumperBlocks.
* Tradrack v1.0  
* Other  
    - Custom setup
    - Just basic files you can edit yourself later.  

<p align="center">
  <img src="https://github.com/IRTrail/Happy-Hare/assets/53546870/8bb01bc4-13fa-4a47-a45b-0f52184ecce4" alt="Initial setup 1" width="700" height="347" /></p>  

For this example, we're just going to run through a ERCF V2.O install, as that is the most popular option at the time of this writing.  

##### 2. Filament Blocks
You'll be asked if you're using Thumperblocks.  
<p align="center">
  <img src="https://github.com/IRTrail/Happy-Hare/assets/53546870/7f842c87-0a08-48d1-b5d1-7421fd7e089e" alt="Initial setip 2 - ThumperBlocks" width="810" height="35" />
</p>
Enter the appropriate answer.  

##### 3. Number of Gates
Happy Hare installer then asks for the number of gates.  
<p align="center">
  <img src="https://github.com/IRTrail/Happy-Hare/assets/53546870/32644faf-6c52-4c4b-91f6-63e1db27e512" alt="Initial setup 3 - gates" width="319" height="34" />
</p>
Enter the correct number of gates for your ERCF.  

##### 4. Control Board
Select the type of control board you have installed.  
<p align="center">
  <img src="https://github.com/IRTrail/Happy-Hare/assets/53546870/de6ff395-9785-4c5d-9fed-92a48cd119d2" alt="Initial setup 4 - Board Type" width="364" height="131" />
</p>

##### 5. Control Board Address
Happy Hare will then attempt to figure out where your control board is. So far, this doesn't work for CANBUS boards.  
<p align="center">
  <img src="https://github.com/IRTrail/Happy-Hare/assets/53546870/57814902-26cf-47d4-ada7-bee5f2c0eb41" />
</p>  

##### 6.  Selector Touch Operation
Decide whether or not to enable Selector Touch operation. This can help with recovery of an error, but is also a bit difficult to get set up properly. It's better to say "no" and get it working after you're more familiar with the ERCF and Happy Hare.  
<p align="center">
  <img src="https://github.com/IRTrail/Happy-Hare/assets/53546870/17309aee-2980-4184-bc70-9eeca3399aba" />
</p>  

##### 7. LED Options
If you have neopixels installed on your ERCF, enable them here.  
<p align="center">
  <img src="https://github.com/IRTrail/Happy-Hare/assets/53546870/91053e99-1bf6-4ebd-9a75-e2aac326390b" />
</p>

##### 8. Servo Options
Select your servo option from the list.  
<p align="center">
  <img src="https://github.com/IRTrail/Happy-Hare/assets/53546870/f26d3fd0-0fe7-4d11-9f2e-fb66ce02a11c" />
</p>

##### 9.  Clog detection
If you have a reliable encoder, it's probably best to enable clog detection and set it to automatic. This acts like a smart filament sensor and will pause the print if something goes bad with the filament feed.  
<p align="center">
  <img src="https://github.com/IRTrail/Happy-Hare/assets/53546870/2b0228c4-91cc-4797-b0a7-99ba64c40b16" />
</p>  

##### 10.  Tool to gate mapping  
Happy Hare has the capability to map multiple gates to one tool. This allows for "endless spool" operation. When one spool runs out, if you have the same material and color mapped to another gate, it will automatically switch to the other gate and resume printing. If you have an encoder and gate switches, this option is recommended for long prints.
<p align="center">
  <img src="https://github.com/IRTrail/Happy-Hare/assets/53546870/25dfd408-1fab-4136-809f-88d6174b18aa" />
</p>

##### 11. Final step
The last step asks to add the `[include mmu*]` lines to your printer.cfg. ***On initial setup, select yes.*** In the image below, it was set to "no" because Happy Hare is already installed and wasn't needed.  
<p align="center">
  <img src="https://github.com/IRTrail/Happy-Hare/assets/53546870/27418658-2433-4338-ab9d-38cd7037980d" />
</p>

From here, Happy Hare will install itself with the options you've selected. You should have a nice little report that Happy Hare is ready:  
<p align="center">
  <img src="https://github.com/IRTrail/Happy-Hare/assets/53546870/f3adbaab-618a-4948-9470-b50a7105411b" />
</p>

Now, you have Happy Hare installed on your rpi. Feels good, doesn't it?  
<p align="center">
  <img src="https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fmedia.giphy.com%2Fmedia%2FOHS0O0rLKg9vq%2Fgiphy.gif&f=1&nofb=1&ipt=b54551ebf58b81ed62210f2070778e0c1ed17aa85a443f2f960eed73283c38b2&ipo=images" />
</p>  


## ![#f03c15](https://github.com/moggieuk/Happy-Hare/blob/main/doc/f03c15.png) ![#c5f015](https://github.com/moggieuk/Happy-Hare/blob/main/doc/c5f015.png) ![#1589F0](https://github.com/moggieuk/Happy-Hare/blob/main/doc/1589F0.png) Configuration Files Setup  
Here, we'll walk through the configuration files and how the settings affect the performance of the ERCF.  

It's worthwhile to note that there are only a few configuration files that are user editable. You'll notice a whole bunch more files that aren't user editable. The only files we need to worry about are:

 - `/base/mmu.cfg`
 - `/base/mmu_hardware.cfg`
 - `/base/mmu_macro_vars.cfg`
 - `/base/mmu_parameters.cfg`

These files contain all the user editable parameters for the basic MMU setup. Other folders have things for additional functionality like the [Blobifier](https://github.com/Dendrowen/Blobifier), [EREC](https://github.com/kevinakasam/ERCF_Filament_Cutter), etc. They'll be part of a different section.  

### mmu.cfg
Let's go ahead and start with walking through `mmu.cfg`. This file contains the mmu control board device location and aliases for control board pins. If you did the interactive install with one of the supported boards, this should be mostly configured for you.
#### mmu control board device location
This is where you're going to place your device location. If you have a usb connected MMU control board like the EZBRD, you'll enter something like:
`
serial: /dev/serial/by-id/usb-Klipper_lpc1768_1FB0000802094AAF07825E5DC52000F5-if00
`
<PIC HERE>
It's important to include `/dev/serial/by-id/` because Klipper and Linux need the full path name to make the connection. One way to find this info is with the new Mainsail `DEVICES` button. It's in the top right of the screen when editing a config file.
<PIC HERE>

Otherwise, you'll need to ssh into the rpi and do a `ls /dev/serial/by-id/` to find your serial device (usually connected to the rpi with a USB cable). This is very similar to how you connected your main MCU to klipper in `printer.cfg`.  

If you use CANBUS, then you'll enter your CANBUS UUID in the same location, but the line will look something like this:
`canbus_uuid: 9x23a8958x9e`
<PIC HERE>
We're not going to go into retrieving the UUID, but [Esoterical has a good guide](https://canbus.esoterical.online/) if you need help. The Mainsail button will try to find the CANBUS UUID, but it doesn't work if Klipper is already flashed to it.

That's pretty much it for setting up the MMU control board. Simple, right? (Ok, I know just copying and pasting is simple and getting the correct stuff to copy and paste is the hard part. I feel for you. If you need help, I would suggest hitting up discord and asking in the `Klipper` channel.
### mmu_hardware.cfg
This is where all the user adjustable hardware based parameters are stored. Things that relate to the actual physical parts of the MMU unit.
#### Gear Stepper Setup
The first item you'll see in `mmu_hardware.cfg` is the gear stepper configuration section. The gear stepper is the motor that drives the filament through the MMU. There are various mechanisms which accomplish this based on the MMU type. However, they all have a motor that provides the force to move the filament. This section is where you set that up. It's very similar to the rest of Klipper motor and driver setup. [Klipper's documentaton](https://www.klipper3d.org/TMC_Drivers.html) has a pretty good explanation of how the driver settings work. 
The defaults are fairly good for most setups. We'll go ahead and walk through the settings anyway:  

`uart_pin` is the communication pin for the stepper motor. This uses the alias setup in `mmu.cfg`. You can change this to the actual pin call out if the default doesn't work for some reason or you're seting up a custom MMU and don't use the aliases. __It's important to understand that, when using aliases, the pin modifiers `!`, `^`, etc., are used in the config file, not in `mmu.cfg`.__  

 `run_current` is important to set correctly. This is the maximum amount of current the driver will provide to the motor. More current means more power. However, it also means more heat. Heat destroys stepper motors in a hurry. Check the specs on your particular motor and use that as a starting place. You can adjust it based on how much heat the motor is generating. If you can't hold your finger on it more than about two seconds, it's too hot. Move the current down. If your stepper consistently makes a whistling sound without moving the filament, consider adjusting the current up 10% or so. Keep in mind, speeds and accelerations have a lot to do with how much force is required to move the filament, so adjust the current up as a last resort, after you've adjusted speed and accelerations. Only adjust it up carefully and monitor your motor temp carefully. Burning out a stepper is a bad day all together.  
 
 `hold_current` is the current the stepper driver provides to the stepper motor to hold position. Typically, Klipper suggests not to specify a hold current. However, when using the stallguard to home the filament to the extruder gears, you'll want to adjust the hold current. This is more art than science. If your filament homes before the extruder gears, it's probably a bit low. If it jams into the extruder gears and grinds the MMU gears, then it's too high. Of course, using a toolhead entry sensor alleviates this adjustment all together.  
 
 `interpolate` is a feature of the stepper driver which tries to reduce noise by interpolating between full and no current as the motor rotates. It reduces accuracy (which isn't really a big thing on the gear motor) and also reduces torque slightly. Most of the noise from the gear motor is due to the drive gears in the filament path anyway, so leaving this set to false is a good idea.  
 
 `sense_resistor` is set to match your stepper driver's specs.  
 
 `stealthchop_threshold` is the speed, under which, the driver turns on stealthchop. Stealthchop reduces noise, accuracy, and torque. Since driving the filament through a long path from the spool, through the MMU, and on to the extruder takes a lot of power, you'll be best served to set this to zero and force spreadcycle operation all the time.  
 
 `step_pin` is an alias from `mmu.cfg`.
 `dir_pin`is an alias from `mmu.cfg`.
 `enable_pin` is an alias from `mmu.cfg`.  
 
 `rotation_distance` is explained in [Klipper documentation](https://www.klipper3d.org/Rotation_Distance.html). This should be set to a reasonable value for initial setup. It will be tuned later on in hardware configuration. Happy Hare uses the encoder to figure it out for you, and does so for each gate as well. So, just set this to a something close or use the defaults.  

`gear_ratio` is the ratio from the gear motor shaft to the drive gear. This should be set to match your hardware. In  the basic ERCF V2 setup, there is an80 tooth driven gear  and an 20 tooth driving gear, so the ratio is `80:20`. Pretty simple to just put the number of teeth in for your gear ratio. If you don't know this, consult your MMU's docs for the numbers.  

`microsteps` is the stepper driver's way to divide up currents in each coil to position the motor somewhere between the reluctor teeth. Increasing this setting reduces noise and torque. It's generally best to match this to your extruder. Considering both steppers to be 1.8° stepper motors, they should be the same. If they aren't, you can run into some issues with synching the gear motor and extruder down the line. Devices like the [Annex engineering Belay](https://github.com/Annex-Engineering/Belay) can help with that, especially if your MMU doesn't have a filament encoder. The best idea here is to keep this matched up with the extruder.  

`full_steps_per_rotation` is set the same way you do in Klipper for any stepper motor. 1.8° steppers are 200, 0.9°motors are 400.  

That's all for the gear stepper. If you've setup any stepper motors in Klipper, it's probably a breeze for you. Now, lets move on to:  

#### Selector Stepper Setup
The next section deals with setting up the selector motor. This is very similar to the gear motor setup, so I will only hit the points which differ:  

`stealthchop_threshold` will need tuning if you use touch homing on the selector. Some drivers require stealthchop for the sensorless homing routine to work. So, set this to a number which works. The selector doesn't have a lot of resistance (if you built the MMU correctly) and stealthchop is OK here. That being said, if your selector moves at 1500mm/s (or rpm) consider using spreadcycle here at high speeds. Generally, the default works but tune as you see fit.  

`diag_pin` is an alias pointing to the diag pin of your stepper used in sensorless or touch homing.  

`driver_SGTHRS` is how much sensitivity the touch homing has. This will need tuned well. There is a lot of information in [Klipper's sensorless homing](https://www.klipper3d.org/TMC_Drivers.html#sensorless-homing) section of the TMC driver documentation. A lot of that information will apply here. Tune it carefully if you plan on using selector touch homing.  

`extra_endstop_pins` is where the virtual endstop pin is called out for selector touch homing. This can work in conjunction with a microswitch endstop. This just tells Klipper where to find the virtual endstop.  Generally defaults work if you used the `-i` switch in Happy Hare's install script.

`extra_endstop_names` gives the extra endstop a unique name so Klipper can use it. Generally defaults work if you used the `-i` switch in Happy Hare's install script.  

That's all for the selector setup. Let's move on to the servo:
#### Servo setup
There are two supported servos, the TowerPro MG90S and the Savox SH-0255MG. If you select one or the other during `./install.sh -i` the defaults will be set up well for you. If you have a custom servo selection, you'll want to consult the documentation for that servo.  

`pin` is an alias for the PWM pin used to drive the servo.  

`maximum_servo_angle` defines the range of maximum servo movement. The MG90S and Savox options are 180º. Some servos have 150º or 120º ranges. Set this to match, otherwise, when you configure your servo to move 30°, it won't be 30°.

`minimum_pulse_width` is the pulse width at the low end of what your servo can process. This is in microseconds. If your servo manufacturer states the pulsewidth low end is 800 µs, enter 0.00080.  

`maximum_pulse_width` similar to above, just on the other end.  

***Note: if your servo moves the wrong direction, this is NOT the place to change things. That can be handled in `mmu_parameters.cfg`***  

If you have a gantry servo for the filament cutter, you can uncomment the section for that and configure your servo settings similar to above.  
That's about it for servo hardware config, so let's get to the encoder.
#### Encoder Setup
If your MMU has an encoder, this is where you set it up. The encoder is used to keep track of the filament position. It can detect filament clogs and runouts, and is used to synch the gear motor, as well as in calibrating gate rotation distance. If you chose the encoder during `./install.sh -i` the defaults should all be in place for your encoder.

`encoder_pin` is an alias for the data pin used to read the encoder.  

`encoder_resolution` is the length of filament per encoder signal. Just get this one close. It will be calibrated more precisely later on.  

`desired_headroom` is the allowed distance between extruder filament use and the measured filament position. This gives a buffer for clog detection and filament runout. Set too low, there will be many false clog errors. Set to high and it will grind the extruder gears before Happy Hare pauses the print.  

`average_samples` helps with adjusting dynamic clog detection length. As the printer operates, Happy Hare will keep track of how well the encoder and extruder track together. If they are very close, it will reduce the clog length detection for better, more accurate, clog detection. This number is the amount of samples it uses to reduce clog length. More samples means it takes longer to update clog length. The default usually works fine here.  

`flowrate_samples` tells Happy Hare how many extruder movements to use when correlating encoder movement to flow rate. The default is good.  

That's it for the encoder. The defaults are usually pretty good for this section. You should only need to adjust things if you have a custom MMU. Let's talk about sensors next:
#### Filament Sensor Setup
Happy Hare can utilize a plethora of sensors to determine where the filament is in the filament path.  

`pre_gate_switch_pin_#` pre gate switch aliases. Pre-gate swtiches are used to determine if filament is available at a gate. They also help with auto loading the filament into the gate. If the MMU selector is homed, tripping the gate switch by inserting filament will pull the filament into parking position and mark that gate as available in Happy Hare.

`gate_switch_pin` is an alias for the gate switch. This tells Happy Hare the filament is loaded through the gate and ready to send to the extruder.  

`extruder_switch_pin` is the toolhead sensor just before the extruder gears. It is used to home the filament in the tool head. This eliminates the need for the gear stepper to crash the filament into the extruder gears to home the filament.  Note that there is no alias here and the pin callout must be done directly. This will likely be on a toolhead board or on the main MCU.

`toolhead_switch_pin` This is the switch just after the extruder gears. Happy Hare uses it to confirm the filament is loaded into the extruder and also determine how much farther to move the filament to the nozzle. If you only have one sensor in a toolhead, this one is preferred. This is also not an alias and must be entered directly.

`sync_feedback_tension_pin` is the pin related to the tension side of something like the Belay sensor. Not an alias.
`sync_feedback_compression_pin` similar to above, but for compression. Also not an alias.

That's all for sensors. LED setup is next.
#### LED or Neopixel Setup
This section allows you to configure neopixel chains in the MMU.   

`pin` is the alias for the neopixel drive pin.

`chain_count` is the number of individual LEDs in the neopixel chain. Note, if you use entry, exit, and status LEDs, the can all be chained together as one neopixel chain. You'll need to keep track of the order from the MMU board to the end of the chain.

`color_order` this is specified by the neopixel manufacturer. Match this with the documentation from your neopixel supplier.

`num_gates` is the number of gates your MMU has.

`led_strip` is used to direct the MMU effects to the correct neopixel chain.

`exit_range` the indices for the exit LEDs.

`entry_range` the indices for the entry LEDs.

`status_index` the led index for the status LED.

`frame_rate` how fast the neopixel chain is updated. Leave it at 24 for smooth operation without putting excess load on the MMU board processor.  

Here is a rough diagram of how the LED indices work:
![image](https://github.com/IRTrail/Happy-Hare/assets/53546870/9e723f0f-8a79-41be-acc0-83636eb43da3)

That pretty much sums up `mmu_hardware.cfg`.
<p align="center">
	<img src="https://c.tenor.com/dJD2iLU0qGEAAAAC/high-five-top-gun.gif" alt="" width="244" height="146" />
</p>