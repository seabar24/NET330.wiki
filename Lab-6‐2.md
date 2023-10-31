## Packet Tracer Download

* [Lab 6-2](https://drive.google.com/file/d/1OrzOmuaPnnW1fJXbXb5ye8tnAhsUmjXO/view?usp=sharing)

## Network Diagram

![image](https://github.com/seabar24/NET330/assets/71162295/fc610fc2-b172-4104-9131-d80e31bc7a84)

## PAT Configuration
First the `inside` and `outside` interfaces must be set for the router. 

In this lab, Router1's FastEthernet0/0 is set to `inside` while the Serial0/0/0 is set to the `outside`.

Next will be creating the Address Pool for the internal clients that use 192.168.x.x as their IP's to pull from. In this case, there is only one IP Address in the pool.

`R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0`

Afterwards, create an access-list to allow the 192.168.x.x clients to pull from the address pool.

`R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255` <-- Wildcard subnet mask when doing access-list.

Finally, we assign the NAT interface to have the `inside` addresses be able to pull from the `test` pool, with `overload` saying many can use the same IP Address from the pool.

`R1(config)#ip nat inside source list 1 pool test overload`

## Simulation Mode and Packet Filtering

Simulation Mode is a feature within packet tracer that can help with troubleshooting a network issue. 

At the bottom right, you will see it next to `Realtime`. It will take you step-by-step along the different protocols that you can filter through.

![image](https://github.com/seabar24/NET330/assets/71162295/5db4cf05-a587-418e-b2cc-e007ed27d956)

By clicking `Edit Filters` you can edit what is filtered through the simulation to try and troubleshoot a specific protocol and where it might be failing. You can also click `Show All/None` for a quick way to erase all filters and pick a couple of filters if you desire that.

![image](https://github.com/seabar24/NET330/assets/71162295/98b9bda9-6aa2-45d4-840f-9bb35f25239b)
