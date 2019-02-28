# Prioritized and Identified objectives
1. Ease of use
2. Portability
3. use of standard parts
4. Attractive
5. cost
## Weightage for stated objectives
|Objectives|Weightage|
|-|-|
|1. Ease of use|6|
|2. Portability|4|
|3. use of standard parts|7|
|4. Attractive|4|
|5. cost|2|
## PUGH Chart
|Objectives|Weightage|Des 1|Des 2|Des 3|Des 4|
|-|-|-|-|-|-|
| Ease of use|6|+|-|Datum|-|
| Portability|4|-|+|Datum|+|
| use of standard parts|7|++|+|Datum|+|
| Attractive|4|0|+|Datum|+|
| cost|2|-|+|Datum|--|
|+score||20|17|0|15|
|-score||6|6|0|10|
|total||14|11|0|5|

### The best design selected is Design 1
![new doc 2019-02-19 08 05 20_4](https://user-images.githubusercontent.com/47129348/52986944-5a973400-341f-11e9-90b3-45d61b985d78.jpg)
#
|Design|Objective|Score|Justification|
|-|-|-|-|
|1| Ease of use|6|As it is fully automatic the user doesnot need to worry about the handling of the machine|
|| Portability|-4|The design is not portable due to it stiffness|
|| use of standard parts|14|the parts used in this design are much available in market easily|
|| Attractive|0|both are equally good looking|
|| cost|-2|the cost is little high compared to Datum|
#
|Design|Objective|Score|Justification|
|-|-|-|-|
|2| Ease of use|-6|the processing of this design is little complicated consumes lot of time|
|| Portability|4|The design is compact so we can move it easily|
|| use of standard parts|7|the parts used are also available in market|
|| Attractive|4|design is Attractive compared to datum|
|| cost|2|The cost of the product is less compared to datum|
#
|Design|Objective|Score|Justification|
|-|-|-|-|
|3| Ease of use|0|Datum|
|| Portability|0|Datum|
|| use of standard parts|0|Datum|
|| Attractive|0|Datum|
|| cost|0|Datum|
#
|Design|Objective|Score|Justification|
|-|-|-|-|
|4| Ease of use|-6|the design of the machine is not at all easy to use as it requires proper maintainance|
|| Portability|4|the Arm is portable compared to Datum|
|| use of standard parts|7|the parts used in this design are available in market easily|
|| Attractive|4|Design is attractive as it has a robotic arm|
|| cost|-4|the cost is much high compared to Datum|

## Identified Subsystems
|Sl.No|Sub systems|
|-|-|
|1|Storage Unit|
|2|Conveying Unit|
|3|Sorting Unit|

### Interaction details:

**Material interaction**: Solids,liquids, and gases that flow from one subsystem to the next.

**Energy interaction**: Energies that must be transmitted or shielded between sub systems.

**Data interaction**: Signals(tactile, acoustic, electrical, visual, etc.) that must be processed from one subsystem to the next.

**Spatial interaction**: Geometrical dimensions, degrees of freedom, tolerances and constraints that must be maintained between the subsystems
### Interaction Chart
## Sub System 1
| | Sub System 2|Sub System 3|
|-|-|-|
|Energy interaction|1|1|
|Data interaction|1|1|
|Material Interaction|1|0|
|Spatial interaction|0|1|
Explanation: The current is passed from Sub System 1 to 2 and 3 both for moving the conveyer belt and servo-motor. The data will be fed to the sensor by arduino of sensing the colour and movement of servo motor. The object to be sorted will be passed from Sub System 1 to 2. The objects move from Sub system 1 to 3 which are spatially connected via 2. 
## Sub System 2
| | Sub System 1|Sub System 3|
|-|-|-|
|Energy interaction|1|0|
|Data interaction|1|0|
|Material Interaction|0|1|
|Spatial interaction|0|0|
Explanation: The energy is consumed in moving the conveyer belt which came from Sub System 1. The sensed colour is passed from Sub System 2 to 1. The product is passed from Sub System 2 to 3.
## Sub System 3
| | Sub System 1|Sub System 2|
|-|-|-|
|Energy interaction|1|0|
|Data interaction|1|0|
|Material Interaction|0|1|
|Spatial interaction|1|0|
Explanation: There is an interaction of energy between Sub System 1 and 3 which is used to move Servo-motor. The movement of Servo-motor at particular angle is decided by Sub System 1 so there is an interaction of data between these sub systems. The product is tranferred from sub system 2 to 3 so there is an interaction of material between these sub systems. The object move from sub system 1 to 3 which are spatially connected via 2.
## Clustering of subsystem
![clustering sub systems](https://user-images.githubusercontent.com/47129348/53550636-304f2000-3b5d-11e9-9921-aababa54688d.png)


## Functinal tree vs component heirarchy
![fuctinal tree vs component heirarchy](https://user-images.githubusercontent.com/47129348/53550531-e5cda380-3b5c-11e9-96b0-963ecd2063a0.png)
