###  Below are the identified and prioritised objectives
1. Easy to use
2. Entertainment
3. efficiency
4. Detachable 

### Assign Weightage for stated Objectives:
|Objectives|Weightage|
|----------|---------|
|Easy to use|10|
|Entertainment|9|
|efficiency|8|
|Detachable|7|

### PUGH Chart
|Objectives|Weightage|Design idea 1|Design idea 2|Design idea 3|Design idea 4|
|----------|---------|-------------|-------------|-------------|-------------|
|Easy to use|10|0|Datum|0|+|
|Entertainment|9|++|Datum|+|++|
|efficiency|8|+|Datum|-|++|
|Detachable|7|0|Datum|+|+|
|+ score||26|0|16|51|
|- score||0|0|-1|0|
|Total score||26|0|15|51|

### The best concept selected is design idea 4
# Justification:
|Design idea no.|Objective|score given|Justification|
|---|---|----|---|
|1.  |Easy to use|0|The machine might be complicated to use for younger and older age groups|
| |Entertainment|++|The machine produces beats and could satisfy the purpose|
| |efficiency|+|The beats are played clearly |
| |Detachable|0|The components are not detachable|
|2. |Easy to use|Datum|-|
| |Entertainmet|Datum|-|
| |efficiency|Datum|-|
| |Detachable|Datum|-|
|3.|Easy to use|0|The mechanism of the machine is slightly complicated which would be difficult to operate|
| |Entertainment|+|Produces beats as coded|
| |efficiency|-|there could be no clearity in the beats|
| |Detachable|+|The system components could be easily detached and attached as well|
|4. |Easy to use|+|The machine is designed such that it could easily operated by all age groups because of its simple design and mechanism|
| |Entertainment|++|The machine produces beats by hitting the drum and cymbal|
| |efficiency|++|The beats produced are clear and produces complete iterations entered|
| |Detachable|+|The components are screw fitted but are detachable and attachable|

### Clustering of subsystems:

![](https://user-images.githubusercontent.com/47130813/53741550-aedcf200-3ebc-11e9-9021-e097bc91d2ee.png)


## Identified sub system list:
|Sl.no.|Sub system name|
|---|---|
|1. |Activating unit|
|2.|Operating unit|
|3.|Executing unit|  

## Interaction details between sub-systems :
|Activating Unit| |Operating Unit|Executing Unit|
|---------------|-|--------------|--------------|
| |Material|NO|NO|NO|
| |Energy|YES|YES|YES|
| |Data|NO|NO|YES|
| |Spatial|NO|NO|NO|

###  Explanation :
1. There is no transfer of a material through all the sub systems.
1. There is transfer of electrical energy through all to sub system perform all the operations.
1. There is no connection between activation unit to the other to units.

|Operating Unit|Activating unit|Validating Unit|Executing Unit|
|--------------|---------------|---------------|--------------|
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


  