## Lab Prep

![image](https://github.com/seabar24/NET330/assets/71162295/0cce2905-dbec-4657-b4e4-e2c1760ae69c)

## Network Diagram

![image](https://github.com/seabar24/NET330/assets/71162295/f10762cd-9932-44a8-a36a-04f18658053e)

## Cisco Switch Configurations

* [North-Yonder-Wing-SW-Clinic](https://github.com/seabar24/NET330/blob/Home/North-Yonder-Wing-SW-Clinic.txt)
* [South-Yonder-Wing-SW-Admin](https://github.com/seabar24/NET330/blob/Home/South-Yonder-Wing-SW-Admin.txt)
* [Yonder-MLS](https://github.com/seabar24/NET330/blob/Home/Yonder-MLS.txt)

## Consoling into Switch
This involves using a console cable that connects to one of the three switches from the Lab Prep and directly into a USB port on your workstation.

From here, you ware gonna want to open `Device Manager` and under `Ports (COM & LPT)` you should see the USB Serial Port and the `COM#` it is using.

Power on the switch and go into PuTTY on your workstation. Under `Connection` > `Serial`, make a similar setup to this:

![image](https://github.com/seabar24/NET330/assets/71162295/77cebaab-923a-41e7-972b-569256055a40)

Once done, go into `Session` and select `Serial` set the COM port to the # from `Device Manager`. Then just hit enter and you're all set!

## Useful Commands for Cisco Configuration
> Some useful commands for configuration cisco switches.
### How set Hostname
![image](https://github.com/seabar24/NET330/assets/71162295/ae1169b9-d2b6-4fa3-ab27-2c27c88546f4)

### Enabling Routing
![image](https://github.com/seabar24/NET330/assets/71162295/d0655169-4600-4a4f-a347-2bb3b5da8788)

### Creating VLAN
![image](https://github.com/seabar24/NET330/assets/71162295/3de49c0f-11c0-4ff8-be33-c54c59095f47)

### Configuring Trunk Port
![image](https://github.com/seabar24/NET330/assets/71162295/582eb3c9-9ea9-4433-b092-079aa87afb2f)

### Saving Cisco Configuration
* `copy running-configuration startup-configuration` or `copy run start` 

This will save your current configuration and will start it up when rebooting!




