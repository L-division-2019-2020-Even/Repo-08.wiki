# 2. Conceptual Design and Product Architecture

## 2.1 Establishing Functions

|Sl.No|Functions
   |---|---
 1.|Set the game timing in seconds.
 2.|Hold the guns.
 3.|Start the timing.
 4.|Targets starts their movement.
 5.|Targets show up for limited time and then go down.                                                 
 6.|Hit the targets.
 7.|Targets must sense the output from the gun.
 8.|Increase in number of points of each player after each successful hit.
 9.|The game must go on for a particular duration set by the user.
10.|The game declares winner after completion of time.
11.|Player with the highest score will be the winner.


## 2.2 Function Tree

![](https://github.com/L-division-2019-2020-Even/Repo-08/blob/master/chat_function.png)

## 2.3 Function Clustering
![](https://github.com/L-division-2019-2020-Even/Repo-08/blob/master/clustering.png)

## 2.3.1 Subsystem identified

1.Target

2.Arena

3.Game Play

4.Indicator


## 2.4 Morphological Chart

![](https://github.com/L-division-2019-2020-Even/Repo-08/blob/master/chart_morph_1.png)
![](https://github.com/L-division-2019-2020-Even/Repo-08/blob/master/chart_morph_2.png)

## Concept Generation

### 2.5.1 Concept 1

![](https://github.com/L-division-2019-2020-Even/Repo-08/blob/master/IMG_20200211_144235.jpg)

### 2.5.1 Concept 2

![](https://github.com/L-division-2019-2020-Even/Repo-08/blob/master/IMG_20200211_144129.jpg)

### 2.5.1 Concept 3

![](https://github.com/L-division-2019-2020-Even/Repo-08/blob/master/IMG_20200211_144041.jpg)

### 2.5.1 Concept 4


![](https://github.com/L-division-2019-2020-Even/Repo-08/blob/master/IMG_20200211_143947.jpg)
# 2.6 Concept Selection

### 2.6.1 Weightage to objective
|SI No.|Objectives|Weightages
|---|---|---
1|Automaticity|9
2|Safety|8
3|User Interaction|6
4|Cost|5

### 2.6.2 Pugh Chart
|Objectives|Concept 1|Concept 2|Concept 3|Concept 4
|---|---|---|---|---
Automaticity|-|Datum|+|++
Safety|+|Datum|0|+
User Interaction|-|Datum|0|+
Cost|+|Datum|+|++
+Score|26|0|14|42
-Score|15|0|0|0
Total|11|0|14|42

### 2.6.3 Justification
|Concepts|Objectives|Given Score|Justification
|---|---|---|---
|Concept 1|||
||Automaticity|-|There is usage of guns manually.
||Safety|+|It is much safer than the Datum.
||User Interaction|-|It is not user friendly as there is no usage of any joysticks.
||Cost|+|It is less costlier than Datum.
|Concept 2|||
||Automaticity|Datum|It works fine with less user input.
||Safety|Datum|It is not safe if the shots fired from the BB gun hits any human.
||User Interaction|Datum|It is user friendly.
||Cost|Datum|It is very much costly due to the usage of display screens.
|Concept 3|||
||Automaticity|+|It works fine with less user input and there is movement both upwards-downwards and sideways.
||Safety|0|It is not safe if the laser fired from the laser gun hits any human for a short period of time.
||User Interaction|0|It is user friendly.
||Cost|+|It is less costlier than Datum.
|Concept 4|||
||Automaticity|++|It works fine with less user input and there is usage of servo motor and conveyor belt.
||Safety|+|It is much safer than the Datum.
||User Interaction|+|It is much more user friendly as there is usage of joysticks.
||Cost|++|It is very less costlier than Datum as the guns used here are self created.

### 2.6.4 Selected Design

![](https://github.com/L-division-2019-2020-Even/Repo-08/blob/master/IMG_20200211_143947.jpg)





