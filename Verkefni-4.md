Markmiðið í þessu verkefni var að láta róbotinn keyra eftir línu. Til þess þurfti að nota þrjá línu-sensora. Ef að að hægri línu skynjarinn skynjaði línuna þá átti hann að rétta sig aðeins af með að beygja smá til vinstri, sama gildi með vinstri línu skynjarann. Ef að hann skynjaði ekki neina línu þá átti hann að beygja til baka, öfugt við seinustu beygju sem hann tóka til að finna línuna aftur og halda för sinni áfram.

[Myndband](https://www.youtube.com/shorts/2U0COaPhdLU)



### Kóði
Main cpp
###
``` C++
/*----------------------------------------------------------------------------*/
/*                                                                            */
/*    Module:       main.cpp                                                  */
/*    Author:       VEX                                                       */
/*    Created:      Thu Sep 26 2019                                           */
/*    Description:  V5 project                                                */
/*                                                                            */
/*   This program will have the robot move left when it senses higher         */
/*   reflectivity than the threshold (Light maximum reflectivity +            */
/*   Dark maximum reflectivity / 2) and will move to the right when it        */
/*   senses less reflectivity than the threshold.                             */
/*                                                                            */
/*   IMPORTANT: In order for this program to work correctly, the Line         */
/*   Tracker needs to be mounted facing down towards the ground, close        */
/*   to the ground.                                                           */
/*                                                                            */
/*----------------------------------------------------------------------------*/

// ---- START VEXCODE CONFIGURED DEVICES ----
// Robot Configuration:
// [Name]               [Type]        [Port(s)]
// LineTrackerA         line          A               
// LeftMotor            motor         3               
// RightMotor           motor         7               
// ---- END VEXCODE CONFIGURED DEVICES ----

#include "vex.h"

using namespace vex;


void whenEmergencyStop() {
  Drivetrain.stop();
  task::stopAll();
}

//C er vinstri
//B er miðja
//A er hægri


float threshold;

int stopTask() {
  while(true)  {
    BumperH.pressed(whenEmergencyStop);
    Controller1.ButtonB.pressed(whenEmergencyStop);
  }
  return 0;
}

int skjarTask() {
    threshold = 30;
    while (true) {
      //VINSTRI = A
      //MIÐJA = B
      //HÆGRI = C
      vex::task::sleep(100);
      int left = LineTrackerA.reflectivity();
      int center = LineTrackerB.reflectivity();
      int right = LineTrackerC.reflectivity();

      
      Brain.Screen.clearScreen();
      Brain.Screen.setCursor(1,1);

      //if (LineTrackerC.reflectivity() > threshold && LineTrackerA.reflectivity() < threshold && LineTrackerC.reflectivity() < threshold) {
      if (center < threshold) {
        Brain.Screen.print("I midju");
      }
      //ef hægri sér línu og miðja sér línu en ekki vinstri (er vinstra megin)
      //if (LineTrackerA.reflectivity() > threshold && LineTrackerB.reflectivity() > threshold && LineTrackerC.reflectivity() < threshold) {
      else if (left < threshold) {
        Brain.Screen.print("Haegra megin");
      }
      //ef hægri sér ekki línu, miðja sér línu og vinstri sér línu (er hægra megin)
      //else if (LineTrackerA.reflectivity() < threshold && LineTrackerB.reflectivity() > threshold && LineTrackerC.reflectivity() > threshold)
      else if (right < threshold) {
        Brain.Screen.print("Vinstra megin");
      } else {
        Brain.Screen.print("Tyndur");
      }
  }
  return 0;
}

int mainTask() {
  //Drivetrain.setDriveVelocity(50,percent);
  threshold = 30;
  // 0 er vinstri, 1 hægri
  char sidastaBeygja;

  while (true) {
    vex::task::sleep(100);
    int left = LineTrackerA.reflectivity();
    int center = LineTrackerB.reflectivity();
    int right = LineTrackerC.reflectivity();

    // áfram
    //Brain.Screen.setCursor(1,1);
    //Brain.Screen.clearLine();
    if(center < threshold) {
      //keyra beint
      Drivetrain.drive(forward);
      //Brain.Screen.clearScreen();
      //Brain.Screen.print("AFRAM");


    } else if(left < threshold) {
      // beygja til hægri
      Drivetrain.stop();
      //RightMotor.spin(directionType::fwd, 20, velocityUnits::pct);
      LeftMotor.spin(forward);
      RightMotor.spin(reverse);
      //Brain.Screen.clearScreen();
      //Brain.Screen.print("vinstri");
      // 0 er vinstri, 1 hægri

      sidastaBeygja = 'v';
    }

    // beygja til vinstri
    else if(right < threshold) {
      //turn right
      Drivetrain.stop();
      //LeftMotor.spin(directionType::fwd, 20, velocityUnits::pct);
      RightMotor.spin(forward);
      LeftMotor.spin(reverse);

      //Brain.Screen.clearScreen();
      //Brain.Screen.print("hægri");
      // 0 er vinstri, 1 hægri
      sidastaBeygja = 'h';
    }

    // if center sensor detects the line, go straight
    
    // if no sensor detects the line, do smth
    else {
      //Brain.Screen.print("Fer í fall");
      Drivetrain.stop();
      if (sidastaBeygja == 'v') {
        LeftMotor.spin(forward);
        RightMotor.spin(reverse);
        //Brain.Screen.print("Hægri");
      } else if (sidastaBeygja == 'h') {
        RightMotor.spin(forward);
        LeftMotor.spin(reverse);
        //Brain.Screen.print("Vinstri");

      }
    }
  }
  return 0;
}


int main() {
  // Initializing Robot Configuration. DO NOT REMOVE!
  vexcodeInit();
  Drivetrain.setDriveVelocity(15, percent);
  LeftMotor.setVelocity(10, percent);
  RightMotor.setVelocity(10, percent);
  vex::task t(mainTask); 
  vex::task sk(skjarTask);
  vex::task s(stopTask); 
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
motor LeftMotor = motor(PORT3, ratio18_1, true);
motor RightMotor = motor(PORT7, ratio18_1, false);

drivetrain Drivetrain = drivetrain(LeftMotor, RightMotor, 319.19, 295, 40, mm, 1);

bumper BumperH = bumper(Brain.ThreeWirePort.H);
controller Controller1 = controller(primary);
sonar RangeFinderE = sonar(Brain.ThreeWirePort.E);
line LineTrackerA = line(Brain.ThreeWirePort.A);
line LineTrackerB = line(Brain.ThreeWirePort.B);
line LineTrackerC = line(Brain.ThreeWirePort.C);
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