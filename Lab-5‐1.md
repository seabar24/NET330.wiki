## Packet Tracer Download

* [Lab 5-1](https://champlain.instructure.com/courses/2088102/assignments/31053556/submissions/4076874?download=284748605)

## Network Diagram

![image](https://github.com/seabar24/NET330/assets/71162295/1cb17aaf-4bef-48cf-9cbb-ea8eb44f7e6c)

## DNS Server Setup

For DNS Server setup, you must first assign the appropriate IP Address, Subnet Mask, and Default Gateway. Then connect it to the `Data Center Core` switch.

Next go within the `Service` tab, and select `DNS` as the service. Make sure this is turned on.

From there, you are going to add `A Records`, this is so that the devices within the network and resolve DNS Queries by using the name of the server instead of the IP Address.

Make similar configurations for the DNS Server as this:

![image](https://github.com/seabar24/NET330/assets/71162295/1dea2fc1-d3ef-4408-92d6-d7038d1fd3da)

### DHCP Server

You're going to want to go back into the DHCP Pool for each VLAN and assign the DNS Server as your DNS Server's IP Address. As well as adding the DNS Server Address to the DHCP Server's DNS Address.

![lab5-1ss1](https://github.com/seabar24/NET330/assets/71162295/26ded104-72ed-4698-900d-2e46ca239b9d)

![lab5-1ss2](https://github.com/seabar24/NET330/assets/71162295/d72d8d97-2913-4250-866d-43bd43c25eca)

## Troubleshooting

The only real error I had in this lab was setting up DHCP. Though this was fixed by adding the helper-address to all the correct core and MLS switches on each VLAN. 

I tried doing DNS on all VLANs, though I've come to the conclusion that it may have to be multiple DNS server's that are connected to each different VLAN. Or maybe I'm doing something wrong, because DNS Queries will only work on VLAN 1. 
