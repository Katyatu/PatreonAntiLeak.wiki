## Required:

### Raspberry Pi Zero 2 W:
Depending on demand, this tracker shows what websites have the RPi in stock.  
> https://rpilocator.com/?country=US&cat=PIZERO2

### RPi Case:
You have a few options depending on what looks good to you. Obviously, you need only one.  

1. The official RPi case, which is just a simple plastic housing. Heavy load will have the RPi thermal throttle, however, you can buy small heat sinks listed in the [Optional](#heat-sinks) section below, which can help in most scenarios.

    > https://www.raspberrypi.com/products/raspberry-pi-zero-case/

[Argon40](https://argon40.com/) makes good aluminum cases that act as one big heat sink. Allows the RPi to be overclocked and handle heavy loads without thermal throttling.  

2. This one is just the metal housing.  

    > https://argon40.com/products/zero-pod-case  
    > https://www.amazon.com/Argon-Raspberry-Modular-Module-System/dp/B0B6ZTQVL1  

3. This one is the metal housing with an additional piece that converts the micro-USB / mini-HDMI ports into regular USB / HDMI ones. Very useful if you can't access the RPi over SSH and need to control it locally.  

    > https://argon40.com/products/pod-case-with-hdmi-usb-module  
    > https://www.amazon.com/Argon-Case-HDMI-USB-Module-Raspberry/dp/B0B6ZP8N1H

### Power supply:
Technically can be powered via modern PC USB, or with a modern phone wall charger. If you have a spare micro-USB to micro-USB/USB/USB-C cable and a spare micro-USB/USB/USB-C wall adapter lying around, it should be a sufficient enough power source (I'm using a Samsung 35w wall charger w/ a 3" micro-USB to USB cable, and it works well). Otherwise, use the official power supply.
> https://www.raspberrypi.com/products/micro-usb-power-supply/

### Micro-SD card:
Anything above 16GB is more than sufficient for a project like this. Also, make sure you either have an SD card reader built into your PC, or a micro-SD to USB reader, as you need to have a way to flash the RPiOS to the micro-SD card.  
  
I recommend doing a bit of research into the card's brand and price per GB. A better brand often yields better speeds and better longevity, and large capacity cards tend to have a much better price per GB than small capacity cards. It's all personal preference in the end, the only hard requirement is sufficient capacity. If you want my advice, go with a Samsung EVO Plus, you get what you pay for.
> https://www.samsung.com/us/computing/memory-storage/memory-cards/evo-plus---adapter-microsdxc-64gb-mb-mc64ka-am/

## Optional:

### Heat sinks (only if you're using the official RPi case):
A Raspberry Pi Zero 2 W is low powered enough to not _need_ heat sinks under normal circumstances, however, under heavy load it _will_ thermal throttle without active cooling (ie. heat sink + fan). PAL is very light on resource consumption, so heat sinks aren't required. If you happen to be buying the RPi from PiShop, I recommend adding on heat sinks for +$1 to your order since you're already there.

You can buy heat sinks along with the RPi here.
> https://www.pishop.us/product/raspberry-pi-zero-2-w/

Or, if you want to buy heat sinks separately, you can here.
> https://chicagodist.com/products/raspberry-pi-heat-sink

### Mini-HDMI to HDMI converter (only if you're using the official RPi case):
PAL is strictly a Command Line Interface project that targets the CLI version of the RPiOS. Usage of the mini-HDMI port is not needed, as all communications to the RPi are expected to be done over [SSH](https://www.digitalocean.com/community/tutorials/how-to-use-ssh-to-connect-to-a-remote-server). However, if you wish to be able to put the RPi's local CLI onto a screen, you'll need one of the following.  

> https://www.raspberrypi.com/products/mini-hdmi-c-male-to-standard-hdmi-a-female-adapter/  
> https://www.raspberrypi.com/products/mini-hdmi-c-male-to-standard-hdmi-a-female-cable/  
> https://www.raspberrypi.com/products/standard-hdmi-a-male-to-mini-hdmi-c-male-cable/  

Also, it will be on you to find a micro-USB dongle / micro-USB keyboard to be able to make inputs to the RPi.  

With all of this additional overhead, I'm sure you can see why SSH is a _way_ better option here. Less costly, more convenient, and accessible from your PC, phone, anything that has an SSH app.