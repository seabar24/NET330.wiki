## Packet Tracer Download

* [Lab 6-1](https://drive.google.com/file/d/1RovdpxjgWyphNu5LPX-U9XxPx5UdPUvP/view?usp=sharing)

## Network Diagram

![image](https://github.com/seabar24/NET330/assets/71162295/3677af28-c542-4c88-8fa5-240702010af7)

## NAT Interfaces
The following commands will allow for `inside` and `outside` routing in NAT. This is used to have the `inside` interface be the traffic coming from outside going back in, while the `outside` interface is traffic coming from within the network going outbound.

`R1(config)#interface fastEthernet 0/0`

`R1(config-if)#ip nat inside`

`R1(config-if)#exit`

`R1(config)#interface serial 0/0/0`

`R1(config-if)#ip nat outside`

`R1(config-if)#exit`

In this example, the `inside` interface is set to the 10.0.0.2 server, while the `outside` interface is set to the serial interface towards Router 0.

## Static NAT
This command will set a static NAT address for an inside address, the 10.0.0.2 server, to be seen outside as 50.0.0.1.

`R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1`

This sets it statically, meaning the only IP that 10.0.0.2 will be able to be seen as outside the network is 50.0.0.1, and the 10.0.0.2 server is the only one that can use 50.0.0.1. 