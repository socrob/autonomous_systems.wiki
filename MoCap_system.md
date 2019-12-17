## Wiki Mocap
On your catkin workspace src folder:
    
    git clone https://github.com/ros-drivers/mocap_optitrack.git
    cd mocap_optitrack
    catkin build --this
    source ~/.bashrc
    vim /src/mocap_optitrack/config/mocap.yaml
    
You should have the following:
    
    #
    # Definition of all trackable objects
    # Identifier corresponds to Trackable ID set in Tracking Tools
    #
    rigid_bodies:
        '1':
            pose: Robot_1/pose
            pose2d: Robot_1/ground_pose
            child_frame_id: Robot_1/base_link
            parent_frame_id: world
    optitrack_config:
            multicast_address: 224.0.0.1
            command_port: 1510
            data_port: 1511
            
Launch Mocap:

    roslaunch mocap_optitrack mocap.launch
    
## Wiki Mocap with your ROBOT

Make sure ROBOT is connected to the Wifi Network: ROAH24

Make sure your PC is connected to the Wifi Network: ROAH24

Run the following command to connect yourself to the robot with the static IP:

    export ROS_MASTER_URI=http://<ROBOT_IP>:11311
    
    rostopic list
    
You should have topics from both `/mocap_optitrack` and `/<ROBOT>`

## Wiki Motive-v2

1. You should use the arrow with 5 markers. 
2. Select the markers of the arrow (some extra markers might be detected by mistake)
3. right click (mouse) Select as rigid body

Make sure the software is recognizing your Rigid Body.

Move it around and see the corresponding movement.

The settings should look similar to the following:

(Menu: View -> Data Streaming Pane)

![Optitrack Streaming Engine](https://github.com/socrob/autonomous_systems/blob/master/resources/img/optitrack_settings.PNG "OptiTrack Streaming Engine")

(Menu: View -> Assets Pane; View -> Rigid Body Pane)

![Rigid Body](https://github.com/socrob/autonomous_systems/blob/master/resources/img/optitrack_settings_2.PNG "Rigid Body")

This local interface communicates with ROAH24.

### Acknowledgements

Special thanks to the students Pedro Santos, João Pinho, João Freitas and João Revés for developing and sharing this wiki page.