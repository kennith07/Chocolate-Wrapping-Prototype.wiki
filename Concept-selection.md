# Concept selection
## Prioritised objective list

|SI.NO.|Objectives|
|------|----------|
|01.|Semi-Automatic|
|02.|Bar Wrapping|
|03.|Portable|
|04.|With sensors|
|05.|Switch as main machine operators|

## Assigning Weight to the objectives

|SI.NO.|Objectives|weights|
|------|----------|-------|
|01.|Semi-Automatic|09|
|02.|Bar wrapping|07|
|03.|Portable|06|
|04.|with sensors|05|
|05.|Switch as main machine operators|02|

## PUGH chart

|Objectives|Design-1|Design-2|Design-3|Design-4|Design-5|
|---------|---------|--------|---------|-------|--------|
|**Semi-Automatic**|+|+|Datum|+|+|
|**Bar wrapping**|++|+|Datum|+|--|
|**Portable**|-|-|Datum|--|+|
|**With sensors**|+|+|Datum|--|-|
|**Switch as main operators**|0|0|Datum|-|0|
|+ Score|28|21|0|16|17|
|- Score|-6|-6|0|-19|-17|
|Total(+ Score + (-Score))|22|15|0|-3|00|

## The best concept design selected for our need statement is _Design-1_
![](https://github.com/kennith07/chocolate-making-machine/blob/master/Kennith_2.jpg)
## Justifications

|Design idea no.-1|Objective|Score given|Justifications|
|-----------------|---------|-----------|--------------|
||**Semi-Automatic**|09|The chocolate is fed manually into the machine and also in initial step the wrapper is set manually into the heat sealers with chocolates properly aligned|
||**Bar Wrapping**|14|It specifically made to wrap bar chocolates|
|**01.**|**Portable**|-6|Since it contains heat sealers etc. the machine becomes bit heavy to be portable|
||**With sensors**|05|This design has good enough space to fit in sensors and its circuits|
||**Switch as main Operators**|00|It is normal When compared to the datum as it also contains switches|

|Design idea no.-2|Objective|Score given|Justifications|
|-----------------|---------|-----------|--------------|
||**Semi-Automatic**|09|The chocolate is fed manually on the conveyor belt with chocolates properly aligned|
||**Bar wrapping**|07|It is not specifically bar wrapping, it can also wrap oval shaped etc.|
|**02.**|**Portable**|-6|As the machine is made of stainless steel etc. it becomes heavy and difficult to move|
||**With sensors**|05|Sufficient space to place sensors and can hold more number of sensors|
||**Switch as main operators**|00|No difference in switch system when compared to datum|

|Design idea no.-3|Objective|Score given|Justification|
|-----------------|---------|-----------|-------------|
||**Semi-Automatic**|-|-|
||**Bar wrapping**|-|-|
|**03.**|**Portable**|-|-|
||**With sensors**|-|-|
||**Switch as main operators**|-|-|

|Design idea no.-4|objective|Score given|Justification|
|-----------------|---------|-----------|--------------|
||**Semi-Automatic**|09|The chocolate and wrapping material should be fed manually with chocolates properly aligned|
||**Bar wrapping**|07|It is not specific for bar wrapping of chocolate|
|04.|**Portable**|-12|As the machine is little long so there are more chances of breaking while lifting|
||**With sensors**|-05|There is no correct place to install sensor|
||**Switch as main operators**|-02|Compared to datum no correct explanation of switches used|

|Design idea no.-5|Objective|Score given|Justification|
|-----------------|---------|-----------|-------------|
||**Semi-Automatic**|09|Chocolate and wrapper are fed manually with chocolates properly aligned|
||**Bar wrapping**|-14|There 90% probability that the chocolate will melt|
|**05.**|**Portable**|06|As the machine is not that long but little heavy and can be portable easily|
||**With sensors**|-05|If the hot air leaks out there are good chances that the sensors might get affected|
||**Switch as main operators**|00|The switch system is same as datum|

# Clustering of Sub-Functions and Functions into sub-systems in Functional Tree
![](https://github.com/kennith07/chocolate-making-machine/blob/master/Subsystems.png)

# Identified List of Sub-systems

|SI.no.|Sub-systems|
|------|-----------|
|01.|Indication Sub-System|
|02.|Conveyor Sub-System|
|03.|Sensing Sub-System|
|04.|Sealing Sub-System|
|05.|Display Sub-System|
|06.|Emergency Sub-System|

## Sub-system hierarchy 
![](https://github.com/kennith07/chocolate-making-machine/blob/master/Subsystems%20hierarchy%20ppt.png)
![](https://github.com/kennith07/chocolate-making-machine/blob/master/Subsystems%20hierarchy.png)

# Functional Tree vs Component hierarchy

![](https://github.com/kennith07/chocolate-making-machine/blob/master/Component%20hierarchy.png)

# System interaction details Table 
||Indication||
|-|----------|-|
|**Steps**|**User Action**|**System Behaviour**|
|01.|Connect the plug of the machine to energy source||
|02.|Switch ON the machine|The green coloured LED Starts Glowing|
|03.||The conveyor belt starts moving|
|04.||Heat sealers starts heating|
|05.||Sound indication by the machine that there is no wrapping material|
|06.|Inserts Wrapping role and adjusts it|Sound indication by the machine stops|

||Input of Chocolate||
|-|-----------------|-|
|**Steps**|**User Action**|**System Behaviour**|
|01.|Place the chocolate on the conveyor belt|The conveyor belt takes the chocolate along with it towards heat sealers|

||Sensing||
|-|-----|-|
|**Steps**|**User Action**|**System Behaviour**|
|01.||Detects the presence of chocolate|
|02.||Counts the number of chocolate|

||Sealing||
|-|-----|-|
|**Steps**|**User Action**|**System Behaviour**|
|01.||The heat sealers seal the lower part of chocolate along with moving conveyor|
|02.||The heat sealers cum cutters seals the edges of chocolate wrapper and separates two chocolates|
|03.|Collects chocolate||

||Display||
|-|-----|-|
|**Steps**|**User Action**|**System Behaviour**|
|01.||Displays number of chocolates wrapped|
|02.|Enters date and time in initial stages|Displays date and time|
|03.|Sees date, time and number of chocolates wrapped||

||Emergency alert||
|-|----|-|
|**Steps**|**User Action**|**System Behaviour**|
|01.||Emergency beep alert is sounded if temperature exceeds certain safety temperature|
|02.|The user switches off the machine||









