# Concept Selection and Product Architecture

1.Portable

2.Speed

3.Cost

4.Automatic

5.Ease of use

Weightage for the Objectives:

|Objectives|Weightage|
|-|-|
|Automatic|9|
|Ease of use|7|
|Speed|6|
|Cost|5|
|Portable|3|

PUGH chart:

|Objectives|Weightage|Design idea 1|Design idea 2|Design idea 3|Design idea 4|
|-|-|-|-|-|-|
|Automatic|9|++|+|--|DATUM|
|Ease of use|7|+|+|+|DATUM|
|Speed|6|+|-|-|DATUM|
|Cost|5|-|++|+|DATUM|
|Portable|3|+|+|+|DATUM|
|+Score|-|34|29|15|-|
|-Score|-|5|6|24|-|
|Total|-|29|24|-9|-|

The Best concept selected is : Design 1

## Justification : 

|Design No.|Objective|Score given|Justification|
|-|-|-|-|
|1|Automatic|+18|As the model includes power of/on button,It as automatically regulated further by user actions|   
||Ease of use|+7|This design doesn't include complicated user actions|
||speed|+6|Its speed is normal enough to sort the gems|| 
||cost|+5|As seen in the design,Highly standard parts are used which are expensive.|
||portable|+3|since the model seems very compact.The machine can be portable|
|2|Automatic|+9|Its not Automatic|
||Ease of use|+7|It is not much easy bcoz storage unit is too small||
||speed|-6|Use of high standard motors to increase the speed is not seen||
||cost|+10|This design includes very less components and the machine is made up cardboard.Hence,the machine does not cost more.|| 
||portable|+4|Though the machine is shown compact.It is not much comfortable to carry.|
||
|3|Automatic|-18|This machine working inlcudes manual work.Hence,the machine may not be as automatic as compared to other machines|
||Ease of use|+7|There is less usage of mechanical parts seen.so it is not much easy to do without the mechanical parts.|
||speed|-6|This machine is manually operated,soo the speed is very slow|
||Cost|+10|The machine does not include much of electronic components.The expense of the machine can be less.|
||Portable|+3|-| 
|4|Automatic|D|-|
||Ease of use|D|-|
||speed|D|-|
||Cost|D|-|
||Portable|D|-|

# **Selection of design**
## **According to the PUGH chart,design 1 scores the highest and is the best among the 4 designs.so, design 1 is selected.**
![](https://user-images.githubusercontent.com/46922909/52652782-be4bc980-2f14-11e9-8244-52e17a82d7d2.jpeg)
Fig.1

# **FUNCTION TREE:**

![](https://user-images.githubusercontent.com/46915021/52862050-37882e00-315a-11e9-9887-d365e8d79cd8.png)

## **FUNCTION AND SUBFUNCTION**

|sr.no|Function|Subfunction|
|-----|--------|-----------|
|1|User action|1.switch for on and off|
| |           |2.supply of AC voltage to the system|
|2|Sorting|1.sensing the gems colour|
| |       |2.Dispensing gems to the respective container|
| |       |3.Storing the sorted gems|
|3|counting|1.record the number of gems sorted|
|4|Displaying|1.Display the number of gems sorted|
| |          |2.Display the colour of gems sorted|
| |          |3.Display the process completion|  

# **Clustering of systems**

## **DESIGN-BOT**

![](https://user-images.githubusercontent.com/46915021/52900460-ee001780-321b-11e9-84b8-c1a1d2e381f3.png)
Fig.2

### Subsystems Identified

1.Sorting unit 
2.Counting unit 
3.Storage unit

## Interactions between SUbsystems

### 1.Sorting unit
||counting unit|storage unit|
|-|-|-|
|Material|||
|Data|||
|Energy|||
|Spatial arrangements|||

Justifications:


### 2.Counting unit
||Sorting unit|Storage unit|
|-|-|-|
|Material|||
|Data|||
|Energy|||
|Spatial arrangements|||

Justifications:

### 3.Storage unit
||Sorting unit|Counting unit|
|-|-|-|
|Material|||
|Data|||
|Energy|||
|Spatial arrangements|||

Justifications:
Storage unit-->