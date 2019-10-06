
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


##  System Description

TODO

## System Setup

### Network Setup: 

In order to connect to the robot you should **setup your network** as described in the following [link](mbot_network_setup)

### Connect your pc to the robot

To connect (remotely) to the robot you should use the following command:

``` 
ssh mbot@<ROBOT_IP> 
```

* See robot's ip in the [link](mbot_network_setup)



### Launch the robot's basic functionalities (in the remote pc):

```
bringup_mbot
```

### Launch your nodes in your (local) pc:

To be able to connect to the roscore (runnning in the robot's pc) you should setup your ROS environment variables:

```
export ROS_MASTER_URI=http://<MBOT_IP>:11311 && export ROS_IP=`get_interface_that_pings <MBOT_IP> | get_ip_of_interface` 
```



##  Safety and Warnings:

1. 

##  Resources

