# SPRINTS PHASE
## SUB SYSTEM 1
## STORING
### FABRICATION PLAN
 |Part|Custom made or hand Crafted part|Type of material|Fabrication Process needed|Approx. time|
|-|-|-|-|-|
|Storing Unit|Hand crafted|foam Sheet|cutting and drilling|1 day|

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
|Conveyor|custom made|Acrylic sheet|laser cutting|1/2 day|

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

void setup() 
{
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
|sorter|hand crafted|acrylic sheet|moulding and cutting|1 day|

## INTERACTION DETAILS
## Sub System 3
| | Sub System 1|Sub System 2|
|-|-|-|
|Energy interaction|1|0|
|Data interaction|1|0|
|Material Interaction|0|1|
|Spatial interaction|0|1|

Explanation: There is an interaction of energy between Sub System 1 and 3 which is used to move Servo-motor. The movement of Servo-motor at particular angle is decided by Sub System 1 so there is an interaction of data between these sub systems. The product is tranferred from sub system 2 to 3 so there is an interaction of material between these sub systems. The object move from sub system 1 to 3 which are spatially connected via 2.

## PROGRAM
int readColor() {
  // Setting red filtered photodiodes to be read

  digitalWrite(S2, LOW);

  digitalWrite(S3, LOW);
  // Reading the output frequency

  frequency = pulseIn(sensorOut, LOW);

  int R = frequency;
  // Printing the value on the serial monitor

  Serial.print("R= ");//printing name

  Serial.print(frequency);//printing RED color frequency

  Serial.print("  ");

  delay(50);
  // Setting Green filtered photodiodes to be read

  digitalWrite(S2, HIGH);

  digitalWrite(S3, HIGH);
  // Reading the output frequency

  frequency = pulseIn(sensorOut, LOW);

  int G = frequency;
  // Printing the value on the serial monitor

  Serial.print("G= ");//printing name

  Serial.print(frequency);//printing RED color frequency

  Serial.print("  ");

  delay(50);
  // Setting Blue filtered photodiodes to be read

  digitalWrite(S2, LOW);

  digitalWrite(S3, HIGH);
  // Reading the output frequency

  frequency = pulseIn(sensorOut, LOW);

  int B = frequency;
  // Printing the value on the serial monitor

  Serial.print("B= ");//printing name

  Serial.print(frequency);//printing RED color frequency

  Serial.println("  ");

  delay(50);
  
  if(G<=300){

    color = 3; // Green
  }
  
  
  if ( B<=200){

    color = 6; // Blue
  }
 
 return color;  
}
int SENSE()
{
     int IR_state=digitalRead(6);

     return IR_state;
}

  # 3D MODEL OF COMBINED SYSTEMS



## FUNCTIONALITY TESTING PLAN
### SPRINT 1
|Functions|Planned inputs for the function|Test procedure for checking function|Expected output|Actual output|Pass/Fail|
|-|-|-|-|-|-|
|Conveyor belt movement|Sensing of soap|DC motor will control the conveyor and soap will moved further|soap should reach below color sensor and from there to sorter|soap passing through color sensor and reaching sorter|PASS|


### SPRINT 2
|Functions|Planned inputs for the function|Test procedure for checking function|Expected output | Actual output|Pass/Fail|
|-|-|-|-|-|-|
|sorting |color sensing and seggregating based on shape|sorter will sort soap|color sensor should sense color and sorter(servo) should segregate accordingly |based on color sensed by sensor it is segrergating|PASS|

 ### SPRINT 
|Functions|Planned inputs for the function|Test procedure for checking function|Expected output | Actual output|Pass/Fail|
|-|-|-|-|-|-|
|Storing| Manual input of soaps and detection through ir sensor|Ir sensor will sense the object if it detects conveyor moves|It should sense soap and conveyor should rotate|It is sensing and conveyor is moving|PASS|

