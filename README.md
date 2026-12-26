# SPAD XIII for DCS World

A free SPAD S.XIII C.1 fighter of 1918 for DCS World, by PaleRider37 Studios: outside model, clickable cockpit, own flight model, five paint schemes and two Instant Action missions. Early test version.

**Testers wanted: version 0.2.27 has not been test flown yet.** An earlier version, 0.2.20, was flown in DCS and worked.

![The SPAD XIII from the front left](pictures/nose.jpg)

**THIS MATERIAL IS NOT MADE OR SUPPORTED BY TFC.** It is not affiliated with Eagle Dynamics.

![Cockpit from the pilot's seat](pictures/cockpit.jpg)

![Cockpit opening and windscreen](pictures/opening.jpg)

All pictures are renders of the mod's own model, not taken in DCS.

## You need
- DCS World on Windows. The aircraft needs no extra module, and the Caucasus map comes with DCS.
- About 300 MB of disk space.

## Install
1. Close DCS.
2. Download `SPAD-XIII_0.2.27.zip` from the [latest release](../../releases/latest) and unpack it.
3. Copy the folder `SPAD-XIII` into `Saved Games\DCS\Mods\aircraft` in your Windows user folder. Make the folders `Mods` and `aircraft` if they are not there. If you have an older version, delete its `SPAD-XIII` folder first.
4. Check that this file exists: `Saved Games\DCS\Mods\aircraft\SPAD-XIII\entry.lua`.
5. Start DCS. The missions are under Instant Action, SPAD XIII, Caucasus.

If DCS lists the aircraft but it can't be flown, Windows may have blocked the flight model: right-click `SPAD-XIII\bin\SpadXIIIFM.dll`, choose Properties and tick Unblock.

To remove the mod, close DCS and delete the folder `Mods\aircraft\SPAD-XIII`.

## Controls
The usual single-engine controls of DCS. In the cockpit, the mouse works the throttle, mixture, radiator shutters, magnetos and starter. Keys for the SPAD's own controls are under Controls, "SPAD XIII cockpit".

## Known limits
- The simpler models for long distances are new and have not been seen in the game.
- The cloth behind the pilot's head is too coarse, the struts bend near their feet, and some parts are still simple.
- The engine sound is made by computer. VR is not tested.
- For testing, the mod writes `Saved Games\DCS\Logs\Spad13_flight.csv`. It stays on your PC.

## Tell us
Open an issue on this page. Say what you did and what you saw, and add a screenshot if you can. If DCS crashed, add `Saved Games\DCS\Logs\dcs.log`. Look through it first, because it can hold your Windows user name.

## Terms and credits
Free to use, change and share, not to sell: see [LICENSE-RELEASE.md](LICENSE-RELEASE.md). Made with the help of AI tools. The flight model was built with an interface header from IGServal's [Basic EFM Template](https://github.com/IGServal/DCS-Basic-EFM-Template), MIT license: see [THIRD_PARTY.txt](THIRD_PARTY.txt).
