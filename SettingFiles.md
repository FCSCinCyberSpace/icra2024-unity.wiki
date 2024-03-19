This page describes the specifications of the configuration file for Interactive Customer Service.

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
  <td><center> 1 </center></td><td> teamName </td><td> string </td><td> Inter@ctiveCustomerService </td>
  <td> Team Name </td>
</tr>
<tr>
  <td><center> 2 </center></td><td> sessionTimeLimit </td><td> int </td><td> 300 </td>
  <td> Time limit of each session </td>
</tr>
<tr>
  <td><center> 3 </center></td><td> maxNumberOfTrials </td><td> int </td><td> 15 </td>
  <td> Max number of the trials </td>
</tr>
<tr>
  <td><center> 4 </center></td><td> isScoreFileRead </td><td> bool </td><td> false </td>
  <td> It is for recovery in case of some failure. <br>
  <strong>true:</strong> Start from the continuation of the score file. <br>
  <strong>false:</strong> Normal mode. </td>
</tr>
<tr>
  <td><center> 5 </center></td><td> playbackType </td><td> int </td><td> 0 </td>
  <td> <s>Playback mode <br>
  <strong>1:</strong> Record motions of scene objects. <br>
  <strong>2:</strong> Play the recorded motions. It is debug mode.</s></td>
</tr>
<tr>
  <td><center> 6 </center></td><td> bgmVolume </td><td> float </td><td> 0.01 </td>
  <td> BGM Volume. (between 0 and 1)</td>
</tr>
</table>


# IcsScore.txt

IcsScore.txt is a file recording the score output by the Interactive Customer Service program.  
This file records the score for the first session on the first line and the score for the second session on the second line.

An example of the IcsScore.txt is as follows.

```
20
18
0
8
```

If isScoreFileUsed in IcsConfig.json is **true**, this file is used to start subsequent tasks.


# TaskInfoXX.json

TaskInfoXX.json contains the contents of the task.  
**XX** in the file name is the session number. The file name for the first session will be TaskInfo01.json.

The items in the file are as follows.

|No | Item       | Example | Description  |
|:-:| ---------- | ------- | ------------ |
| 1 | message    | "Please get a chipstar." | Instruction message from the customer. |
| 2 | hasImage   | true                     | True if an image will be sent when sending instruction message, or false if not. |
| 3 | targetName | "chipstar_consomme-2000" | A product that customer want. |


# TaskImageXX.jpg

The image that the customer sends (shows) to the robot.  
If hasImage in TaskInfoXX.json is true, an image must be prepared.  
For example, if hasImage in TaskInfo02.json is true, then TaskImage02.jpg must be prepared.
