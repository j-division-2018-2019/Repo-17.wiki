# SPRINTS PHASE
## SUB SYSTEM 1
## STORING
### FABRICATION PLAN
 |Part|Custom made or hand Crafted part|Type of material|Fabrication Process needed|Approx. time|
|-|-|-|-|-|


### Interaction Chart
## Sub System 1
| | Sub System 2|Sub System 3|
|-|-|-|
|Energy interaction|1|1|
|Data interaction|1|1|
|Material Interaction|1|0|
|Spatial interaction|1|0|

Explanation: The current is passed from Sub System 1 to 2 and 3 both for moving the conveyer belt and servo-motor. The data will be fed to the sensor by arduino of sensing the colour and movement of servo motor. The object to be sorted will be passed from Sub System 1 to 2. The objects move from Sub system 1 to 3 which are spatially connected via 2. 

## SUB SYSTEM 2
### FABRICATION PLAN 
|Part|Custom made or hand Crafted part|Type of material|Fabrication Process needed|Approx. time|
|-|-|-|-|-|

## INTERACTION DETAILS
## Sub System 2
| | Sub System 1|Sub System 3|
|-|-|-|
|Energy interaction|1|0|
|Data interaction|1|0|
|Material Interaction|0|1|
|Spatial interaction|1|1|
Explanation: The energy is consumed in moving the conveyer belt which came from Sub System 1. The sensed colour is passed from Sub System 2 to 1. The product is passed from Sub System 2 to 3.


## program

#include <Servo.h>
#define S0 8
#define S1 9
#define S2 10
#define S3 11
#define sensorOut 12
Servo topServo;

const int in_1=4;
const int in_2=5;
int frequency = 0;
int color=0;
void setup() {
  pinMode(S0, OUTPUT);
  pinMode(S1, OUTPUT);
  pinMode(S2, OUTPUT);
  pinMode(S3, OUTPUT);
  pinMode(sensorOut, INPUT);
  // Setting frequency-scaling to 20%
  digitalWrite(S0, HIGH);
  digitalWrite(S1, LOW);
  topServo.attach(7);
  pinMode(6,INPUT);
  pinMode(in_1,OUTPUT);
  pinMode(in_2,OUTPUT);
  Serial.begin(9600);
}
void loop() {
  int IR;
  IR=SENSE();
  if(IR==0)
   {
          digitalWrite(in_1,LOW);
          digitalWrite(in_2,HIGH);
          delay(8000);
       color = readColor();
       delay(10);  
       switch (color) {
         case 3:
          delay1();
          break;
         case 6:
          delay1();
          break;
         case 0:
          break;
     }
      color=0;   
      
   }
  else
   {
       digitalWrite(in_1,HIGH);
       digitalWrite(in_2,HIGH);
   }
}

##SUB SYSTEM 3

### SORTING
 ### FABRICATION PLAN 
|Part|Custom made or hand Crafted part|Type of material|Fabrication Process needed|Approx. time|
|-|-|-|-|-|

## INTERACTION DETAILS


