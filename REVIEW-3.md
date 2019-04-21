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
|1|Automatic|+18|The model includes power of/on button,the functions are automatically performed by the setup|   
||Ease of use|+7|This design doesn't include complicated user actions|
||speed|+6|Its speed is normal enough to sort the gems|| 
||cost|-5|As seen in the design,more number of components are used which are expensive.|
||portable|+3|since the model seems very compact.The machine can be portable|
|2|Automatic|+9|It is automatic but working of system is slow|
||Ease of use|+7|It is not much easy because storage unit is too small|
||speed|-6|Use of high standard motors to increase the speed is not seen|
||cost|+10|This design includes very less components,hence its not much expensive.|| 
||portable|+3|Though the machine is shown compact.It is not much comfortable to carry.|
||
|3|Automatic|-18|This machine working inlcudes manual work.Hence,the machine may not be as automatic as compared to other machines|
||Ease of use|+7|There is less usage of mechanical parts seen.so the working of system is not easy without the mechanical parts.|
||speed|-6|This machine is manually operated,soo the speed is very slow|
||Cost|+5|The machine does not include much of electronic components.The expense of the machine can be less.|
||Portable|+3|The parts of the bot are not arranged in a proper way,which is not easy to carry | 
|4|Automatic|D|-|
||Ease of use|D|-|
||speed|D|-|
||Cost|D|-|
||Portable|D|-|

## Selection of design

### according to the PUGH chart , design 1 scores the highest and is best among the 4 designs.so,design 1 is selected.

![](https://user-images.githubusercontent.com/46922909/52652782-be4bc980-2f14-11e9-8244-52e17a82d7d2.jpeg)
Fig.1

## Functional tree:

![](https://user-images.githubusercontent.com/46915021/52862050-37882e00-315a-11e9-9887-d365e8d79cd8.png)

|sr.no|Function|Subfunction|
|-----|--------|-----------|
|1|User action|1.switch for on and off|
| |           |2.supply of AC voltage to the system|
|2|Loading unit|1.Loading the gems to the sorting area|
|3|Sorting|1.sensing the gems colour|
| |       |2.Dispensing gems to the respective container|
| |       |3.Storing the sorted gems|
|4|counting|1.record the number of gems sorted|
|5|Displaying|1.Display the number of gems sorted|
| |          |2.Display the colour of gems sorted|
| |          |3.Display the process completion|


### Clustering of the systems:

![](https://user-images.githubusercontent.com/46915021/52900460-ee001780-321b-11e9-84b8-c1a1d2e381f3.png)
Fig.2

## **Component hierarchy**

![](https://user-images.githubusercontent.com/46915021/52925063-70402700-3355-11e9-948f-0ee771f54734.png)

### Subsystems Identified

1.Sorting unit 

2.Counting unit
 
3.Storage unit

## Interactions between SUbsystems

### 1.Sorting unit
||counting unit|storage unit|
|-|-|-|
|Material|0|1|
|Data|0|1|
|Energy|0|1|
|Spatial arrangements|0|1|

Justifications:

Sorting unit-->storage unit(material):after sorting  material(gems) are transferred to the storage unit and gems are collected in specific container.

Sorting-->storage unit(Data):after sorting of gems the data is sent to the storage unit to store the specific coloured gems in specified container.

Sorting-->storage unit(energy):from sorting unit there is transfer of energy to storage unit in order to rotate the feeding tube to dispense the gems in container.

Sorting-->storage unit(spatial arrangement):sorting and storage unit they are connected to each other so that after sorting of gems they are stored in container. 


### 2.Counting unit
||Sorting unit|Storage unit|
|-|-|-|
|Material|0|0|
|Data|0|0|
|Energy|0|0|
|Spatial arrangements|0|1|

Justifications-->Storage unit(spatial arrangement):As after the counting of the gems sorted , the gems gets transfered to storage unit there is a link between them.counting unit and storage unit take place simultaneously the are linked.

### 3.Storage unit
||Sorting unit|Counting unit|
|-|-|-|
|Material|0|0|
|Data|0|1|
|Energy|0|0|
|Spatial arrangements|0|0|

Justifications:
Storage unit-->counting unit(data):after the counting of the individual gems sorted the get transfered to the storage unit.the data is shared between the subsystems.both of the functions take place simultaneously the are linked.

# **Selection of design**
## **According to the PUGH chart,design 1 scores the highest and is the best among the 4 designs.so, design 1 is selected.**
![](https://user-images.githubusercontent.com/46922909/52652782-be4bc980-2f14-11e9-8244-52e17a82d7d2.jpeg)
Fig.1

# **FUNCTION TREE:**

![](https://user-images.githubusercontent.com/46915021/52899381-64e2e380-320f-11e9-9362-264cef79fb59.png)
## **FUNCTION AND SUBFUNCTION**

|sr.no|Function|Subfunction|
|-----|--------|-----------|
|1|User action|1.switch for on and off|
| |           |2.supply of AC voltage to the system|
|2|Loading unit|1.Loading the gems to the sorting area|
|3|Sorting|1.sensing the gems colour|
| |       |2.Dispensing gems to the respective container|
| |       |3.Storing the sorted gems|
|4|counting|1.record the number of gems sorted|
|5|Displaying|1.Display the number of gems sorted|
| |          |2.Display the colour of gems sorted|
| |          |3.Display the process completion|

# **Clustering of systems**

## **DESIGN-BOT**

![](https://user-images.githubusercontent.com/46915021/52900460-ee001780-321b-11e9-84b8-c1a1d2e381f3.png)
Fig.2

## **Component hierarchy**


![](https://user-images.githubusercontent.com/46915021/52925063-70402700-3355-
11e9-948f-0ee771f54734.png)



Sorting unit-->storage unit(material):after sorting  material(gems) are transferred to the storage unit and gems are collected in specific container.

Sorting-->storage unit(Data):after sorting of gems the data is sent to the storage unit to store the specific coloured gems in specified container.

Sorting-->storage unit(energy):from sorting unit there is transfer of energy to storage unit in order to rotate the feeding tube to dispense the gems in container.

Sorting-->storage unit(spatial arrangement):sorting and storage unit they are connected to each other so that after sorting of gems they are stored in container. 
