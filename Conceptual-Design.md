# Black Box

**Black box is hypothetical box that shows only the Input (Data, Materials and Energy) and Output**


![](https://github.com/C-Division-2019-2020-Odd/Repo-05/blob/master/BLACBOX.jpg)


# Functional Decomposition


| Sl.no | |
|--|--|
| 01 | Providing Energy |
| 02 | Storing Caps |
| 03 | Taking Bottle |
| 04 | Sensing Bottle |
| 05| Capping Bottle |
| 06| Completion process |


# Functional Tree 


![](https://github.com/C-Division-2019-2020-Odd/Repo-05/blob/master/TREE.jpg)



# User Action and Machine Behavior Table

| Sl.no | User Action | Sl.no | Machine Behaviour |
|--|--|--|--|
| 01 | Switching on the Machine |
| 02 | Placing the Bottle |  |  |  |
|  |  | 03 | Sensing of Bottle |
|  |  | 04 | Checks the availability of caps |
|  |  | 05| Cap gets arranged at the mouth of bottle |
|  |  | 06| Rotates the cap at the mouth of bottle |
|  |  | 07 | Bottle gets capped |
|  |  | 08 | Completion process |
| 09 | Person collects the Capped Bottle |  |  |


# Glass Box

  **Glass box**  *shows the functions  done  inside  the Machine  that  are  being  masked  in*   **Black box**

| INPUT | Functions | OUTPUT |
|--|--|--|
| Electrical Energy | **==>** Energy Conversations **=>** Switching on machine | Sound energy
| Switch and Program Command of Arduino | **==>** Starting of Machine **=>** Moving of conveyor belt **=>** Takes the placed Bottle towards capping section **=>** Sensor senses Bottle and starts  capping |
| Bottles and Caps | Stores Caps and placing of Bottle on belt **==>** Sensor senses Bottle and starts capping |
|  | Conveyor belt moves forward after completion of capping **==>** | Dispensing of Capped Bottle






![](https://github.com/C-Division-2019-2020-Odd/Repo-05/blob/master/Glass%20box.jpg)


# MORPHOLOGICAL CHART

![](https://github.com/C-Division-2019-2020-Odd/Repo-05/blob/master/Presentation1.jpg)



# 4 Different concepts
1.
![](https://github.com/C-Division-2019-2020-Odd/Repo-05/blob/master/IMG20190915143205.jpg)

2.
![](https://github.com/C-Division-2019-2020-Odd/Repo-05/blob/master/IMG_20190915_143226.jpg).                                       
3.                               ![](https://github.com/C-Division-2019-2020-Odd/Repo-05/blob/master/aa4db912-db29-4174-8b9d-a19755f1ab54.jfif)
4

![](https://github.com/C-Division-2019-2020-Odd/Repo-05/blob/master/IMG_20190929_182627.jpg)


# Motor Sizing
Number of motors used in our Bottle Capping Machine are listed below :-

|So.no|No.of motors used|Position if motors|Kind of motor needed|
|--|--|--|--|
| 01 | 1 | Capper| DC/Stepper | |
| 02 | 1 | Bottle Platform |  DC/Stepper |
| 03 | 1 | Cap placer | DC/Stepper |
| 04 |  | | |

# SUBSYSTEMS

![](https://github.com/C-Division-2019-2020-Odd/Repo-05/blob/master/Untitled.jpg)# Assign Weight

| Objectives | Weight | 
| -- | -- |
| Portability | 6 |
| Safety | 8 |
| Indication | 5 |
| Weight | 4 |
| Cost | 3 | 



# Pug Chart
| Objectives | Idea 1 | Idea 2 | Idea 3 | Idea  4 |
|--|--|--|--|--|
| Portability | Datum | + | + | - |
| Indication | Datum | + | - | - |
| Weight | Datum | - | - - | - |
| Safety | Datum | - | + | + |
| Cost | Datum | - | + | + |
| + Score| 00 | 11 | 17 | 11 | 
| - Score | 00 | 15 | 13 | 15 | 
| Total | 00 | -4 | 4 | -4 | 


