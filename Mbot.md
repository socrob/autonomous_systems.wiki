***


## MOnarCH robot introduction

The MOnarCH robot, mbot or Gasparzinho (little Casper) is the outcome of a research project called the [MOnarCH](http://monarch-fp7.eu/) project.
Is was originally designed to interact with children in hospitals.
Nowadays other FCT projects, such as HARODE, re-utilize this robot for their own goals.
HARODE FCT project stands for "Human Aware Robots in Domestic Environments" and is the project that currently benefits SocRob economically speaking.

In Institute for Systems and Robotics (ISR) there are 3 robots (mbot01, mbot05, mbot07). mbot01 is used by prof. João Sequeira research group.
mbot05 and mbot07 are used by SocRob@Home and were extended with a Cyton Gamma 1500 Robai arm with 7 degrees of freedom. SocRob@Home team created a custom gripper (designed by Diogo "Tec" Serra, former lab technician).
The arm is composed of Dynamixel motors joint together by 3D printed parts.
Additionally was installed a GPU (GeForce GTX 1060 AERO, a rather powerful GPU for a mobile robot), that is used to run functionalities that require powerful parallel processing, like realtime object perception and natural language understanding.
mbot05 and mbot07 are built with the same components and have the same software, in fact they are meant to
be identical twins (although they still have subtle differences).

To know a bit more about the robot hardware details check [this](http://users.isr.ist.utl.pt/~jseq/MOnarCH/Deliverables/D2.2.1_update.pdf), in particular pages 48-51 to consult the robot operation manual.


***

##  System Description

***

## System Setup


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




