# SPAD XIII for DCS World

A free SPAD S.XIII C.1 fighter of 1918 for DCS World, by PaleRider37 Studios: outside model, clickable cockpit, own flight model, seven paint schemes and two Instant Action missions. Early test version.

**Version 0.2.40 has not been flown yet.** Its handling is the same as in version 0.2.36, which was flown in DCS on 28 December 2026. Version 0.2.39 was only opened in DCS and looked at. More testers are welcome.

## New in 0.2.40
- **English and French cockpit:** labels, mouse hints and messages are in English. A checkbox under Options, Special, SPAD XIII brings back the French ones.
- **Guns that jam:** now and then both guns stop, and a line on the screen says which one jammed. Click the back of that gun, or use its key, to work the crank handle. A checkbox turns the jams off.
- **Looks:** slimmer pedals, an oilier engine, brighter label plates, cleaner wing tips and radiator shutters.

New in 0.2.39: a working fuel system, engine start by hand, a flapping scarf, a pilot's head built to follow the player's view, and proper engine power for computer-flown SPADs.

![The SPAD XIII from the front left](pictures/aircraft.jpg)

**THIS MATERIAL IS NOT MADE OR SUPPORTED BY TFC.** It is not affiliated with Eagle Dynamics.

![Cockpit from the pilot's seat, English labels](pictures/cockpit.jpg)

![The same view with the French labels](pictures/cockpit_french.jpg)

![The two guns with the hand pump cock, fuel cock and air cock](pictures/cocks.jpg)

![The nose with the radiator shutters](pictures/nose.jpg)

![The hand pump and the starting crank](pictures/pump.jpg)

![The windscreen from the pilot's seat](pictures/windscreen.jpg)

![The wheels stand on the ground](pictures/wheels.jpg)

![The floor with the pedals](pictures/pedals.jpg)

![Throttle, mixture and radiator levers](pictures/throttle.jpg)

![The pilot's scarf in flight](pictures/scarf.jpg)

All pictures are renders of the mod's own model, not taken in DCS.

## You need
- DCS World on Windows. The aircraft needs no extra module, and the Caucasus map comes with DCS.
- About 360 MB of disk space.

## Install
1. Close DCS.
2. Download `SPAD-XIII_0.2.40.zip` from the [latest release](../../releases/latest) and unpack it.
3. Copy the folder `SPAD-XIII` into `Saved Games\DCS\Mods\aircraft` in your Windows user folder. Make the folders `Mods` and `aircraft` if they are not there. If you have an older version, delete its `SPAD-XIII` folder first.
4. Check that this file exists: `Saved Games\DCS\Mods\aircraft\SPAD-XIII\entry.lua`.
5. Start DCS. The missions are under Instant Action, SPAD XIII, Caucasus.

If DCS lists the aircraft but it can't be flown, Windows may have blocked the flight model: right-click `SPAD-XIII\bin\SpadXIIIFM.dll`, choose Properties and tick Unblock.

To remove the mod, close DCS and delete the folder `Mods\aircraft\SPAD-XIII`.

## Controls
The usual single-engine controls of DCS. In the cockpit, the mouse works the throttle, mixture, radiator shutters, magneto switch, fuel and air cocks, hand pump, starting crank and the crank handles of the guns. Left click turns a cock one way, right click turns it back. Keys for the SPAD's own controls are under Controls, "SPAD XIII cockpit".

**If a gun jams:** both guns stop, because DCS fires them with one command. Click the back of the jammed gun to work its crank handle, sometimes twice.

## Options
Under Options, Special, SPAD XIII:
- **French cockpit:** off means English labels, hints and messages.
- **Gun jams:** uncheck it if the guns should never jam.

## Starting the engine
**Easy:** the normal DCS engine start key does everything.

**By hand:**
1. Magneto switch on, mixture rich, throttle nearly closed.
2. Fuel cock to MAIN, the main tank.
3. Air cock to HAND, and open the hand pump cock on the left.
4. Hold the hand pump, the black ring under the right side of the panel, until the air pressure gauge shows about 100.
5. Click the starting crank, right below it.
6. When the engine runs, turn the air cock to ENGINE and close the hand pump cock.

The wing tank (WING TANK) needs no pressure and lasts about 20 minutes. Use it if the pressure fails. If a start can't work, a short line on the screen should say why. With the French cockpit, MAIN is OUVERT, WING TANK is NOURRICE, HAND is A MAIN and ENGINE is MOTEUR.

## Take-off
Open the throttle fully within about four seconds. Push the stick a little forward from about 45 km/h, and keep the nose straight with small pedal movements. It lifts off at about 110 to 130 km/h.

## Known limits
- Only a few test flights so far, the last ones in version 0.2.36. The fuel system, the start by hand and the gun jams have only been tested outside DCS. On landing, keep the wings level: a wingtip touched the ground in one of them.
- How often the guns jam is a guess, and overheating does no lasting damage. Some parts outside are still simple, and there is little wear.
- The engine sound is made by computer. VR is only lightly tested.
- For testing, the mod writes `Saved Games\DCS\Logs\Spad13_flight.csv`. It stays on your PC.

## Tell us
Open an issue on this page. Say what you did and what you saw, and add a screenshot if you can. If DCS crashed, add `Saved Games\DCS\Logs\dcs.log`. Look through it first, because it can hold your Windows user name.

## Terms and credits
Free to use, change and share, not to sell: see [LICENSE-RELEASE.md](LICENSE-RELEASE.md). Made with the help of AI tools. The flight model was built with an interface header from IGServal's [Basic EFM Template](https://github.com/IGServal/DCS-Basic-EFM-Template), MIT license: see [THIRD_PARTY.txt](THIRD_PARTY.txt).
