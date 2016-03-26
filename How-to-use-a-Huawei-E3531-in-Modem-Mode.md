# How to use a Huawei E3531 in Modem Mode

## Install RASPBIAN JESSIE

Download Raspbian Jassie https://www.raspberrypi.org/downloads/raspbian/ and copy image to your SD card, see https://www.raspberrypi.org/documentation/installation/installing-images/README.md for detailed installation instruction.

## Add customized usb_modeswitch configuration

Create a file with name "12d1:1f01" in /etc/usb_modeswitch.d with following content

    # Huawei E353 (3.se)
    
    TargetVendor=  0x12d1
    TargetProduct= 0x1f01 
   
    MessageContent="55534243123456780000000000000011062000000100000000000000000000"
    NoDriverLoading=1

## Reboot the Raspberry Pi

    sudo reboot

## Verify Modem Mode is active now

Run commmand

    dmesg|grep USB

last lines of output should now show it attached to ttyUSBX

    [  153.452085] option1 ttyUSB0: GSM modem (1-port) converter now disconnected from ttyUSB0
    [  153.452879] option1 ttyUSB1: GSM modem (1-port) converter now disconnected from ttyUSB1
    [  153.458673] option1 ttyUSB2: GSM modem (1-port) converter now disconnected from ttyUSB2
