Welcome to the Repo-09 wiki!
# 1.**Problem Definition**
## **Need Statement**:-Laddu Making Machine

|Sl No.|Questions|Answers|Objective/Constraints/Functions|
|--|---------|-------|-------------|
|1.|Machine should be fixed or portable?|The machine should be portable|Objective|
|2.|What should be the maximum weight of the Machine?|The machine should be less than 4 kgs|Constraints|
|3.|What should be the Size of the Machine?|Dimension: 1.5ft x 1.5ft x 1.5ft|Constraints|
|4.|How many laddus should be made per minute?|2 balls per minute|Constraints|
|5.|What should be the size of the laddu?|It must prepare both small and big laddus|Objective|
|6.|Should the machine be user-friendly?|Yes|Objective|
|7.|What other features are expected?|It should have an indicator to signal process completion, it should be non-stick, it should also contain a dispenser for dispensing the laddus and speed control mechanism |Function|
|8.|What should be the cost of the machine?|It should be less than Rs.4000|Constraints|
|9.|Machine should be fully automatic or semi-automatic|It should be semi-automatic|Function

## 1.2 Basic Survey and requirements
|Sl No.|Observation from Surveys|Requirements|
|--|---------|-------|
|1.|Weight of Machine|It should be easy to carry and transportable|
|2.|Time of operation|It should work for a minimum of 3 hours|
|3.|Cost|Machine should be built with minimum budget|
|4.|No. of laddus per minute|The machine should make 2 laddus per minute|
|5.|Materials to be used|Materials used to build, must be non-toxic, non-stick and lightweight|


## 1.3 Identifying Client's Objectives
|SL no.| Objectives|
|-----|-----|
|1.|The machine should make laddus|
|2.|Machine should be portable.|
|3.|Machine should be User-friendly.|
|4.|Should consume very less power.|
|5.|Machine should have less maintenance.|
|6.|Machine should work on both normal electricity and in invertor too.|
|7.|Machine should be hygienic|
|8.|Machine should be semi-automatic|
### Problem definition version 1.1:- Design a semi-automatic dough ball making machine, which should be portable and user-friendly. The machine should consume less power and should have less maintenance and the machine should be hygienic. It should work on both normal electricity and invertor if the power supply goes.

## 1.4 Identify constraints
|Sl no.|Constraints|
|----|----|
|1.|Machine should weigh less than 4 kgs|
|2.|Dimension: 1.5ft x 1.5ft x 1.5ft|
|3.|Machine should make 2 laddus per minute|
|4.|Machine should work for a minimum of 3 hours|
|5.|Machine should cost less than Rs 4000|

### Problem definition version 1.2:- Design a semi-automatic laddu making machine, which should be portable and user-friendly. The machine should consume less power and should have less maintenance and it should be hygienic. It should work on both normal electricity and invertor if the power supply goes. The machine should weigh less than 4 kgs. The dimension of the machine is 1.5ft x 1.5ft x 1.5ft. It should work for a minimum of 3 hours continuously, making 2 laddus per minute. The cost of the machine should not be more than Rs. 4000.

## 1.5 Establish Functions
|Sl No.|Functions|
|-----|----|
|1.|Store the laddus|
|2.|It should have a rotating disk for rotating the laddus|
|3.|A dispenser to dispense the laddu|
|4.|Should have digital display|
|5.|It should have speed control mechanism|
|6.|A sensor to check if the dough is present or not|
|7.|One more sensor to count the number of laddus|

### Problem definition version 1.3:- Design a semi-automatic laddu making machine, which should be portable and user-friendly. The machine should consume less power and should have less maintenance and it should be hygienic. It should work on both normal electricity and invertor if the power supply goes. The machine should weigh less than 4 kgs. The dimension of the machine is 1.5ft x 1.5ft x 1.5ft. It should work for a minimum of 3 hours continuously, making 2 laddus per minute. The cost of the machine should not be more than Rs. 4000. There must be a container to store the laddus for some time. There must a rotating disk for rotating the laddus and a dispenser to dispense the laddus. There should be a sensor to check if the dough is present or not and more sensor to count the number of dough. The machine should have a digital panel display with a speed control mechanism for user-friendly operation.

# 2. Conceptual Design and Product Architecture
## 2.1 Establishing Functions
|Sl No.|Functions|
|---|-------|
|1.|Store the laddus|
|2.|Compressing the dough into laddu making mechanism|
|3.|Converting the dough into cylindrical strip|
|4.|Blade to cut the dough|
|5.|On/Off Switch|
|6.|Digital Display or buzzer|
|7.|A sensor to check is the dough is present or not|
|8.|A sensor to count the number of balls|
|9.|Speed control mechanism|

## 2.2 Function Tree

![Function_tree](https://github.com/H-Division-2019-2020-Even/Repo-09/blob/master/WhatsApp%20Image%202020-02-02%20at%209.07.05%20PM.jpeg?raw=true)

## 2.3 Function Clustering

![function_clustering](https://github.com/H-Division-2019-2020-Even/Repo-09/blob/master/Function_clustering.jpeg?raw=true)

### 2.3.1 Sub Systems Identified 
              1. Dough storing unit 
              2. Making laddu unit 
              3. Indication Unit
              4. Casing Unit

## 2.4 Establishing Means –Morphological Chart 

![Morph_chart](https://github.com/H-Division-2019-2020-Even/Repo-09/blob/master/Morph_chart.jpeg?raw=true)

## 2.5 2.5 Concept Generation 
   
### 2.5.1 Concept 1 

![Concept_1](https://github.com/H-Division-2019-2020-Even/Repo-09/blob/master/My_concept_1_.jpeg?raw=true)

### 2.5.2 Concept 2
![concept 2](https://github.com/H-Division-2019-2020-Even/Repo-09/blob/master/untitled.png?raw=true)

### 2.5.3 Concept 3
![concept 3](https://github.com/H-Division-2019-2020-Even/Repo-09/blob/master/concept%203.jpeg?raw=true)
       
### 2.5.4 Concept 4
![concept 4](https://github.com/H-Division-2019-2020-Even/Repo-09/blob/master/concept%204.jpeg?raw=true)

# 2.6 Concept Selection
## 2.6.1 . Weightage selection of objective
|Sl No.|Objectives|Weightages|
|---|-------|-------|
|1.|Machine should be portable| 7 |
|2.|Machine should be hygienic| 9 |
|3.|User-Friendly| 8 |
|4.|Machine should have less maintenance| 7 |
|5.|Machine should consume less power| 6 |
|6.|Machine should be semi-automatic| 9 |

## 2.6.2 Pugh Chart 
| Objectives | Concept1 | Concept 2| Concept 3| Concept 4|
|-------|-------|--------|----------|-------|
|User Friendly|++|+|Datum|+|
|Semi-Automatic|+|-|Datum|+|
|Hygenic|+|+|Datum|-|
|Portablity|-|-|Datum|+|
|Cost|-|+|Datum|-|
|Power Consumption|+|-|Datum|+|
|+ score|+47|+23|0|+30|
|- score|-13|-21|0|-14|
|total|+34|+2|0|+16|

 
 
# 3 Virtual Implementation
## 3.1 Image of 3D modeling of each subsystem and assembly of the entire system. 
### Subsystem-1
![subsystem_1_photo_1](https://github.com/H-Division-2019-2020-Even/Repo-09/blob/master/subsystem_1_photo_1.png?raw=true)

![subsystem-1-photo-2](https://github.com/H-Division-2019-2020-Even/Repo-09/blob/master/subsystem_1_photo_2.png?raw=true)

### Subsystem-2

![subsystem_2](https://github.com/H-Division-2019-2020-Even/Repo-09/blob/master/subsystem_2_photo_1.png?raw=true)

### Subsystem-3

![subsystem-3](https://github.com/H-Division-2019-2020-Even/Repo-09/blob/master/subsystem_3.png?raw=true)

### Final Assembly
![final_assembly_photo_1](https://github.com/H-Division-2019-2020-Even/Repo-09/blob/master/final_assembly_photo1.png?raw=true)

![final_assembly-photo-2](https://github.com/H-Division-2019-2020-Even/Repo-09/blob/master/final_assembly_photo2.png?raw=true)

# 4. Circuit diagram of each subsystem and the entire system. 
 ## Subsystem-1
![subsystem-1](https://github.com/H-Division-2019-2020-Even/Repo-09/blob/master/MY_circuit%20diagram.PNG?raw=true)

## Subsytem-2
![circuit_dia_2](https://github.com/H-Division-2019-2020-Even/Repo-09/blob/master/subsystem2.png?raw=true)

# Flowchart of each subsystem and the entire system
## subsystem 1

![subsystem_1](https://github.com/H-Division-2019-2020-Even/Repo-09/blob/master/chirag_flowchart.PNG?raw=true)

## subsystem 2

![subsystem-2](https://github.com/H-Division-2019-2020-Even/Repo-09/blob/master/WhatsApp%20Image%202020-05-09%20at%2011.28.26%20AM.jpeg?raw=true)

## Entire Flowchart

![Entire_flowchart](https://github.com/H-Division-2019-2020-Even/Repo-09/blob/master/flowchart_entire.jpg?raw=true)

#  BOM(Bill of material) of the system
## susbsytem-1
![BOM_1](https://github.com/H-Division-2019-2020-Even/Repo-09/blob/master/my_bom.png?raw=true)

## subsystem-2
![BOM-2](https://github.com/H-Division-2019-2020-Even/Repo-09/blob/master/BOM-2.png?raw=true)

## subsystem-4
![BOM_4](https://github.com/H-Division-2019-2020-Even/Repo-09/blob/master/BOM-4.png?raw=true)

## Entire BOM 
![entire_bom](https://github.com/H-Division-2019-2020-Even/Repo-09/blob/master/entirebOM.png?raw=true)

# Attachments of all the 3D part model (.ipt files) and assembly (.iam files).

[zip_iam_ipt](https://github.com/H-Division-2019-2020-Even/Repo-09/blob/master/zip_ipt_iam.zip)
# Battery Sizing and Motor Sizing
### Motor for Subsystem-1
     Load Torque = (m*g*D)/2
      m = 1.5 kg
      g = 9.8 m/s
      D = 0.02 m
      Therefore Load Torque is 0.1.47 => 1000 rpm motor

### Motor for Subsystem-2
             60 rpm motor

### Motor for Subsystem-3
             100 rpm motor

### Battery Sizing
          Power, P= (2*pi*N*T)//60 
             P1 = (2*3.14*1000*0.147)/60 = 15.3
             P2 = 12.566
             P3 = 10.26
              P1/V=1.25 A
              P2/V=1.04A
              P3/V=0.855 A
            Total Current = 1.25+1.04+0.855 = 3.145 A.
 
# Functional specification 

## Subsystem-1 
###  Function: Dough Intake and push to the cutter
     Parts used: Container, Helical Screw, Dc motor, cylindrical pipe outlet.  
     Function Specification: The dough is put into the container(the hopper). Then it is pushed into the cylindrical pipe outlet using a helical screw which is placed inside the hopper so that the dough comes out in cylindrical shape for the cutting part.

## Subsystem-2
### Function: Dough Cutting part
    Parts used: Blade Holder, Blade, Dc motor, IR-Sensor
    Function Specifications: When the dough comes out of the cylindrical pipe outlet, it cut into small cylindrical stips using an aluminum strip which is used as a blade. There is IR_sensor to count the number of small cylindrical balls.

## Subsystem-3
### Function:Dough balls rotating section
    Parts Used: A circular Disk/plate, A lid.
    Function Specification: After the cylindrical-shaped is being cut into small balls, these balls move to a rotating disk from which the dough balls become more circular and acquire accurate shape and size from where they are pushed out to a dispenser.

## Subsystem-4
### Function: To hold the hopper/Container
    Parts used: Rectangular Base, Rectangular Legs
    Function Specification: It has 4 rectangular legs, with a base on top. It is used to hold the container/hopper.

# Code for Machine

[Code_for_Machine](https://github.com/H-Division-2019-2020-Even/Repo-09/blob/master/code_for_machine.txt)