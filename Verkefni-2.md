Í þessu verkefni voru tveir liðir með mismunandi markmið.
Í fyrri liðinum var markmiðið að forrita fjarstýringu þannig að báðir snúðar virka til að færa róbot fram og aftur, og snúa. Svo þurfti að setja forrita tvo takka til að lyfta, síga og opna arminn. Við létum L1 og L2 lyfta og síga og svo R1 og R2 opna og loka greipinni. Joystickin færðu róbotinn fram og aftur.

[Myndband](https://www.youtube.com/shorts/9cqdhZAcJlo)

Í seinni lið áttum við að bæta við neyðarhnappi sem myndi stoppa róbotinn ef neyðartilfelli kæmi upp á. Við létum takka á róbotinn sjálfan til að stoppa og svo einnig létum við B-takkann á fjarstýringunni slökkva á öllu. Svo prófuðum við þetta með að láta hann keyra eftir braut.

[Myndband](https://www.youtube.com/watch?v=6IETUwKR0Fs)

### Kóðar
### Liður 1
Main cpp
###
``` C++
/*----------------------------------------------------------------------------*/
/*                                                                            */
/*    Module:       main.cpp                                                  */
/*    Author:       VEX                                                       */
/*    Created:      Tue Oct 01 2019                                           */
/*    Description:  Clawbot Control                                           */
/*                  This program uses Controller events to drive the arm and  */
/*                  claw of the V5 Clawbot.                                   */
/*                                                                            */
/*----------------------------------------------------------------------------*/

// ---- START VEXCODE CONFIGURED DEVICES ----
// Robot Configuration:
// [Name]               [Type]        [Port(s)]
// Controller1          controller                    
// LeftMotor            motor         3               
// RightMotor           motor         7               
// ClawMotor            motor         10              
// ArmMotor             motor         8               
// ---- END VEXCODE CONFIGURED DEVICES ----

#include "vex.h"

using namespace vex;

// Declare Contoller event callbacks.
void whenControllerL1Pressed() {
  // Lift the ArmMotor.
  ArmMotor.spin(forward);
  // Wait until L1 is released.
  waitUntil(!Controller1.ButtonL1.pressing());
  // Stop the motor
  ArmMotor.stop();
}
void whenControllerL2Pressed() {
  // Lower the ArmMotor.
  ArmMotor.spin(reverse);
  // Wait until L2 is released.
  waitUntil(!Controller1.ButtonL2.pressing());
  // Stop the motor
  ArmMotor.stop();

}
void whenControllerR1Pressed() {
  // Open the ClawMotor.
  ClawMotor.spin(reverse);
  // Wait until R1 is released.
  waitUntil(!Controller1.ButtonR1.pressing());
  // Stop the motor
  ClawMotor.stop();

}
void whenControllerR2Pressed() {
  // Close the ClawMotor.
  ClawMotor.spin(forward);
  // Wait until R2 is released.
  waitUntil(!Controller1.ButtonR2.pressing());
  // Stop the motor
  ClawMotor.stop();
}

int main() {
  // Initializing Robot Configuration. DO NOT REMOVE!
  vexcodeInit();

  // Initialize the Contoller Events
  Controller1.ButtonL1.pressed(whenControllerL1Pressed);
  Controller1.ButtonL2.pressed(whenControllerL2Pressed);
  Controller1.ButtonR1.pressed(whenControllerR1Pressed);
  Controller1.ButtonR2.pressed(whenControllerR2Pressed);

  // Set the brake mode and velocity of the ArmMotor and ClawMotor
  ClawMotor.setStopping(hold);
  ArmMotor.setStopping(hold);

   ClawMotor.setVelocity(30, percent);
   ClawMotor.setVelocity(60, percent);
  // ClawMotor.setVelocity(100, percent);
  ArmMotor.setVelocity(100, percent);


  // Use tank drive to control the robot.
  while (true) {
    LeftMotor.setVelocity(Controller1.Axis2.position(), percent);
    RightMotor.setVelocity(Controller1.Axis3.position(), percent);
    LeftMotor.spin(forward);
    RightMotor.spin(forward);
    
    wait(25, msec);
  }
  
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
      // check the ButtonL1/ButtonL2 status to control ArmMotor
      if (Controller1.ButtonL1.pressing()) {
        ArmMotor.spin(forward);
        Controller1LeftShoulderControlMotorsStopped = false;
      } else if (Controller1.ButtonL2.pressing()) {
        ArmMotor.spin(reverse);
        Controller1LeftShoulderControlMotorsStopped = false;
      } else if (!Controller1LeftShoulderControlMotorsStopped) {
        ArmMotor.stop();
        // set the toggle so that we don't constantly tell the motor to stop when the buttons are released
        Controller1LeftShoulderControlMotorsStopped = true;
      }
      // check the ButtonR1/ButtonR2 status to control ClawMotor
      if (Controller1.ButtonR1.pressing()) {
        ClawMotor.spin(forward);
        Controller1RightShoulderControlMotorsStopped = false;
      } else if (Controller1.ButtonR2.pressing()) {
        ClawMotor.spin(reverse);
        Controller1RightShoulderControlMotorsStopped = false;
      } else if (!Controller1RightShoulderControlMotorsStopped) {
        ClawMotor.stop();
        // set the toggle so that we don't constantly tell the motor to stop when the buttons are released
        Controller1RightShoulderControlMotorsStopped = true;
      }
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
  task rc_auto_loop_task_Controller1(rc_auto_loop_function_Controller1);
}
```
### Verkefni 2.2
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

void whenEmergencyStop() {
  task::stopAll();
}


// LEFT = 0
// RIGHT = 1

int mainTask() {
  // Initialize the Controller Events
  BumperH.pressed(whenEmergencyStop);
  Controller1.ButtonB.pressed(whenEmergencyStop);
  
  //stores all turns as 1s and 0s (0 is left and 1 is right)
  int turns[14] = {1,0,0,1,1,0,1,1,0,1,1,0,0,1};
  int length = 500;
  for(int i = 0; i < 15; i++) {
    Drivetrain.driveFor(forward, length, mm);
    Drivetrain.stop();
    if(turns[i] == 0) {
      Brain.Screen.print("Left");
      Drivetrain.turnFor(right,90,degrees);
      Drivetrain.stop();
    } else if(turns[i] == 1) {
      Brain.Screen.print("Right");
      Drivetrain.turnFor(left,90,degrees);
      Drivetrain.stop();
    }
  }
  Brain.Screen.clearScreen();
  Brain.Screen.print("Completed.");
return 0;
}

int main() {
  // Initializing Robot Configuration. DO NOT REMOVE!
  vexcodeInit();
  vex::task t(mainTask);
}

```
###
Robo-Config
###
``` C++
#include "vex.h"

using namespace vex;
using signature = vision::signature;
using code = vision::code;

// A global instance of brain used for printing to the V5 Brain screen
brain  Brain;

// VEXcode device constructors
controller Controller1 = controller(primary);
motor LeftDriveSmart = motor(PORT3, ratio18_1, true);
motor RightDriveSmart = motor(PORT7, ratio18_1, false);
drivetrain Drivetrain = drivetrain(LeftDriveSmart, RightDriveSmart, 319.19, 295, 40, mm, 1);
bumper BumperH = bumper(Brain.ThreeWirePort.H);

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