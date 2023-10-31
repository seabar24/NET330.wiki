## Packet Tracer Download

* [Lab 9-2](https://drive.google.com/file/d/1diYR-KeBcl_85qo0866yTftgp-8Mb7UR/view?usp=sharing)

## Network Diagram

![image](https://github.com/seabar24/NET330/assets/71162295/65273d97-5eab-4ab5-80b7-f1cd4b59cb38)

## BGP Configuration/Setup

First we must set the default route for `BTV Router` in order to advertise to other routers in the area the route for the Foster Network.

Go within configuration terminal of `BTV Router` and type the command: 

`default-information 0.0.0.0 0.0.0.0 x.x.x.x`
- Replace x.x.x.x with your default route
- In this example, the default route is set to 192.168.2.1 or the Vermont-ISP gateway

Also within the `BTV Router`, we set the default route within the OSPF on the Foster network to send out to other routers. This done with the command:

`default-information originate`

Next with setup the BGP for `BTV Router`. Run the command:

`router bgp #`
- Replace # with the AS (Automated System) Number for the network

Once we entered the bgp-config, we need to identity the peers within the network. We do this by running the command:

`(config-router) neighbor x.x.x.x remote-as #`
- Replace x.x.x.x with the peer's network address
- Replace # with the AS Number of the network

Within the `BTV Router` specifically we need to run a command to advertise the OSPF within the Foster Network. We do this by running the command:

`(config-router) redistribute ospf 1`

For the other routers within the network, we must advertise the networks the routers are trying to reach that are within the area of the router. This is done by going within the bgp configuration and running the command:

`(config-router) network x.x.x.x mask _._._._`
- Replace x.x.x.x with the network address
- Replace _._._._ with the subnet mask

## Router Configs
Here will be the BGP Configuration on each router.
### BTV Router
![image](https://github.com/seabar24/NET330/assets/71162295/d9caf0b6-f128-40df-a52c-ebf8ac86a0e9)

### Vermont-ISP
![image](https://github.com/seabar24/NET330/assets/71162295/51e1c97d-2d75-48e3-90cd-4eb8fb947cf3)

### Pacific-ISP
![image](https://github.com/seabar24/NET330/assets/71162295/90b79f32-e264-4691-9728-eaa666d9782f)

### Customer Co.
![image](https://github.com/seabar24/NET330/assets/71162295/9bef8f93-12bd-433d-aa71-bd006dbf6ace)

### Partner Co.
![image](https://github.com/seabar24/NET330/assets/71162295/45c26e99-9a02-467a-83d9-cf9613853565)

## BGP Commands

`router bgp #`
- Creates BGP Config

`(config-router) neighbor x.x.x.x remote-as #`
- Identifies peers

`(config-router) redistribute ospf #`
- Routes OSPF to other routers in the area

`(config-router) network x.x.x.x mask _._._._`
- Advertises other networks in the area




