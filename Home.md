# Interactive Customer Service

This wiki pages describe one of the competition tasks, 'Interactive Customer Service'.

![CommunicationImage](./images/CommunicationImage.png)

[The application of the interactive customer service](https://github.com/FCSCinCyberSpace/icra2024-unity) runs on Windows. This application has been created in [Unity](https://unity.com/) and is based on [SIGVerse](https://github.com/SIGVerse/sigverse_unity_project/wiki).  
Competitors must create [a robot controller in ROS](https://github.com/FCSCinCyberSpace/icra2024-ros).  
On the Ubuntu computer, the rosbridge server and the robot controller created by the competitor are executed.

Basically, the interactive customer service and the robot controller communicate by sending and receiving text messages.  
However, the interactive customer service may also send an image to the robot controller.

The robot controller controls the robot avatar by sending text messages.   
The interactive customer service also sends the robot status to the robot controller at regular intervals.

Please see another pages for details.

## Detail Pages

- [Screen](Screen)
- [Task Flow](TaskFlow)
- [Environment Setup](EnvironmentSetup)
- [ROS Message](RosMessage)
- [Setting Files](SettingFiles)
- [Goods List](GoodsList)
