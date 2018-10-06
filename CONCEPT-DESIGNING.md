# Identified and Prioritized Objectives 
1.Safety

2.Easy to use

3.Use of standard parts

4.Cost

5.Portable

# Weightage Table

|SI.No|Objectives|Weightage|
|-----|----------|---------|
|1.|Safety|8|
|2.|Easy to use|6|
|3.|Use of standard parts|7|
|4.|Portable|4 |
|5.|Cost|5|

## PUGH Chart:
|Objectives|Design 1|Design 2|Design 3|Design 4|
|----------|--------|--------|--------|--------|
|Safety| -       |-- |Datum |0 |
|Easy to use|0 |+  |Datum |++ |
|Use of standard parts|-- |0 |Datum|+|
|portable|--|0|Datum|-|
|Cost|-- |+|Datum|+|
|**+ Score**|6|11|0|26|
|**- Score**|26|14|0|4|
|**Total**|-20|-3|0|22|

# The best concept selected is:

|Design idea No.|Objective|Score Given|Justification|
|---------------|---------|-----------|-------------|
|1|Safety|-|The pen arm can break and hurt the user|
||Easy to use|0|ease of use is similar for both models.|
||Use of standard parts|--|The are not standard and are not difficult to find.|
||Cost|--|Since the parts are not standard it has a high cost|
||Portability|--|The machine is heavy so it makes it diffcult to move |
|2|Safety|--|The work piece may fall.|
||Easy to use|+|Bluetooth is convenient to use |
||Use of standard parts|0|Both the model contain the standard parts|
||Cost|0|As both the model contain standard parts their cost are approximate the same|
||Portability|+|It is easy to move|
|3|Safety|0|Datum|
||Easy to use|0|Datum|
||Use of standard parts|0|Datum|
||Cost|0|Datum|
||Portability|0|Datum|
|4|Safety|0|Both the bodies are safe|
||Easy to use|++|It is easy to fit the work piece in this model|
||Use of standard parts|+|The parts are standard compared to the Datum model|
||Cost|-|LCD screen is quiet costly|
||Portability|+|Since it is lighter it is easy to move|
## Clustering
![](https://user-images.githubusercontent.com/42598655/45582204-6eb39400-b8c9-11e8-826f-199e4ce9b1a3.png)
## List of sub systems 
* User Interaction unit
* Object loading unit
* Drawing unit 
## Component Hierarchy
![](https://user-images.githubusercontent.com/42598655/45582484-7de91080-b8ce-11e8-846a-9d9ba39603bf.png)
### 
## Interactions between the subsystems:
1.**USER INTERACTION UNIT**

|User interaction unit|              |Object loading unit|Drawing unit|
|---------------------|--------------|-------------------|------------|
|           |MATERIAL|1|0|
|        |DATA|0|1|
|         |ENERGY|0|1|
| |SPATIAL ARRANGEMENT|0|0|


**Justification**
User interaction unit to object loading unit(MATERIAL):user loads the object to object loading unit;
User interaction unit to drawing unit(ENERGY):User provide power supply to the drawing unit.
User interaction unit to drawing unit(DATA):User commands drawing unit to draw.


2.**OBJECT LOADING UNIT**

|Object loading unit|   |User interaction unit|Drawing unit|
|-------------------|---|---------------------|------------|
|                     |MATERIAL|0|0| 
|           |DATA|0|0|
|           |ENERGY|1|0|
|           |SPATIAL ARRANGEMENT|0|0|

**Justification**
* Object loading unit receives energy from power supply unit.

3.**DRAWING UNIT**

|Drawing unit|   |power supply unit|object loading unit|Pen loading unit|
|------------|---|-----------------|-------------------|----------------|
|            |MATERIAL|0|0|0|
|            |DATA|0|0|1|
|            |ENERGY|0|0|1|
|            |SPATIAL ARRANGEMENT|0|0|0|

**Justification**
* Drawing unit to pen loading unit(DATA):Information sent from micro-controller to drawing unit.
* Drawing unit to pen loading unit(ENERGY):Energy is transferred from drawing unit through motors to the pen loading unit.
 
 






