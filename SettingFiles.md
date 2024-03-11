A list of the settings file is as follows:
1. SIGVerseConfig / InteractiveCustomerService / IcsConfig.json
1. SIGVerseConfig / InteractiveCustomerService / IcsScore.txt
1. SIGVerseConfig / InteractiveCustomerService / TaskInfoXX.json
1. SIGVerseConfig / InteractiveCustomerService / TaskImageXX.jpg

For configuration files of SIGVerse please refer to following website.  
https://github.com/RoboCupatHomeSim/common-unity/wiki/SettingFiles


# IcsConfig.json

Config file containing basic information about the competition.

<table>
<tr><th> No </th><th> Name </th><th> Type </th><th> Example </th><th> Description </th></tr>
<tr>
  <td> 1 </td><td> teamName </td><td> string </td><td> Inter@ctiveCustomerService </td>
  <td> Team Name </td>
</tr>
<tr>
  <td> 2 </td><td> sessionTimeLimit </td><td> int </td><td> 300 </td>
  <td> Time limit of each session </td>
</tr>
<tr>
  <td> 3 </td><td> maxNumberOfTrials </td><td> int </td><td> 15 </td>
  <td> Max number of the trials </td>
</tr>
<tr>
  <td> 4 </td><td> isScoreFileRead </td><td> bool </td><td> false </td>
  <td> Read IcsScore.txt or not. <br>
  It is for recovery in case of some failure. <br>
  <strong>true:</strong> Start from the continuation of the score file. <br>
  <strong>false:</strong> Normal mode. </td>
</tr>
<tr>
  <td> 5 </td><td> playbackType </td><td> int </td><td> 0 </td>
  <td> ~~Playback mode~~ <br>
  <strong>1:</strong> Record motions of scene objects. <br>
  <strong>2:</strong> Play the recorded motions. It is debug mode.</td>
</tr>
<tr>
  <td> 6 </td><td> bgmVolume </td><td> float </td><td> 0.01 </td>
  <td> BGM Volume. (between 0 and 1)</td>
</tr>
</table>


# IcsScore.txt

IcsScore.txt is a file recording the score output by the Interactive Customer Service program.  
This file records the score for the first task on the first line and the score for the second task on the second line.

An example of the IcsScore.txt is as follows.

```
20
18
0
8
```

If isScoreFileUsed in IcsConfig.json is **true**, this file is used to start subsequent tasks.


# TaskInfoXX.json

TaskInfoXX.json is a file recording information about relocatable objects output by the Handyman program.  
The names of objects to grasp as well as the position and orientation of the graspable objects and other information are saved in the JSON format.  
**XX** in the file name is the attempt number of the task. EnvironmentInfo01.json would be the name of the file for the first attempt of a task.  

If isGraspableObjectsPositionRandom is **true** in HandymanConfig.json, the position and orientation of graspable objects is determined randomly on execution and output as this file.  
(Then you need to manually correct the task message properly.)

If isGraspableObjectsPositionRandom is **false**, the existing EnvironmentInfoXX.json file is used to arrange graspable objects.

The items in the file are as follows.

|No | Item       | Example | Description  |
|:-:| ---------- | ------- | ------------ |
| 1 | message    | "Please get a chipstar." | First instruction message |
| 2 | hasImage   | true                     | Whether to send images or not |
| 3 | targetName | "chipstar_consomme-2000" | A product that customer want |


# PlaybackXX.dat

PlaybackXX.dat is the file recording the movement of objects during the competitive task output by the Handyman program.  
This is a time-series data file that primarily records the position and orientation of objects that can be moved (robot, graspable objects, non-kinematic objects, etc.).  
This file is used to replay and confirm the movements of the robot that have been recorded.

**XX** in the file name is the attempt number of the task. Playback01.dat would be the name of the file for the first attempt of a task.

This file is output if playbackType in HandymanConfig.json is **1**.

If playbackType is **2** in HandymanConfig.json, the program loads Playback**00**.dat to play back the robot and movement of the objects in the scene that have been recorded.  
Therefore, if you would like to replay attempt 12 of a task, rename Playback12.dat in which the information has been recorded as Playback00.dat to use that file for playback.
