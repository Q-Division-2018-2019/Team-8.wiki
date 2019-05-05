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
|Automatic|9|+|++|--|DATUM|
|Ease of use|7|-|+|+|DATUM|
|Speed|6|+|-|-|DATUM|
|Cost|5|++|+|-|DATUM|
|Portable|3|+|++|+|DATUM|
|+Score|-|28|36|15|-|
|-Score|-|7|6|24|-|
|Total|-|21|30|-9|-|

The Best concept selected is : Design 2

## Justification : 

|Design No.|Objective|Score given|Justification|
|-|-|-|-|
|1|Automatic|+9|The model includes power of/on button,the functions are automatically performed by the setup|   
||Ease of use|+7|This design include complicated user actions|
||speed|+6|Its speed is not normal enough to sort the gems|| 
||cost|+10|As seen in the design,more number of components are used which are expensive.|
||portable|+3|since the model seems very compact.The machine can be portable|
|2|Automatic|+18|this design works more automatically |
||Ease of use|+7|Its usage is much easy because no complicated operation|
||speed|-6|Use of high standard motors to increase the speed is not seen|
||cost|+5|This design includes very less components,hence its not much expensive.|| 
||portable|+6|Though the machine is shown compact.It is  much comfortable to carry.|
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

### according to the PUGH chart , design 2 scores the highest and is best among the 4 designs.so,design 2 is selected.

![Screenshot (38)](https://user-images.githubusercontent.com/46922909/57197968-f6e6c680-6f8a-11e9-83b6-874cff874f44.png)

## Functional tree:

![](https://user-images.githubusercontent.com/46915021/52862050-37882e00-315a-11e9-9887-d365e8d79cd8.png)

|sr.no|Function|Subfunction|
|-----|--------|-----------|
|1|User action|1.switch for on and off|
| |           |2.supply of AC voltage to the system|
|2|Loading unit|1.Loading the gems to the sorting area|
|3|Sorting|1.sensing the gems colour|
|4|dispensing|1.dispensing particular gem in specific container|
|5|storage|1.storing the sorted gem in container|

### Clustering of the systems:

![](https://user-images.githubusercontent.com/46915021/52900460-ee001780-321b-11e9-84b8-c1a1d2e381f3.png)
Fig.2

## **Component hierarchy**

![](https://user-images.githubusercontent.com/46915021/52925063-70402700-3355-11e9-948f-0ee771f54734.png)

### Subsystems Identified

1.loading unit 

2.sorting unit
 
3.dispensing unit

## Interactions between SUbsystems

### 1.loading unit
||sorting  unit|dispensing unit|
|-|-|-|
|Material|1|0|
|Data|0|0|
|Energy|0|0|
|Spatial arrangements|1|0|

Justifications:

loading unit-->sorting unit(material):The materials are traveled from loading part to sorting area.

loading unit-->sorting unit(spatial arrangement): loading and sorting units are spacially arranged so that the gems are loaded into sorting part.

### 2.sorting unit
||loading unit|dispensing unit|
|-|-|-|
|Material|0|1|
|Data|0|1|
|Energy|0|1|
|Spatial arrangements|0|1|

Justifications:

sorting unit-->dispensing unit(materials): after the sorting of gems they are dispensed by the tube into particular container.

sorting unit-->dispensing unit(data):sorting of gems sends the data to dispensing area to store the gems in specific container.

sorting unit-->dispensing unit(energy):energy flows from sorting unit to dispensing unit in dispensing the gems.

sorting unit-->dispensing unit(spatial arrangement):there is special arrangement between sorting and dispensing unit in order to dispense the gems in specified container.

### 3.Dispensing unit
||loading unit|sorting unit|
|-|-|-|
|Material|0|0|
|Data|0|0|
|Energy|0|0|
|Spatial arrangements|0|1|

Justifications:
dispensing unit-->sorting unit(spacial arrangement):there exist a spacial arrangement between dispensing and sorting unit  for dispensing of coloured gems into particular container.