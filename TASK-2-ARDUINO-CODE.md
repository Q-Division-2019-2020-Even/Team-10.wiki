

**#include <Servo.h>** 

**int i;**

**int n=15;**

**int ledPin1 = 8;**                  _//LED-1 to indicate start_

**int ledPin2 = 9;**                 _//LED-2 to indicate completion of winding_

**int servoPin = 5;**                 _//Pin for servo motor_

**int motorPin1 = 3;**                _//Pin for DC motor-1_

**int motorPin2 = 4;**               _//Pin for DC motor-1_

**int motorPin3 = 6;**               _//Pin for DC motor-2_

**int motorPin4 = 7;**               _//Pin for DC motor-2_

**Servo Servo;**

**void setup()**
 
**{**

  **Serial.begin(9600);**

  **pinMode(ledPin1, OUTPUT);**

  **pinMode(ledPin2, OUTPUT);**
 
**}**

**void loop()**

**{**
    
   **Servo.attach(servoPin);**        _//We need to attach the servo to the used pin number_
  
   **digitalWrite(ledPin1, HIGH);**   _//Turn the LED-1 on to indicate the start of the process(HIGH is the voltage level)_

   **delay(2000);**                   _//Wait for 2 second_

   **digitalWrite(ledPin1, LOW);**    _//Turn the LED-1 off by making the voltage LOW_

   **digitalWrite(motorPin1, HIGH);** _//Starting the DC motor-1 with maximum speed in clockwise direction by which winding starts_

   **digitalWrite(motorPin2, LOW);**
  
   **for (i =0; i <= 15; i++)**

   **{**
   **Servo.write(0);**                _//Linear motion of wool_

   **Servo.write(90);**               _//Servo motor goes from 0 degree to 90 degrees and then back to 0 degree (to and fro motion)_

   **Servo.write(0);**

   **}**

   **Servo.detach();**                _//Stop servo motor which stops linear motion_
   
   **digitalWrite(motorPin1, LOW);**  _//Stop dc motor-1 which stops winding_

   **digitalWrite(motorPin2, LOW);**
    
   **digitalWrite(ledPin2, HIGH);**  _//Turn the LED-2 on to indicate the completion of winding(HIGH is the voltage level)_

   **delay(2000)**;                   _//Wait for 2 second_

   **digitalWrite(ledPin2, LOW);**    _//Turn the LED-2 off by making the voltage LOW_   
   
   **digitalWrite(motorPin3, LOW);**  _//Running the DC motor-2 which is in rack and pinion method to position the blade to cut the thread_

   **digitalWrite(motorPin4, HIGH);**

   **delay(4*1000);**                 _//Wait 4 seconds for positioning_
   
   **digitalWrite(motorPin3, LOW);**  _//Stop the DC motor-2 in position_
 
   **digitalWrite(motorPin4, LOW);**
   
   **digitalWrite(motorPin1, HIGH);** _//DC motor-1 is made to run clockwise for 1 second which cuts the thread_

   **digitalWrite(motorPin2, LOW);**

   **delay(1000);**
   
   **digitalWrite(motorPin1, LOW);**  _//DC motor-1 is stopped_

   **digitalWrite(motorPin2, LOW);**
  
   **digitalWrite(motorPin3, HIGH);** _//Dc motor-2 runs in anticlockwise so that the blade gains its original position_

   **digitalWrite(motorPin4, LOW);**

   **delay(4*1000);**                 _//Wait 4 seconds for positioning_
   
   **digitalWrite(motorPin3, LOW);**  _//Stop the DC motor-2_

   **digitalWrite(motorPin4, LOW);**
      
   **delay(1000*60);**

**}**