# Verkefni 1
Í þessu verkefni voru tveir liðir með mismunandi markmið.
Í fyrri liðinum var markmiðið að framkvæma "suicide" hlaupið nema með róbot. Hann átti að keyra 0.5m fram og svo til baka, koll af kolli þangað til að hann var kominn upp í 2.5m. 
Við byrjuðum á að kóða án þess að nota loopu til að kynnast grunn hreyfingum og skoða hvernig robotinn virkar. Þegar að við fengum hugmynd um virkni hans settum við kóðann í for-loopu og fín-pússuðum. Verkefnið gekk eftir óskum og tókum við það upp á síma.

[Myndband](https://www.youtube.com/watch?v=CEriixLk70Y)

Í seinni lið áttum við að láta róbotinn keyra eftir braut þar sem 90 gráðu beygjur komu á 50cm fresti annaðhvort til vinstri eða hægri.
Við notuðum  Drivetrain.turnfor() og Drivetrain.drivefor() til að keyra og beygja. Síðan gerðum array af 0 og 1 þar sem 0 var "vinstri" og 1 "hægri". Svo var if-setning til að skoða hvort að gildi var 0 eða 1 til að ákveða beygju og tókst þetta á endanum. 

[Myndband](https://www.youtube.com/shorts/MdgW4uNhE_Q)

### Kóðar
## Liður 1
### Main.cpp
``` C++



/----------------------------------------------------------------------------/
/*                                                                            /
/    Module:       main.cpp                                                  /
/    Author:       VEX                                                       /
/    Created:      Wed Sep 25 2019                                           /
/    Description:  Moving Forward (mm)                                       /
/                                                                            /
/    This Program drives the robot forward for 150 millimeters.              /
/                                                                            /
/                                                                            /
/----------------------------------------------------------------------------*/

// ---- START VEXCODE CONFIGURED DEVICES ----
// Robot Configuration:
// [Name]               [Type]        [Port(s)]
// Drivetrain           drivetrain    3, 7
// ---- END VEXCODE CONFIGURED DEVICES ----

#include "vex.h"

using namespace vex;

int main() {
  // Initializing Robot Configuration. DO NOT REMOVE!
  vexcodeInit();
  int length = 500;
  for (int i = 0; i < 5; i++) {
    Brain.Screen.print(length);
    Drivetrain.driveFor(forward, length, mm);
    Drivetrain.stop();
    Drivetrain.driveFor(reverse, length, mm);
    length += 500;
    Brain.Screen.clearScreen();
  }

}

```

### Robo-Config.cpp

``` C++
#include "vex.h"

using namespace vex;
using signature = vision::signature;
using code = vision::code;

// A global instance of brain used for printing to the V5 Brain screen
brain  Brain;

// VEXcode device constructors
motor LeftDriveSmart = motor(PORT3, ratio18_1, false);
motor RightDriveSmart = motor(PORT7, ratio18_1, true);
drivetrain Drivetrain = drivetrain(LeftDriveSmart, RightDriveSmart, 319.19, 295, 40, mm, 1);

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
## Liður 2
### Main.cpp
``` C++

/----------------------------------------------------------------------------/
/*                                                                            /
/    Module:       main.cpp                                                  /
/    Author:       VEX                                                       /
/    Created:      Wed Sep 25 2019                                           /
/    Description:  Moving Forward (mm)                                       /
/                                                                            /
/    This Program drives the robot forward for 150 millimeters.              /
/                                                                            /
/                                                                            /
/----------------------------------------------------------------------------*/

// ---- START VEXCODE CONFIGURED DEVICES ----
// Robot Configuration:
// [Name]               [Type]        [Port(s)]
// Drivetrain           drivetrain    3, 7
// ---- END VEXCODE CONFIGURED DEVICES ----

#include "vex.h"

using namespace vex;


// LEFT = 0
// RIGHT = 1

int main() {
  // Initializing Robot Configuration. DO NOT REMOVE!
  vexcodeInit();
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
}
```
Robo-config
``` C++
#include "vex.h"

using namespace vex;
using signature = vision::signature;
using code = vision::code;

// A global instance of brain used for printing to the V5 Brain screen
brain  Brain;

// VEXcode device constructors
motor LeftDriveSmart = motor(PORT3, ratio18_1, true);
motor RightDriveSmart = motor(PORT7, ratio18_1, false);
drivetrain Drivetrain = drivetrain(LeftDriveSmart, RightDriveSmart, 319.19, 295, 40, mm, 1);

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