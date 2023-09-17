## Packet Tracer Download

* [Lab 3-2](https://champlain.instructure.com/courses/2088102/assignments/31053552/submissions/4076874?download=282587051)

## Network Diagram

![image](https://github.com/seabar24/NET330/assets/71162295/64eb0b56-d35b-401a-abf0-f743cef5e545)

## DHCP Setup in Packet Tracer
For DHCP setup, first we need a Server to be added to out network. This Server end device will be named `DHCP-01`.

Go within the Services tab of the Server and enable DHCP.
### Server Pools
Adding Server Pools can be done within the DHCP Services tab on the Server. 
* Pool Name - Name for the DHCP Pool of Addresses
* Start IP Address - The start of the DHCP Pool of Addresses. This will be the first Address pulled from the DHCP Server in a specific VLAN.
* Maximum Number of Users - Sets the total amount of users that can be pulled within the subnet range with the first IP being the starting IP Address.
* Default Gateway - Set this based on the VLANs Default Gateway Address being assigned.
* DNS is set to `0.0.0.0`
* Subnet mask should be set to correct VLAN's subnet mask.
* Max Users should be set to the amount of hosts required for each VLAN.
Once done, add the Pool to the rest of the DHCP Server Pool.
### Commands
This is done in the `East-Core-Switch` for routing DHCP addresses across the network.
* Go within each VLAN interface and set the DHCP Server's IP Address so that each VLAN is pointed back towards it to get an address.
* `config t`
* `interface vlan x` - x being the VLAN's number. (i.e. 100,110,130,140).
* `ip helper-address x.x.x.x` - This will point the vlan towards the DHCP Server to receive an address from the corresponding pool.
### Changing Static to DHCP
Go within each device on the network and change the Gateway from static to DHCP. This should change the IP Addressing of each device from static to grabbing an address from the DHCP Server. You can then test by pinging another system.