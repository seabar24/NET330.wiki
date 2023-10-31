## Packet Tracer Download

* [Lab 8-1B](https://drive.google.com/file/d/1-T180UgdzClT5D4k8GmaqRYbNJ2R5_LF/view?usp=sharing)

## Network Diagram

![image](https://github.com/seabar24/NET330/assets/71162295/ea69541a-b250-43b9-ba85-1d28324b9db9)

## OSPF Configuration
For this lab we are trying to setup OSPF across several routers based on this Address Table. `X` in this example is 24:

![image](https://github.com/seabar24/NET330/assets/71162295/380a6ef9-be89-4530-96aa-97ad3f397823)

Within the OSPF, we'll be advertising the network addresses for each of the neighbor addresses within the other routers. 

### West Router 
![image](https://github.com/seabar24/NET330/assets/71162295/0a2e88e9-729d-48e8-8616-aae73f41d699)

![image](https://github.com/seabar24/NET330/assets/71162295/ca936cc3-d6c5-43e1-bae6-58f01821c60e)
### East Router
![image](https://github.com/seabar24/NET330/assets/71162295/e318a40c-d4d0-427a-baa9-4d16393cda85)

![image](https://github.com/seabar24/NET330/assets/71162295/45503a1f-5d8e-43b7-bfa6-c17fbf808364)
### DataCenter
![image](https://github.com/seabar24/NET330/assets/71162295/412628ac-027f-4229-a361-6c70b4478f94)

![image](https://github.com/seabar24/NET330/assets/71162295/51ac4000-e3a9-487f-bf95-8c069cb16a04)
### Border
![image](https://github.com/seabar24/NET330/assets/71162295/82dfc890-746f-4d81-b840-3dcf9eef2042)

![image](https://github.com/seabar24/NET330/assets/71162295/7327ac44-7535-46f9-9f23-8c13c73bcf03)

## OSPF Commands

`router ospf #` 
- Replacing # with the number you want for the OSPF Router

`#(config-router) network x.x.x.x wildcard_mask area #` 
- Replace x.x.x.x with the network you want to advertise as well as the wildcard subnet mask for that network. 
- Replace # after area with the number you want the area to be called.