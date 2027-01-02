# SPAD XIII for DCS World

A free SPAD S.XIII C.1 fighter of 1918 for DCS World, by PaleRider37 Studios: outside model, clickable cockpit, own flight model, pilot's manual, kneeboard, seven paint schemes and three Instant Action test missions. Early test version.

**Version 0.2.45 was flown in DCS on 2 January 2027**, in VR, by one pilot on one PC: take-off, a circuit, a landing, a wing strike and a crash. The download holds the same mod files that were flown. More testers are welcome.

## New since 0.2.40
- **Trees and buildings stop you:** a hard hit breaks the wing on that side. A hit at flying speed or a hard crash wrecks the aircraft.
- **Battle damage:** wings, wing tips, ailerons, tail surfaces and wheels can be shot off, and a badly hit engine stops and burns.
- **Engine care:** watch the water temperature and work the radiator shutters. An engine that boils dry seizes. A checkbox turns this off.
- **Handling:** speed, climb and engine power now follow a US Army flight test of 1921. The aircraft pulls less to one side.
- **Cockpit:** a working slip indicator, a speed card, a reworked engine and floor, and a compass that no longer swaps east and west.
- **Controls window:** Right Ctrl + Enter shows where stick, pedals and engine levers stand, also in VR.
- **Pilot's manual** (18 pages, PDF) and **kneeboard**, a cold start mission, and new menu pictures.

![The SPAD XIII from the front left](pictures/aircraft.jpg)

**THIS MATERIAL IS NOT MADE OR SUPPORTED BY TFC.** It is not affiliated with Eagle Dynamics.

![Cockpit from the pilot's seat, English labels](pictures/cockpit.jpg)

![In flight, seen from behind](pictures/flight.jpg)

![Two of the paint schemes](pictures/attack.jpg)

![The three cocks, the slip indicator and the right gun](pictures/guns_and_cocks.jpg)

![The starting crank and the right side of the cockpit](pictures/starter.jpg)

![The floor, seen from the seat](pictures/pedals.jpg)

![The nose with the radiator shutters](pictures/nose.jpg)

![Battle damage in three examples, and the wreck](pictures/damage.jpg)

All pictures are renders of the mod's own model, not taken in DCS.

## You need
- DCS World on Windows. The aircraft needs no extra module, and the Caucasus map comes with DCS.
- About 390 MB of disk space.

## Install
1. Close DCS.
2. Download `SPAD-XIII_0.2.45.zip` from the [latest release](../../releases/latest) and unpack it.
3. Copy the folder `SPAD-XIII` into `Saved Games\DCS\Mods\aircraft` in your Windows user folder. Make the folders `Mods` and `aircraft` if they are not there. If you have an older version, delete its `SPAD-XIII` folder first.
4. Check that this file exists: `Saved Games\DCS\Mods\aircraft\SPAD-XIII\entry.lua`.
5. Start DCS. The missions are under Instant Action, SPAD XIII, Caucasus.

If DCS lists the aircraft but it can't be flown, Windows may have blocked the flight model: right-click `SPAD-XIII\bin\SpadXIIIFM.dll`, choose Properties and tick Unblock.

To remove the mod, close DCS and delete the folder `Mods\aircraft\SPAD-XIII`.

## Controls
The pilot's manual is `SPAD-XIII\Doc\SPAD_XIII_Manual.pdf`. Its last page is a quick card for printing.

The usual single-engine controls of DCS. In the cockpit, the mouse works the throttle, mixture, radiator shutters, magneto switch, fuel and air cocks, hand pump, starting crank and the crank handles of the guns. Left click turns a cock one way, right click turns it back. Keys for the SPAD's own controls are under Controls, "SPAD XIII cockpit".

- **Kneeboard:** Right Shift + K.
- **Controls window:** Right Ctrl + Enter.

**If a gun jams:** both guns stop, because DCS fires them with one command. Click the back of the jammed gun to work its crank handle, sometimes twice.

## Options
Under Options, Special, SPAD XIII:
- **French cockpit:** off means English labels, hints and messages.
- **Gun jams:** uncheck it if the guns should never jam.
- **Engine damage:** uncheck it if heat and lost water should not hurt the engine.
- **Slip indicator:** uncheck it to take the instrument out. The real "Smith IV" has none today.

## Starting the engine
**Easy:** the normal DCS engine start key does everything.

**By hand:**
1. Magneto switch on, mixture rich, throttle nearly closed.
2. Fuel cock to MAIN, the main tank.
3. Air cock to HAND, and open the hand pump cock on the left.
4. Hold the hand pump, under the right side of the panel, until the air pressure gauge shows about 100.
5. Click the starting crank, below the panel on the right.
6. When the engine runs, turn the air cock to ENGINE and close the hand pump cock.

The wing tank (WING TANK) needs no pressure and lasts about 20 minutes. Use it if the pressure fails. If a start can't work, a short line on the screen should say why. With the French cockpit, MAIN is OUVERT, WING TANK is NOURRICE, HAND is A MAIN and ENGINE is MOTEUR.

## Take-off and landing
Open the throttle fully within about four seconds. Push the stick a little forward from about 45 km/h, and keep the nose straight with small pedal movements. The card in the cockpit gives the speeds: take-off 105 to 130 km/h, approach 120 to 130, landing 95 to 100. Keep the wings level after landing: the wheels stand close together, and a wingtip can touch the ground.

## Known limits
- Only a few test flights so far. The start by hand, the wing tank, the gun jams, damage from bullets and the engine heat were tested with our own test programs, but nobody has confirmed them in a DCS flight yet.
- How fast the engine overheats, how often the guns jam and how many hits a part takes are guesses. Falling parts and the wreck always wear the "Smith IV" paint.
- The gap between the wings is 46 mm too big. Some parts outside are still simple.
- No brakes, flaps, radio, lights or trim: the real aircraft had none.
- The engine sound is made by computer.
- The manual and the kneeboard still say 0.2.44.
- For testing, the mod writes `Saved Games\DCS\Logs\Spad13_flight.csv`. It stays on your PC.

## Tell us
Open an issue on this page. Say what you did and what you saw, and add a screenshot if you can. If DCS crashed, add `Saved Games\DCS\Logs\dcs.log`. Look through it first, because it can hold your Windows user name.

## If you enjoy it
This mod is free. If you like it, please consider a gift to St. Jude Children's Research Hospital: https://www.stjude.org/donate
This mod is not affiliated with or endorsed by St. Jude.

## Terms and credits
Free to use, change and share, not to sell: see [LICENSE-RELEASE.md](LICENSE-RELEASE.md). Made with the help of AI tools. The flight model was built with an interface header from IGServal's [Basic EFM Template](https://github.com/IGServal/DCS-Basic-EFM-Template), MIT license: see [THIRD_PARTY.txt](THIRD_PARTY.txt).
