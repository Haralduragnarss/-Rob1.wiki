### Í þessu verkefni voru liðirnir þrír.
Í fyrsta liðinum var markmiðið að láta róbotinn keyra endalaust án þess að stoppa og klessa á. Við notuðum Ultrasonic RangeFinder til að skanna hvort að eitthvað hafi verið fyrir framan hann og svo LightSensor til að sjá hvort að nógu bjart var fyrir hann til að keyra.

[Myndband](https://www.youtube.com/shorts/u4LvEP5DQkU)

Liður tvö snérist um að nota VisionSensor til að finna hlut sem var ákveðinn litur.

Seinasti liðurinn, þar var markmiðið að láta róbotinn elta hlut sem var með ákveðinn lit. Ef að hann skynjaði hlut, sem var í okkar tilfelli fjólublár, þá keyrði hann af stað í áttina að honum. Ef að hann fann hann ekki þá leitaði hann af honum.

[Myndband](https://www.youtube.com/shorts/GYu78-DKsjY)


### Kóðar
### Liður 1
Main cpp
###
``` C++
/*----------------------------------------------------------------------------*/
/*                                                                            */
/*    Module:       main.cpp                                                  */
/*    Author:       VEX                                                       */
/*    Created:      Wed Sep 25 2019                                           */
/*    Description:  Moving Forward (mm)                                       */
/*                                                                            */
/*    This Program drives the robot forward for 150 millimeters.              */
/*                                                                            */
/*                                                                            */
/*----------------------------------------------------------------------------*/

// ---- START VEXCODE CONFIGURED DEVICES ----
// Robot Configuration:
// [Name]               [Type]        [Port(s)]
// Drivetrain           drivetrain    3, 7            
// ---- END VEXCODE CONFIGURED DEVICES ----

#include "vex.h"

using namespace vex;

// stops all tasks and stops the drivetrain
void whenEmergencyStop() {
  task::stopAll();
  Drivetrain.stop();
  Brain.Screen.clearScreen();
  Brain.Screen.setFont( fontType::mono40 );
  Brain.Screen.printAt( 10, 50, "STODVAD");
}

int annadTask() {
  while(true) {
    // Initialize the Controller Events
    BumperH.pressed(whenEmergencyStop);
    Controller1.ButtonB.pressed(whenEmergencyStop);
  }
  return 0;
}


int mainTask() {
  double value = 0;
  Brain.Screen.setFont( fontType::mono40 );
  this_thread::sleep_for( 750 );
  Drivetrain.setDriveVelocity(50, velocityUnits::rpm);
  //timer timi;
  //float timi_lidinn = 0;

  //Vegalengd = tími(sek) * (RPM/60 * Ummál)


  while(true) {
    // gets the distance from the ultrasonic sensor
    value = RangeFinderE.distance(distanceUnits::mm);
    //Brain.Screen.printAt(10, 50, "Fjarlaegd: %6.1f mm", value);
    //Brain.Screen.printAt(10, 50, "Birta: %6.1f", LightG.brightness());
    //timi.reset();
      if(LightG.brightness() > 45.0) {
        if(value < 300.0 ) {
          //ef nálægt vegg
          Drivetrain.stop();
          Drivetrain.turnFor(90, degrees);
          //hækkar timi_lidinn um x tíma
      } else {
        //ef ekki nálægt vegg
        //Brain.Screen.printAt( 10, 50, "Tími:", timi.value() );
        Drivetrain.drive(forward);
        //timi_lidinn += timi.value();
      }
    } else {
      //ef myrkur
      Drivetrain.stop();
      Brain.Screen.clearScreen();
      //Brain.Screen.print("Of dimmt");
      //float vl;
      //vl = (timi_lidinn * (10/60 * 320)) / 1000; //vegalengd reiknuð í metrum
      //meðalhraði reiknaður (m/s)
      //float medal = 0;
      //medal = vl / timi_lidinn;
      //Brain.Screen.print("Vegalengd: ",vl);

      //Brain.Screen.printAt(10, 50, "Vegal: %6.1f", vl);
      //Brain.Screen.setCursor(1, 1);
      //Brain.Screen.print("Vegal:%2f",vl);
      //Controller1.Screen.print("Timilidinn:",timi_lidinn);
      //Controller1.Screen.print("Vegal:",vl);
      //Brain.Screen.setCursor(3, 1);
      //Brain.Screen.print("Meðalhraði:%2f",medal);
      wait(25,msec);
    }

    //this_thread::sleep_for( 50 );
    }
  
return 0;
}

int main() {
  // Initializing Robot Configuration. DO NOT REMOVE!
  vexcodeInit();
  vex::task t(mainTask);
  vex::task t2(annadTask);
}

```
###
Robo-Config
``` C++


#include "vex.h"

using namespace vex;
using signature = vision::signature;
using code = vision::code;

// A global instance of brain used for printing to the V5 Brain screen
brain  Brain;

// VEXcode device constructors
controller Controller1 = controller(primary);
motor LeftMotor = motor(PORT3, ratio18_1, true);
motor RightMotor = motor(PORT7, ratio18_1, false);
motor ClawMotor = motor(PORT10, ratio18_1, false);
motor ArmMotor = motor(PORT8, ratio18_1, false);
drivetrain Drivetrain = drivetrain(LeftMotor, RightMotor, 319.19, 295, 40, mm, 1);
bumper BumperH = bumper(Brain.ThreeWirePort.H);
sonar RangeFinderE = sonar(Brain.ThreeWirePort.E);
light LightG = light(Brain.ThreeWirePort.G);

// VEXcode generated functions
// define variable for remote controller enable/disable
bool RemoteControlCodeEnabled = true;
// define variables used for controlling motors based on controller inputs
bool Controller1LeftShoulderControlMotorsStopped = true;
bool Controller1RightShoulderControlMotorsStopped = true;

// define a task that will handle monitoring inputs from Controller1
int rc_auto_loop_function_Controller1() {
  // process the controller input every 20 milliseconds
  // update the motors based on the input values
  while(true) {
    if(RemoteControlCodeEnabled) {
    }
    // wait before repeating the process
    wait(20, msec);
  }
  return 0;
}



/**
 * Used to initialize code/tasks/devices added using tools in VEXcode Pro.
 * 
 * This should be called at the start of your int main function.
 */
void vexcodeInit( void ) {
  // nothing to initialize
}
```
### Liður 3
Main cpp
###
``` C++
/*----------------------------------------------------------------------------*/
/*                                                                            */
/*    Module:       main.cpp                                                  */
/*    Author:       C:\Users\Notandi                                          */
/*    Created:      Wed Feb 01 2023                                           */
/*    Description:  V5 project                                                */
/*                                                                            */
/*----------------------------------------------------------------------------*/

// ---- START VEXCODE CONFIGURED DEVICES ----
// Robot Configuration:
// [Name]               [Type]        [Port(s)]
// VisionSensor         vision        8               
// LeftMotor            motor         3               
// RightMotor           motor         7               
// ---- END VEXCODE CONFIGURED DEVICES ----

#include "vex.h"

using namespace vex;

void whenEmergencyStop() {
  Drivetrain.stop();
  task::stopAll();
}

int stopTask() {
  while(true)  {
    BumperH.pressed(whenEmergencyStop);
    Controller1.ButtonB.pressed(whenEmergencyStop);
  }
  return 0;
}

int skjarTask() {
  int status;
  while(true) {

    Brain.Screen.setCursor(1, 1);
    //ef báðir mótorar snúast (keyrir beint)
    if(LeftMotor.current() > 0.05 && RightMotor.current() > 0.05) {
      if(status != 1) {
        Brain.Screen.clearScreen();
        Brain.Screen.print("Keyrir beint");
        status = 1;
      }
    }
    //ef hægri mótor snýst bara (breygir til vinstri)
    else if(LeftMotor.current() > 0.05 && RightMotor.current() < 0.05) {
      if(status != 3) {
        Brain.Screen.clearScreen();
        Brain.Screen.print("Beygir til vinstri");
        status = 3;
      }
    }
    //ef vinstri mótor snýst bara (beygir til hægri)
    else if(LeftMotor.current() < 0.05 && RightMotor.current() > 0.05) {
      if(status != 2) {
        Brain.Screen.clearScreen();
        Brain.Screen.print("Beygir til hægri");
        status = 2;
      }

    //ef hvorugur snýst (kyrr)
    } else {
      if(status != 0) {
        Brain.Screen.clearScreen();
        Brain.Screen.print("Kyrr");
        status = 0;
      }
    }
    //wait(1, seconds);
  }
}


int mainTask() {

  int centerFOV = 158;
  int offsetX = 80;      // Increase or decrease this value to adjust precision of the turn

  while (true) {
    VisionSensor.takeSnapshot(VisionSensor__PURPLEBOX);

    // If the Vision Sensor detects a matching colored object...
    if (VisionSensor.largestObject.exists) {
      if (VisionSensor.largestObject.centerX > centerFOV + offsetX) {     //...if the object is off to the right, turn right...
        RightMotor.spin(directionType::fwd, 20, velocityUnits::pct);     
        LeftMotor.spin(directionType:: rev, 20, velocityUnits::pct);
      } else if (VisionSensor.largestObject.centerX < centerFOV - offsetX) {   //...else, if the object is off to the left, turn left...
        RightMotor.spin(directionType::rev, 20, velocityUnits::pct);
        LeftMotor.spin(directionType::fwd, 20, velocityUnits::pct);
      } else { // else...(it is roughly centered) stop turning
        double dist = RangeFinderE.distance(distanceUnits::mm);
        // drives if distance is at least 500mm
        if(dist >= 500.0) {
          Drivetrain.drive(forward);
        // stops if distance lower than 500mm
        } 
        //else if(dist <= 400.0) {
         // Drivetrain.driveFor(reverse, 480.0-dist, mm);
      //keyra = false;
        else {
        Drivetrain.stop();
        }
      }
    }
    else {
      RightMotor.stop();
      LeftMotor.spin(directionType::fwd, 20, velocityUnits::pct);

    }
  }
}

int main() {
   // Initializing Robot Configuration. DO NOT REMOVE!
  vexcodeInit();
  vex::task t(mainTask); 
  vex::task s(stopTask); 
  vex::task sk(skjarTask); 
}

```
###
Robo-config
###
``` C++


#include "vex.h"

using namespace vex;
using signature = vision::signature;
using code = vision::code;

// A global instance of brain used for printing to the V5 Brain screen
brain  Brain;

// VEXcode device constructors
/*vex-vision-config:begin*/
signature VisionSensor__PURPLEBOX = signature (1, 789, 1621, 1205, 5581, 7435, 6508, 2.5, 0);
vision VisionSensor = vision (PORT8, 50, VisionSensor__PURPLEBOX);
/*vex-vision-config:end*/
motor LeftMotor = motor(PORT3, ratio18_1, true);
motor RightMotor = motor(PORT7, ratio18_1, false);

drivetrain Drivetrain = drivetrain(LeftMotor, RightMotor, 319.19, 295, 40, mm, 1);

bumper BumperH = bumper(Brain.ThreeWirePort.H);
controller Controller1 = controller(primary);
sonar RangeFinderE = sonar(Brain.ThreeWirePort.E);
// VEXcode generated functions



/**
 * Used to initialize code/tasks/devices added using tools in VEXcode Pro.
 * 
 * This should be called at the start of your int main function.
 */
void vexcodeInit( void ) {
  // nothing to initialize
}
```