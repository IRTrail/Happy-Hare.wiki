
# Happy Hare Wiki
<p align="center">
  <img src="https://github.com/moggieuk/Happy-Hare/blob/main/doc/happy_hare_logo.jpg" alt='Happy Hare KlipperScreen' width='30%'>
</p>

## ![#f03c15](https://github.com/moggieuk/Happy-Hare/blob/main/doc/f03c15.png) ![#c5f015](https://github.com/moggieuk/Happy-Hare/blob/main/doc/c5f015.png) ![#1589F0](https://github.com/moggieuk/Happy-Hare/blob/main/doc/1589F0.png) Documentation and basic walkthrough for successfully setting up your MMU.
This wiki serves to provide a logical set of instructions and FAQs to help you delve into the wonderful world of multi-material printing controlled by the extensive software suite Happy Hare.
## ![#f03c15](https://github.com/moggieuk/Happy-Hare/blob/main/doc/f03c15.png) ![#c5f015](https://github.com/moggieuk/Happy-Hare/blob/main/doc/c5f015.png) ![#1589F0](https://github.com/moggieuk/Happy-Hare/blob/main/doc/1589F0.png) Organization
The Wiki is organized to be as organic in nature as possible. The goal is to help you go step by step from having the MMU hardware built to a fully functioning setup. Since Happy Hare is intended to work for multiple MMUs, please consult the respective resources for hardware sourcing, building, and printed parts requirements.  

Supported MMU types:
* ERCF v1.1
* ERCF v2.0
* Tradrack v1.0
* Generic MMU (basic setup files only)

### General overview of the configuration and setup process:  
The following chart is clickable:

```mermaid
mermaid.initialize({
  startOnLoad: true
});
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
    click B "https://github.com/IRTrail/Happy-Hare/wiki#---software-installation"
    click B1 "https://github.com/IRTrail/Happy-Hare/wiki#1--mmu-type"
    click B2 "https://github.com/IRTrail/Happy-Hare/wiki#2-filament-blocks"
    click B3 "https://github.com/IRTrail/Happy-Hare/wiki#3-number-of-gates"
    click B4 "https://github.com/IRTrail/Happy-Hare/wiki#4-control-board"
    click B5 "https://github.com/IRTrail/Happy-Hare/wiki#5-control-board-address"
    click B6 "https://github.com/IRTrail/Happy-Hare/wiki#6--selector-touch-operation"
    click B7 "https://github.com/IRTrail/Happy-Hare/wiki#7-led-options"
    click B8 "https://github.com/IRTrail/Happy-Hare/wiki#8-servo-options"
    click B9 "https://github.com/IRTrail/Happy-Hare/wiki#9--clog-detection"
    click B10 "https://github.com/IRTrail/Happy-Hare/wiki#10--tool-to-gate-mapping"
    click B11 "https://github.com/IRTrail/Happy-Hare/wiki#11-final-step"
    click C "https://github.com/IRTrail/Happy-Hare/wiki#---configuration-files-setup"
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
