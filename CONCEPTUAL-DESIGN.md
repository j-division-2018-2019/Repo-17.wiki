# Black box representation:

![black box](https://user-images.githubusercontent.com/47129348/52953923-d4dba000-33ae-11e9-9899-d2c14bf8c3ef.png)
# # User Interaction-System Behaviour Table
### 1.Input and Storage
|User interaction|System Behaviour|
|-|-|
|1.Turn the machine on|* Machine turns on|
| |* Check the availability of the object|
|2.Placing the object|* Collect the object|
| |* Store the object|
| |* proceed to sort|
### 2.Sensing
|User Interaction|System Behaviour|
|-|-|
|1.Give input|* Accept the input|
| |* Analyze the input|
### 3.Sorting
|User Interaction|System Behaviour|
|-|-|
| |* Start the conveyer belt|
| |* Stop the conveyer belt|
| |* Identify the shape|
| |* Sort based on shape|
| |* Start the conveyer belt|
| |* Stop the conveyer belt|
| |* Identify the colour|
| |* Sort based on colour|
### 4.Dispatching
|User Interaction|System Behaviour|
|-|-|
| |* Collect the sorted object| 
| |* Notify|
# Glass box representation:

![glass box](https://user-images.githubusercontent.com/47129348/52986564-f758d200-341d-11e9-8353-4856fdef494d.png)

## Functional Tree:
![function tree](https://user-images.githubusercontent.com/47129348/52986667-561e4b80-341e-11e9-9ef3-28694b1f9fdf.png)

## MORPHOLOGICAL CHART:-
|Functions|Mean 1|Mean 2|Mean 3|Mean 4|
|-|-|-|-|-|
|Activation|Wi-fi|bluetooth|wired|----|
|Movement|Conveyer|Robotic arm|Multi-directional conveyer belt|----|
|Sensors|Ultrasonic sensor|TCS3400|TCS3200|IR TCS34715|
|Controller|arduino mega|arduino nano|arduino UNO|----|
|Sorting|Pick and place|Slider|----|----|
|Notification|Buzzer|LED light|Digital Display|----|