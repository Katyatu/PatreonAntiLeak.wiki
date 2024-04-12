## Step 1: Get the Raspberry Pi Imager
Download from here and install:
> https://www.raspberrypi.com/software/  

After installing, run the imager.

## Step 2: Format your SD card
**Raspberry Pi Device:** Raspberry Pi Zero 2 W  
**Operating System:** Erase  
**Storage:** (your SD card)  

Next -> Yes  

## Step 3: Flash the RPiOS
**Raspberry Pi Device:** Raspberry Pi Zero 2 W  
**Operating System:** Raspberry Pi OS (other) -> Raspberry Pi OS (Legacy, 64-bit) Lite  
**Storage:** (your SD card)  

Next -> Edit Settings  

### Configuration:
Here you can personalize the OS, make sure...  

**General:** ...your wireless LAN SSID and password is EXACTLY what your router is set up as. Messing that part up will prevent SSH access and force you back to Step 2.  

**Services:** ...that you enable SSH. The login credentials will be what you specified in the General section.  

Save -> Yes -> Yes  

Once the flash is done, remove your SD card from your PC and plug it into your RPi.

## Step 4: Fire up your RPi
Connect your RPi to power.  

While you wait for the first boot to set the new OS up, go and figure out what your RPi's IP is. If you already know how to log into your router, do so and wait until your RPi connects then note the IP. Otherwise, you can use free software like [Advanced IP Scanner](https://www.advanced-ip-scanner.com/) to help find your RPi's IP.  

If your RPi pops up on the client list and you got the IP go to the next step.  

If you've waited a good 5 minutes and your RPi hasn't connected to your router, you most likely didn't enter in the right SSID and/or password during the [Configuration](#configuration) stage. Go back to [Step 2](#step-2-format-the-sd-card).

## Step 5: SSH into your RPi
The glorious aspect about SSH is that you can use _any_ device (that can run an SSH app) in order to remotely connect to your servers.  

For **Windows 10 and above**, you can use SSH right from the built-in Terminal (Win Key -> Terminal):  
> ssh (the-username-you-chose-in-step-3)@(the-ip-you-found-in-step-4) -p 22  
> e.g. ssh pi@192.168.1.30 -p 22  

For **below Windows 10**, use PuTTY, a classic and iconic SSH program:  
> https://putty.org/  

For **Linux**, realistically, you should already know this:
> e.g. ssh pi@192.168.1.30 -p 22  

For **Android**, JuiceSSH is my pick:
> https://play.google.com/store/apps/details?id=com.sonelli.juicessh

For **iOS**, Terminus is a popular choice:
> https://apps.apple.com/us/app/termius-terminal-ssh-client/id549039908

## Step 6: Bring your system up-to-date:
After successfully establishing an SSH connection into your RPi, run the following command to bring everything up-to-date and then reboot.  

`sudo apt -y update && sudo apt -y full-upgrade && sudo reboot`  

Be sure to wait a minute or two before trying to SSH again after commanding a reboot.

## Step 7: SSH into your RPi again
Once you're back into your RPi again without any issue, it's time to install PAL!  

[Head back on over to the instructions and continue from where you left off.](https://github.com/Katyatu/PatreonAntiLeak#external-requirements)
