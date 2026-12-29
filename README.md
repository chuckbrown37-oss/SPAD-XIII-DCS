# SPAD XIII for DCS World

A free SPAD S.XIII C.1 fighter of 1918 for DCS World, by PaleRider37 Studios: outside model, clickable cockpit, own flight model, seven paint schemes and two Instant Action missions. Early test version.

**Version 0.2.39 has not been flown yet.** Its handling is the same as in version 0.2.36, which was flown in DCS on 28 December 2026. The fuel system and the engine start are new. More testers are welcome.

## New since 0.2.36
- **Fuel system:** a main tank under air pressure and a small tank in the upper wing, with working cocks and a hand pump. Without pressure, or with the cock closed, the engine quits.
- **Engine start by hand:** fuel, pressure, magnetos, then the starting crank. The normal DCS start key still does it all for you.
- **Engine and nose:** denser radiator, new shutters, gear cover and propeller hub, and a much more complete engine back behind the pedals.
- **Pilot:** a scarf that lifts and flaps with speed, in its own color for each paint scheme, and a head built to follow the player's view.
- **Computer-flown SPADs** now have their proper engine power.

![The SPAD XIII from the front left](pictures/nose.jpg)

**THIS MATERIAL IS NOT MADE OR SUPPORTED BY TFC.** It is not affiliated with Eagle Dynamics.

![Cockpit from the pilot's seat](pictures/cockpit.jpg)

![The hand pump cock, fuel cock and air cock](pictures/cocks.jpg)

![The hand pump and the starting crank](pictures/pump.jpg)

![The windscreen from the pilot's seat](pictures/windscreen.jpg)

![The wheels stand on the ground](pictures/wheels.jpg)

![The back of the engine, the pedals and the oil filter](pictures/pedals.jpg)

![Throttle, mixture and radiator levers](pictures/throttle.jpg)

![Airspeed gauge and altimeter](pictures/gauges.jpg)

![The pilot's scarf in flight](pictures/scarf.jpg)

All pictures are renders of the mod's own model, not taken in DCS.

## You need
- DCS World on Windows. The aircraft needs no extra module, and the Caucasus map comes with DCS.
- About 350 MB of disk space.

## Install
1. Close DCS.
2. Download `SPAD-XIII_0.2.39.zip` from the [latest release](../../releases/latest) and unpack it.
3. Copy the folder `SPAD-XIII` into `Saved Games\DCS\Mods\aircraft` in your Windows user folder. Make the folders `Mods` and `aircraft` if they are not there. If you have an older version, delete its `SPAD-XIII` folder first.
4. Check that this file exists: `Saved Games\DCS\Mods\aircraft\SPAD-XIII\entry.lua`.
5. Start DCS. The missions are under Instant Action, SPAD XIII, Caucasus.

If DCS lists the aircraft but it can't be flown, Windows may have blocked the flight model: right-click `SPAD-XIII\bin\SpadXIIIFM.dll`, choose Properties and tick Unblock.

To remove the mod, close DCS and delete the folder `Mods\aircraft\SPAD-XIII`.

## Controls
The usual single-engine controls of DCS. In the cockpit, the mouse works the throttle, mixture, radiator shutters, magneto switch, fuel and air cocks, hand pump and starting crank. Left click turns a cock one way, right click turns it back. Keys for the SPAD's own controls are under Controls, "SPAD XIII cockpit".

## Starting the engine
**Easy:** the normal DCS engine start key does everything.

**By hand:**
1. Magneto switch on, mixture rich, throttle nearly closed.
2. Fuel cock (ESSENCE) to OUVERT, the main tank.
3. Air cock (AIR) to A MAIN, and open the hand pump cock on the left.
4. Hold the hand pump, the black ring under the right side of the panel, until the air pressure gauge shows about 100.
5. Click the starting crank, right below it.
6. When the engine runs, turn the air cock to MOTEUR and close the hand pump cock.

The wing tank (NOURRICE) needs no pressure and lasts about 20 minutes. Use it if the pressure fails. If a start can't work, a short line on the screen should say why.

## Take-off
Open the throttle fully within about four seconds. Push the stick a little forward from about 45 km/h, and keep the nose straight with small pedal movements. It lifts off at about 110 to 130 km/h.

## Known limits
- Only a few test flights so far, the last ones in version 0.2.36. The new fuel system has only been tested outside DCS. On landing, keep the wings level: a wingtip touched the ground in one of them.
- The gun cocking levers don't move yet, and overheating does no lasting damage. Some parts outside are still simple, and there is little wear.
- The engine sound is made by computer. VR is only lightly tested.
- For testing, the mod writes `Saved Games\DCS\Logs\Spad13_flight.csv`. It stays on your PC.

## Tell us
Open an issue on this page. Say what you did and what you saw, and add a screenshot if you can. If DCS crashed, add `Saved Games\DCS\Logs\dcs.log`. Look through it first, because it can hold your Windows user name.

## Terms and credits
Free to use, change and share, not to sell: see [LICENSE-RELEASE.md](LICENSE-RELEASE.md). Made with the help of AI tools. The flight model was built with an interface header from IGServal's [Basic EFM Template](https://github.com/IGServal/DCS-Basic-EFM-Template), MIT license: see [THIRD_PARTY.txt](THIRD_PARTY.txt).
