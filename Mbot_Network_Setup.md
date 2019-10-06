
In the lab, preferred usage to the RSBB network, and use ISR as secondary.



### RSBB network setup

### mbot5


- mbot5 PC IP

        10.2.0.23

- a network configuration on the robot's PC with the following values needs to be created:

        network name : ROAH5
        device : enp2s0
        automatically connect to net : True
        IPv4 settings: address: 10.2.0.23 Netmask: 24, gateway: 10.2.0.1, DNS servers: 10.2.0.1



### mbot7

- mbot7 PC IP

        10.2.0.21

- a network configuration on the robot's PC with the following values needs to be created:

        network name : ROAH5
        device : enp2s0
        automatically connect to net : True
        IPv4 settings: address: 10.2.0.21 Netmask: 24, gateway: 10.2.0.1, DNS servers: 10.2.0.1



***

### ISR network setup

### mbot5

- mbot5 PC IP

        10.1.15.14

- a network configuration on the robot's PC with the following values needs to be created:

        network name : mbot05
        device : enp2s0   
        automatically connect to net : True
        IPv4 settings: address: 10.1.15.14 Netmask: 16, gateway: 10.1.15.13, DNS servers: 10.0.0.1,10.0.0.2


### mbot7

- mbot7 PC IP

        10.1.15.20

- a network configuration on the robot's PC with the following values needs to be created:

        network name : mbot07
        device : enp2s0   
        automatically connect to net : True
        IPv4 settings: address: 10.1.15.20 Netmask: 16, gateway: 10.1.15.19, DNS servers: 10.0.0.1,10.0.0.2


***
