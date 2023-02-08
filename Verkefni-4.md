Markmiðið í þessu verkefni var að láta róbotinn keyra eftir línu. Til þess þurfti að nota þrjá línu-sensora. Ef að að hægri línu skynjarinn skynjaði línuna þá átti hann að rétta sig aðeins af með að beygja smá til vinstri, sama gildi með vinstri línu skynjarann. Ef að hann skynjaði ekki neina línu þá átti hann að beygja til baka, öfugt við seinustu beygju sem hann tóka til að finna línuna aftur og halda för sinni áfram.

[Myndband](https://www.youtube.com/shorts/PdG6RYbMziQ)



### Kóði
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