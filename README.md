# SPAD XIII for DCS World

A free SPAD S.XIII C.1 fighter of 1918 for DCS World, by PaleRider37 Studios: outside model, clickable cockpit, own flight model, seven paint schemes and two Instant Action missions. Early test version.

**Version 0.2.36 has not been flown yet.** It should fly like version 0.2.34, which was flown in DCS on 28 December 2026: it took off, fired its guns and landed without damage. In the flight model, only the drawn wheels and tail skid are new. More testers are welcome.

## New in 0.2.36
- **Pedals:** curved metal pedals as on the real aircraft. The engine's water pipe and the oil filter no longer block the right one.
- **Wheels and tail skid:** they now move with the springs, so they stand on the ground and no longer sink into it.
- **Windscreen:** flat green frame, clear glass with a visible edge, and a folded aluminum base with slots and screws.
- **Cockpit rim:** softer, more even folds in the leather.
- **Outside:** woven water hoses with drilled clamps, chipped paint on the struts and a darker propeller.

Version 0.2.34 brought calmer cockpit colors and the detailed throttle quadrant.

![The SPAD XIII from the front left](pictures/nose.jpg)

**THIS MATERIAL IS NOT MADE OR SUPPORTED BY TFC.** It is not affiliated with Eagle Dynamics.

![Cockpit from the pilot's seat](pictures/cockpit.jpg)

![The windscreen from the pilot's seat](pictures/windscreen.jpg)

![The wheels stand on the ground](pictures/wheels.jpg)

![The pedals, the water pipe and the oil filter](pictures/pedals.jpg)

![Throttle, mixture and radiator levers](pictures/throttle.jpg)

![Airspeed gauge and altimeter](pictures/gauges.jpg)

![The pilot](pictures/pilot.jpg)

All pictures are renders of the mod's own model, not taken in DCS.

## You need
- DCS World on Windows. The aircraft needs no extra module, and the Caucasus map comes with DCS.
- About 350 MB of disk space.

## Install
1. Close DCS.
2. Download `SPAD-XIII_0.2.36.zip` from the [latest release](../../releases/latest) and unpack it.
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
- Only two complete test flights so far, in versions 0.2.33 and 0.2.34. On landing, keep the wings level: a wingtip touched the ground in one of them.
- The pilot's head does not move. Some parts outside are still simple, and there is little wear.
- The engine sound is made by computer. VR is only lightly tested.
- For testing, the mod writes `Saved Games\DCS\Logs\Spad13_flight.csv`. It stays on your PC.

## Tell us
Open an issue on this page. Say what you did and what you saw, and add a screenshot if you can. If DCS crashed, add `Saved Games\DCS\Logs\dcs.log`. Look through it first, because it can hold your Windows user name.

## Terms and credits
Free to use, change and share, not to sell: see [LICENSE-RELEASE.md](LICENSE-RELEASE.md). Made with the help of AI tools. The flight model was built with an interface header from IGServal's [Basic EFM Template](https://github.com/IGServal/DCS-Basic-EFM-Template), MIT license: see [THIRD_PARTY.txt](THIRD_PARTY.txt).
