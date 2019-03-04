###  Below are the identified and prioritised objectives
1. Easy to use
2. Entertainment
3. shift the tune swiftly
4. Detachable 

### Assign Weightage for stated Objectives:
|Objectives|Weightage|
|----------|---------|
|Easy to use|10|
|Entertainment|9|
|Shift the tune swiftly|8|
|Detachable|7|

### PUGH Chart
|Objectives|Weightage|Design idea 1|Design idea 2|Design idea 3|Design idea 4|
|----------|---------|-------------|-------------|-------------|-------------|
|Easy to use|10|0|Datum|0|+|
|Entertainment|9|++|Datum|+|++|
|Shift the tube swiftly|8|+|Datum|-|0|
|Detachable|7|0|Datum|+|-|
|+ score||26|0|16|28|
|- score||0|0|-1|-1|
|Total score||26|0|15|27|

### The best concept selected is design idea 4
# Justification:
|Design idea no.|Objective|score given|Justification|
|---|---|----|---|
|1.  |Easy to use|0|The machine might be complicated to use for younger and older age groups|
| |Entertainment|++|The machine produces melodious tunes and could satisfy the purpose|
| |Shift the tune swiftly|+|The beats are changed without any time gap|
| |Detachable|0|The components are non detachable|
|2. |Easy to use|Datum|-|
| |Entertainmet|Datum|-|
| |Shift the tune swiftly|Datum|-|
| |Detachable|Datum|-|
|3.|Easy to use|0|The mechanism of the machine is slightly complicated which would be difficult to operate|
| |Entertainment|+|Provides the melodious music required by the user|
| |Swift the tune swiftly|-|There could be gaps while switchiing from one beat to another|
| |Detachable|+|The system components could be easily detached and attached as well|
|4. |Easy to use|+|The machine is designed such that it could easily operated by all age groups because of its simple design and mechanism|
| |Entertainment|++|The machine provides melodious tunes by hitting the drum and cymbal|
| |Shift the tunes swiftly|0|The switching of the beats have a time gap|
| |Detachable|-|The components are screw fitted and are non detachable|

### Clustering of subsystems:

![](![](https://user-images.githubusercontent.com/47130813/53741550-aedcf200-3ebc-11e9-9021-e097bc91d2ee.png))


## Identified sub system list:
|Sl.no.|Sub system name|
|---|---|
|1. |Activating unit|
|2.|Operating unit|
|3.|Validating unit|
|4.|Executing unit|  

## Interaction details between sub-systems :
|Activating Unit| |Operating Unit|Validating Unit|Executing Unit|
|---------------|-|--------------|---------------|--------------|
| |Material|NO|NO|NO|
| |Energy|YES|YES|YES|
| |Data|NO|NO|YES|
| |Spatial|NO|NO|NO|

###  Explanation :
1. There is no transfer of a material through all the sub systems.
1. There is transfer of electrical energy through all to sub system perform all the operations.
1. There is no connection between activation unit to the other to units.

|Operating Unit| |Activating unit|Validating Unit|Executing Unit|
|--------------|-|---------------|---------------|--------------|
| |Material|NO|NO|NO|
| |Energy|YES|YES|YES|
| |Data|NO|YES|YES|
| |Spatial|NO|YES|NO|

### Explanation :
1. There is no transfer of materials from all the units.
1. Electrical energy is transferred through all the sub-units.
1. There is transfer of a data (user input) to the operating and validating unit.
1. The operating and validating units are in the same system.

|Validating Unit| |Activating Unit|Operating Unit|Executing Unit|
|---------------|-|---------------|--------------|--------------|
| |Material|NO|NO|NO|
| |Energy|YES|YES|YES|
| |Data|NO|NO|YES|
| |Spatial|NO|YES|NO| 

### Explanation :
1. There is no transfer of materials from all the units.
1. Electrical energy transferred through all the sub-systems.
1. There is transfer of data from the validating to the executing unit to perform the user inputs.
1. The validating unit and operating unit are in the same system.

|Executing Unit| |Activating Unit|Operating unit|Validating unit|
|--------------|-|---------------|--------------|---------------|
| |Material|NO|NO|NO|
| |Energy|YES|YES|YES|
| |Data|NO|NO|NO|
| |Spatial|NO|NO|NO|

### Explanation :
1. There is no material transfer between the units and electrical energy flows throughout the system.
1. There is no data transfer between the sub-systems.
1. There is no spatial interaction between the executing unit and the other three units.


  