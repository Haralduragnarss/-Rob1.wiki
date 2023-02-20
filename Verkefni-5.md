Markmiðið í þessu verkefni var að vinna með arm og færiband til að flokka mismunandi diska. Diskarnir eru rauðir, grænir og bláir. Færibandið átti að henda út rauðu diskunum en armurinn að sortera þá grænu og bláu. Þetta heppnaðist enn ekki tókst að mynda þetta þar sem armurinn var leiðinlegur...

[Myndband](https://www.youtube.com/shorts/2U0COaPhdLU)



### Kóði
Main cpp
###
``` C++
/*----------------------------------------------------------------------------*/
/*                                                                            */
/*    Module:       main.cpp                                                  */
/*    Author:       VEX                                                       */
/*    Created:      Tue Mar 16 2021                                           */
/*    Description:  Arm Workcell - With Sensors                               */
/*                                                                            */
/*    This example will help you get started with the V5                      */
/*    Workcell with sensors                                                   */
/*                                                                            */
/*----------------------------------------------------------------------------*/

// ---- START VEXCODE CONFIGURED DEVICES ----
// Robot Configuration:
// [Name]               [Type]        [Port(s)]
// RoboticArm1          RoboticArm    1, 2, 3, 4, A, B, C, D
// EStop                bumper        E               
// Magnet7              electromagnet 7               
// EntryMotor           motor         8               
// TransportMotor       motor         5               
// ExitMotor            motor         9               
// DiverterMotor        motor         10              
// Optical6             optical       6               
// Load                 line          F               
// Pickup               line          G               
// Exit                 line          H               
// ---- END VEXCODE CONFIGURED DEVICES ----

#include "vex.h"

using namespace vex;

// Function to run when the emergency stop button is pressed
void onEStopPressed() {
  RoboticArm1.emergencyStop();
}

// Task function to constantly display the arm position and sensor values on the brain screen
int positionSensorDisplay() {
  while (true) {
    Brain.Screen.clearScreen();

    // Display the X position on row 1
    Brain.Screen.setCursor(1, 1);
    Brain.Screen.print("Arm X: %0.3f", RoboticArm1.getAxisPosition(xaxis));

    // Display the Y position on row 2
    Brain.Screen.newLine();
    Brain.Screen.print("Arm Y: %0.3f", RoboticArm1.getAxisPosition(yaxis));

    // Display the Z position on row 3
    Brain.Screen.newLine();
    Brain.Screen.print("Arm Z: %0.3f", RoboticArm1.getAxisPosition(zaxis));

    // Display if a disk is detected on row 4
    Brain.Screen.newLine();
    Brain.Screen.print("Disk Detect: %s", Optical6.isNearObject() ? "TRUE" : "FALSE");

    // Display the color of the disk if an object is found on row 5
    Brain.Screen.newLine();
    Brain.Screen.print("R: %s", Optical6.color() == red ? "TRUE" : "FALSE");
    Brain.Screen.print(" / B: %s", Optical6.color() == blue ? "TRUE" : "FALSE");
    Brain.Screen.print(" / G: %s", Optical6.color() == green ? "TRUE" : "FALSE");

    // Display the percentage of light reflected back from the Load Sensor on row 6
    Brain.Screen.newLine();
    Brain.Screen.print("Load: %3d", Load.reflectivity());

    // Display the percentage of light reflected back from the Pickup Sensor on row 7
    Brain.Screen.newLine();
    Brain.Screen.print("Pickup: %3d", Pickup.reflectivity());

    // Display the percentage of light reflected back from the Exit Sensor on row 8
    Brain.Screen.newLine();
    Brain.Screen.print("Exit: %3d", Exit.reflectivity());
    wait(0.2, seconds);
  }
  return 0;
}

// sort a red disc
void onRedDetected() {
  // Insert code here for sorting the red discs
  // Load red disk
  EntryMotor.spin(forward);
  wait(2,sec);
  EntryMotor.stop();
  // Move red disk onto transport conveyor
  TransportMotor.spin(forward);
  // Spin diverter when disk is detected by load sensor
  waitUntil(Load.reflectivity() > 5);
  DiverterMotor.spinToPosition(90,degrees);
  // Spin exit conveyor until disk is detected by exit sensor
  ExitMotor.spin(forward);
  waitUntil(Exit.reflectivity() > 7);
  // Stop all conveyors when disk is detected by exit sensor
  TransportMotor.stop();
  ExitMotor.stop();
}

// sort a green disc
void onGreenDetected() {
  // Insert code here for sorting the green discs
  // Load green disk
  EntryMotor.spin(forward);
  wait(2,sec);
  EntryMotor.stop();
  // Move green disk onto transport conveyor
  TransportMotor.spin(forward);
  // Spin diverter when disk is detected by load sensor
  waitUntil(Load.reflectivity() > 5);
  DiverterMotor.spinToPosition(0,degrees);
  // Pass the green disk through the transport conveyor
  waitUntil(Pickup.reflectivity() > 5);
  // Stop transport conveyor when disk is detected by pickup sensor
  TransportMotor.stop();
  // Sort the green disk
  RoboticArm1.moveToPositionJoint(4.70,5.0,3.35);
  wait(1,sec);
  Magnet7.pickup();
  RoboticArm1.moveToPositionJoint(7.1,2.85,3.3);
  wait(1,sec);
  Magnet7.drop();
}

// sort a blue disc
void onBlueDetected() {
  // Insert code here for sorting the blue discs
  // Load blue disk
  EntryMotor.spin(forward);
  wait(2,sec);
  EntryMotor.stop();
  // Move blue disk onto transport conveyor
  TransportMotor.spin(forward);
  // Spin diverter when disk is detected by load sensor
  waitUntil(Load.reflectivity() > 5);
  DiverterMotor.spinToPosition(0,degrees);
  // Pass the blue disk through the transport conveyor
  waitUntil(Pickup.reflectivity() > 5);
  // Stop transport conveyor when disk is detected by pickup sensor
  TransportMotor.stop();
  // Sort the blue disk
  RoboticArm1.moveToPositionJoint(4.9,5.3,3.35);
  wait(1,sec);
  Magnet7.pickup();
  RoboticArm1.moveToPositionJoint(9.4,4.5,2.85);
  wait(1,sec);
  Magnet7.drop();
}

int main() {
  // Initializing Robot Configuration. DO NOT REMOVE!
  vexcodeInit();
  
    // register emergency stop event handler
  EStop.pressed(onEStopPressed);

  // short wait to make sure the emergency stop event is fully registered
  wait(15, msec);

  // initial device setup
  RoboticArm1.setMasteringValues(1612.0, 1987.0, 2057.0, 553.0);
  RoboticArm1.setToolTipOffset(-0.7, 0.0, -1.0);
  Magnet7.setPower(100);
  Optical6.setLight(ledState::on);
  Optical6.setLightPower(100, percent);
  EntryMotor.setVelocity(70, percent);
  TransportMotor.setVelocity(15, percent);
  ExitMotor.setVelocity(50, percent);
  DiverterMotor.setVelocity(30, percent);
  //RoboticArm1.enableManualMovement();
  Brain.Screen.setFont(mono30);

  // start the position and sensor value display task
  vex::task positionSensorDisplayTask(positionSensorDisplay);

  // actual logic for sorting discs by color
  while (true) {
    waitUntil(Optical6.isNearObject());
    if (Optical6.color() == red) {
      onRedDetected();
    }
    else if (Optical6.color() == blue)
    {
      onBlueDetected();
    }
    else if (Optical6.color() == green)
    {
      onGreenDetected();
    }
    wait(5, msec);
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
motor RoboticArm1_mJ1 = motor(PORT1, ratio18_1, false);
motor RoboticArm1_mJ2 = motor(PORT2, ratio18_1, true);
motor RoboticArm1_mJ3 = motor(PORT3, ratio18_1, false);
motor RoboticArm1_mJ4 = motor(PORT4, ratio18_1, false);
pot RoboticArm1_mJ1_pot = pot(Brain.ThreeWirePort.A);
pot RoboticArm1_mJ2_pot = pot(Brain.ThreeWirePort.B);
pot RoboticArm1_mJ3_pot = pot(Brain.ThreeWirePort.C);
pot RoboticArm1_mJ4_pot = pot(Brain.ThreeWirePort.D);
RoboticArm RoboticArm1 = RoboticArm(RoboticArm1_mJ1, RoboticArm1_mJ1_pot, RoboticArm1_mJ2, RoboticArm1_mJ2_pot, RoboticArm1_mJ3, RoboticArm1_mJ3_pot, RoboticArm1_mJ4, RoboticArm1_mJ4_pot);
bumper EStop = bumper(Brain.ThreeWirePort.E);
electromagnet Magnet7 = electromagnet(PORT7);
motor EntryMotor = motor(PORT8, ratio18_1, false);
motor TransportMotor = motor(PORT5, ratio18_1, false);
motor ExitMotor = motor(PORT9, ratio18_1, true);
motor DiverterMotor = motor(PORT10, ratio18_1, false);
optical Optical6 = optical(PORT6);
line Load = line(Brain.ThreeWirePort.F);
line Pickup = line(Brain.ThreeWirePort.G);
line Exit = line(Brain.ThreeWirePort.H);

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
