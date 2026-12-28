# SPAD XIII for DCS World

A free SPAD S.XIII C.1 fighter of 1918 for DCS World, by PaleRider37 Studios: outside model, clickable cockpit, own flight model, seven paint schemes and two Instant Action missions. Early test version.

**Version 0.2.34 changes only the looks and has not been flown yet.** Its flight model is the same file as in version 0.2.33, which was flown in DCS once, on 27 December 2026: it took off straight, fired both guns, landed and rolled to a stop. More testers are welcome.

## New in 0.2.34
- **Calmer cockpit colors:** darker, duller wood and brass, and less bright dials.
- **Throttle quadrant:** toothed metal frame, brass bearings, turned wooden throttle handle, new mixture wheel and rod ends.
- **More cockpit detail:** stick grip, ignition leads, backs of the guns and bracing wires.
- **Outside:** the exhaust pipes come out of their openings, the radiator core shows its honeycomb, and the water pipes and the leather roll on the upper wing have better shapes.

Version 0.2.33 brought the take-off fix, the pilot, readable gauges and two more paint schemes.

![The SPAD XIII from the front left](pictures/nose.jpg)

**THIS MATERIAL IS NOT MADE OR SUPPORTED BY TFC.** It is not affiliated with Eagle Dynamics.

![Cockpit from the pilot's seat](pictures/cockpit.jpg)

![Throttle, mixture and radiator levers](pictures/throttle.jpg)

![Airspeed gauge and altimeter](pictures/gauges.jpg)

![The pilot](pictures/pilot.jpg)

All pictures are renders of the mod's own model, not taken in DCS.

## You need
- DCS World on Windows. The aircraft needs no extra module, and the Caucasus map comes with DCS.
- About 350 MB of disk space.

## Install
1. Close DCS.
2. Download `SPAD-XIII_0.2.34.zip` from the [latest release](../../releases/latest) and unpack it.
3. Copy the folder `SPAD-XIII` into `Saved Games\DCS\Mods\aircraft` in your Windows user folder. Make the folders `Mods` and `aircraft` if they are not there. If you have an older version, delete its `SPAD-XIII` folder first.
4. Check that this file exists: `Saved Games\DCS\Mods\aircraft\SPAD-XIII\entry.lua`.
5. Start DCS. The missions are under Instant Action, SPAD XIII, Caucasus.

If DCS lists the aircraft but it can't be flown, Windows may have blocked the flight model: right-click `SPAD-XIII\bin\SpadXIIIFM.dll`, choose Properties and tick Unblock.

To remove the mod, close DCS and delete the folder `Mods\aircraft\SPAD-XIII`.

## Controls
The usual single-engine controls of DCS. In the cockpit, the mouse works the throttle, mixture, radiator shutters, magnetos and starter. Keys for the SPAD's own controls are under Controls, "SPAD XIII cockpit".

## Take-off
Open the throttle fully within about four seconds. Push the stick a little forward from about 45 km/h, and keep the nose straight with small pedal movements. It lifts off at about 110 to 130 km/h.

## Known limits
- Only one test flight so far, in version 0.2.33. On landing it can lean over far enough for a wingtip to touch the ground.
- The pilot's head does not move. Some parts outside are still simple, and there is almost no wear.
- The engine sound is made by computer. VR is only lightly tested.
- For testing, the mod writes `Saved Games\DCS\Logs\Spad13_flight.csv`. It stays on your PC.

## Tell us
Open an issue on this page. Say what you did and what you saw, and add a screenshot if you can. If DCS crashed, add `Saved Games\DCS\Logs\dcs.log`. Look through it first, because it can hold your Windows user name.

## Terms and credits
Free to use, change and share, not to sell: see [LICENSE-RELEASE.md](LICENSE-RELEASE.md). Made with the help of AI tools. The flight model was built with an interface header from IGServal's [Basic EFM Template](https://github.com/IGServal/DCS-Basic-EFM-Template), MIT license: see [THIRD_PARTY.txt](THIRD_PARTY.txt).
