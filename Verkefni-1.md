# Verkefni 1
### Í þessu verkefni voru tveir liðir með mismunandi markmið.
### Í fyrri liðinum var markmiðið að framkvæma "suicide" hlaupið nema með róbot. Hann átti að keyra 0.5m fram og svo til baka, koll af kolli þangað til að hann var kominn upp í 2.5m. 
### Við byrjuðum á að kóða án þess að nota loopu til að kynnast grunn hreyfingum og skoða hvernig robotinn virkar. Þegar að við fengum hugmynd um virkni hans settum við kóðann í for-loopu og fín-pússuðum. Verkefnið gekk eftir óskum og tókum við það upp á síma.

### Í seinni lið áttum við að láta róbotinn keyra eftir braut þar sem beygjur komu á 50cm fresti annaðhvort til vinstri eða hægri í 90 gráðum.
### Við notuðum  Drivetrain.turnfor() og Drivetrain.drivefor() til að keyra og beygja. Síðan gerðum array af 0 og 1 þar sem 0 var "vinstri" og 1 "hægri". Svo var if-setning til að skoða hvort að gildi var 0 eða 1 til að ákveða beygju og tókst þetta á endanum. 


## Kóði
### /----------------------------------------------------------------------------/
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
