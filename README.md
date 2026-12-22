# CP0 apps by Tech Nomad Software

Free games for the [M5Stack CardputerZero](https://docs.m5stack.com/en/CardputerZero).
By Tech Nomad Ted, [TheTechNomad.com](https://TheTechNomad.com).

Every game uses the CardputerZero's built-in BMI270 motion sensor: you tilt the device to play
the three tilt games, and shake it to roll in Mystic Dice Games. They are freeware: free to download and play, all rights reserved. See [LICENSE](LICENSE).

| Game | Version | Download |
|---|---|---|
| [Astro Tilt](#astro-tilt) | 0.1.2 | [astro-tilt_0.1.2-1_arm64.deb](astro-tilt/astro-tilt_0.1.2-1_arm64.deb) |
| [Tilt Rider](#tilt-rider) | 0.2.1 | [tilt-rider_0.2.1-1_arm64.deb](tilt-rider/tilt-rider_0.2.1-1_arm64.deb) |
| [Marble Drop](#marble-drop) | 0.1.1 | [marble-drop_0.1.1-1_arm64.deb](marble-drop/marble-drop_0.1.1-1_arm64.deb) |
| [Mystic Dice Games](#mystic-dice-games) | 0.1.0 | [mystic-dice_0.1.0-1_arm64.deb](mystic-dice/mystic-dice_0.1.0-1_arm64.deb) |

## Install

On the CardputerZero (from its terminal or over SSH):

1. Install the requirements, if you don't have them yet:

       sudo apt update
       sudo apt install python3 python3-pygame python3-numpy

2. Download the game's .deb. For example, for Astro Tilt:

       wget https://github.com/TechNomadSoftware/CP0/raw/main/astro-tilt/astro-tilt_0.1.2-1_arm64.deb

3. Install it:

       sudo apt install ./astro-tilt_0.1.2-1_arm64.deb

   (`sudo dpkg -i astro-tilt_0.1.2-1_arm64.deb` works too.)

4. Open the game from the CardputerZero launcher. You can also run `astro-tilt`, `tilt-rider`,
   `marble-drop` or `mystic-dice` from a terminal.

To update, install the newer .deb the same way. To remove a game: `sudo apt remove astro-tilt`
(or `tilt-rider`, `marble-drop`, `mystic-dice`).

Settings, tilt setup and best scores are kept in `~/.config/<game name>/`.

### First run: tilt setup (tilt games)

How the motion sensor sits on the board decides which way its axes point, so the first time you
play, each tilt game asks you to hold the device level, tilt it right, then tip the top away. It
remembers the answer. You can run it again any time from the menu (Tilt setup). In every game,
however you hold the device when play starts counts as "level", and **R** sets level again.

No motion sensor, or rather use keys? Each game's Settings lets you switch to the arrow keys
(Fn + F X Z C, or plain F X Z C).

Common keys in all three tilt games: **Esc** pauses, **Fn+H** shows help, **hold Esc** exits.

## Astro Tilt

A 3D space-rock shooter. Fly through a field of space rocks and blast them apart.

| | |
|---|---|
| ![Astro Tilt title](astro-tilt/screenshots/lcd_0_title.png) | ![Astro Tilt play](astro-tilt/screenshots/lcd_1_play.png) |
| ![Astro Tilt rocket](astro-tilt/screenshots/lcd_2_rocket.png) | ![Astro Tilt blast](astro-tilt/screenshots/lcd_3_blast.png) |

**Controls**

- **Tilt** right or left to turn. Tip the top away from you to dive, toward you to climb.
- **SPACE** fires lasers (hold to keep firing). Big rocks break into medium ones, medium into
  small, and smaller rocks are worth more.
- **OK / Enter** fires a homing rocket at the rock in the yellow brackets. Its blast clears every
  rock nearby.
- **Hold B** to boost.

**Tips**

- An orange arrow by the crosshair points at a rock on course to hit you. It turns flashing red
  when the hit is close. **NEAR** at the top right counts the rocks close by.
- Your shield recharges after 4 seconds with no hits. You have 3 ships.
- Space wraps around, and the scope at the bottom right shows rocks above (orange) and below (blue).
- Settings has Tilt sensitivity, Turn speed and Climb/dive speed.

## Tilt Rider

A 3D motorbike racer with three bike classes. Race seven riders, or race the ghost of your best lap.

| | |
|---|---|
| ![Tilt Rider title](tilt-rider/screenshots/lcd_0_title.png) | ![Tilt Rider race](tilt-rider/screenshots/lcd_2_race.png) |
| ![Tilt Rider city traffic](tilt-rider/screenshots/lcd_8_city.png) | ![Tilt Rider dirt jump](tilt-rider/screenshots/lcd_9_dirt_jump.png) |
| ![Tilt Rider nitro](tilt-rider/screenshots/lcd_3_nitro.png) | ![Tilt Rider time trial](tilt-rider/screenshots/lcd_4_time_trial.png) |

**Bike classes** (pick on Bike in the menu)

- **50cc Moped** (Easy, 60 km/h): city streets with cars, vans and buses in the traffic, and old
  ladies and dogs crossing. Hit a car fast and you crash; hit a lady or a dog and they jump clear,
  but you lose a lot of speed.
- **MX Dirt Bike** (Medium, 110 km/h): a dirt track with tabletop jumps. In the air, tip it further
  away to drop the nose or ease back to lift it, and land lined up with the ground for a PERFECT.
  Nose first or on the back wheel is a crash.
- **Supersport** (Hard, 200 km/h): the fast Seaside and Canyon roads.

**Controls**

- **Tilt** left or right to steer and lean.
- **Tip the top away** from you for gas, **toward you** to brake. Hold it level to coast.
- **Hold SPACE** for nitro, a burst past top speed until the blue bar runs out.

**Modes and tracks**

- **Race**: 7 riders, 1 to 5 laps. The bike class sets how fast they are.
- **Time trial**: ride alone against the see-through ghost of your best lap.
- Four tracks: City (50cc), Dirt (MX), Seaside and Canyon (Supersport).

**Tips**

- Going off the road slows you down, and hitting a tree, sign, cactus or rock at speed is a crash.
- The bars at the bottom right show your throttle and steering, handy for setting sensitivity.
- Settings has separate Steer and Gas/brake sensitivity, and Gas with: Auto keeps you on the gas.

## Marble Drop

A 3D tilt marble run. Tip the board to roll a marble down floating tracks to the goal.

| | |
|---|---|
| ![Marble Drop title](marble-drop/screenshots/lcd_0_title.png) | ![Marble Drop courses](marble-drop/screenshots/lcd_1_courses.png) |
| ![Marble Drop Zigzag Rails](marble-drop/screenshots/lcd_3_zigzag.png) | ![Marble Drop Leap of Faith](marble-drop/screenshots/lcd_4_leap.png) |

**Controls**

- **Tilt** right or left to roll the marble that way. Tip the top away from you to roll forward
  faster, toward you to slow down or back up.
- **ENTER** starts each course: however you hold the device then is "level", then a quick 3-2-1.
- **SPACE** jumps over small gaps.
- **ENTER** or **Esc** pauses.

**Courses and tiles**

- Six courses: First Roll, Zigzag Rails, Leap of Faith, Ice Ridge, Pothole Field and The Needle.
- Orange arrows boost you, pink pads launch you into the air, pale blue ice is slippery, low
  walls bounce you back, teal and white rows are checkpoints, and black and white checks are
  the goal.
- Fall off and you restart from the last checkpoint, with the clock still running.
- Collect the green gems and beat the target times for 2 and 3 stars.

**Tips**

- The bubble level at the bottom right shows your tilt. It turns red with BACK above it when
  you are tipping backwards.
- Settings has separate Left/right and Forward/back sensitivity, and **Try the tilt** lets you
  test them with a marble in a dish.

## Mystic Dice Games

Shake the CardputerZero to roll. The dice tumble and rattle while you shake and land when you
stop. Or just press SPACE.

| | |
|---|---|
| ![Mystic Dice home](mystic-dice/screenshots/lcd_0_home.png) | ![Mystic Dice fortune ball](mystic-dice/screenshots/lcd_1_fortune.png) |
| ![Mystic Dice dice tray](mystic-dice/screenshots/lcd_2_tray.png) | ![Mystic Dice Farkle](mystic-dice/screenshots/lcd_7_farkle.png) |

**What's in it**

- **Fortune ball**: ask a yes/no question and shake the glowing orb.
- **Dice tray**: any mix of d4, d6, d8, d10, d12, d20, d% and a custom die (2 to 1000 sides), a
  +/- modifier, and advantage/disadvantage. The last 200 rolls are kept in a history.
- **Number picker**: random numbers from your own Min to Max, one or up to 20, with or without
  repeats, also with a history.
- **Coin & d20**: flip a coin, roll a d20, or pick who goes first.
- **Life counter**: 2 to 4 players starting at 20, 25, 30 or 40, for trading card games.
- **Dice games** against bots (Easy, Normal, Hard) or friends passing it around: Farkle, Yacht,
  Pig and Liar's dice.

**Controls**

- **Shake** the device, or press **SPACE** or **4**, to roll on any rolling screen.
- Number keys **4 to 8** run the actions labelled at the bottom of each screen.
- **Fn+H** shows help and the rules of each game. **Hold Esc** exits.

**Tips**

- Settings > Shake strength (1 gentle to 10 hard) and Shake time (0.1 to 2 seconds) set how hard
  and how long you shake before it rolls. **Test the shake** shows both live. Shake to roll can
  also be turned off.

## License

Freeware. Copyright (c) 2026 Tech Nomad Ted, Tech Nomad Software. All rights reserved.
You may download, install and play these games for free. You may not copy, modify,
redistribute or sell them. See [LICENSE](LICENSE) for the full terms.
