# Stratos HAPS Program

A browser game about designing, launching and flying **High-Altitude Platform Stations (HAPS)**: solar-powered wings, airships and balloons that live in the stratosphere, about 20 km up, for days or weeks at a time.

You build a vehicle in the hangar, read the weather at the airfield, launch it, then fly it from a ground control station, the way real HAPS operators do. You get there by trial and error, not by reading a manual first.

![A solar wing climbing out over the mission area](screenshots/06-flight.png)

## Why this game exists

The game takes its inspiration from **Kerbal Space Program**, which showed that a game can teach real physics by letting players build things, watch them fail and work out why. Stratos does the same for the stratosphere.

When people think about watching or connecting the Earth from above, they usually think of satellites. But a rocket launch isn't the only way up. A HAPS flies at around 20 km, above the weather and airliners. That height has some real advantages:

- **It stays put.** A satellite in low orbit passes overhead in minutes, so continuous coverage takes a whole constellation. A HAPS can circle over one region for weeks.
- **It is close.** At 20 km rather than 500 km or more, a small camera sees fine detail, and an ordinary phone can connect directly to a payload overhead.
- **It flies from a runway.** No rocket and no launch window. It can be sent where it's needed within days, for example over a fire or a flood.
- **It comes home.** It can be landed, repaired, given a new payload and flown again.

These vehicles are hard to get right. Every gram of battery has to be carried through the night, long thin wings have to survive the gusty air near the ground, and the wind decides where you can go. The game lets you discover those trade-offs yourself: lift against mass, sunlight against the night, structure against turbulence, wind against airspeed.

## How to play

Open `Stratos Haps Programme.html` in a modern browser (Chrome, Edge or Firefox) on a laptop, desktop or tablet. No install or build step is needed.

> An internet connection is required the first time it loads, because the 3D engine (three.js r128) comes from a CDN.

On a phone, the mission map and the Academy work, but building and flying need a bigger screen.

### 1. Pick a mission on the world map

Each mission is a pin on the world map, coloured by type. Click a pin to find its card in the gallery below, and click it again (or the card) to open the mission. Start with **Flight School**, the guided tutorial.

![Mission map and gallery](screenshots/01-missions.png)

### 2. Read the brief and build in the hangar

When a mission opens, the **mission brief** tells you what you will face, what kind of capability will help, and the expected conditions: daylight, winds, storms, weather fronts, how far the work area is from the field, and the budget. It names the kind of tool, not the exact part, so the design is still yours. Reopen it any time with **Brief**.

Then snap parts together on a 3D grid: fuselage, wing panels, envelopes and hulls, solar skin, batteries, motors, avionics and payloads. The engineering check tells you whether the design flies, has enough battery to last the night and survives gust loads.

![Hangar with the mission brief and the engineering check](screenshots/02-hangar.png)

Each mission opens with a recommended vehicle, and remembers what you build for it. The **Library** has 10 proven templates and 8 slots to save your own designs and move them between missions.

![Design library](screenshots/03-library.png)

### 3. Read the weather at the airfield

Choose a launch hour from the forecast, watch the wind mast, release a weather balloon (radiosonde) to measure the real winds aloft, then make the GO / NO-GO call. Launch by runway dolly, ground crew, winch or balloon drop.

![Airfield with a radiosonde going up](screenshots/04-airfield.png)

![Lift-off from the runway dolly](screenshots/05-launch.png)

### 4. Fly from the ground station

The vehicle climbs to the stratosphere. From the **ground station** you plan waypoints, set the altitude band, manage energy and payload, and send commands over a radio or satellite link. Edits are a draft until you send them and the vehicle acknowledges.

Wings and airships fly the route. A free balloon cannot fly or turn: it steers by changing height to ride the wind layer that drifts towards the target.

![Ground control station](screenshots/07-ground-station.png)

### 5. Respond to what happens

In the incident missions, calls for help arrive while you fly, each with a priority and a deadline. A card explains what is needed and offers to re-task the vehicle straight away. You cannot answer every call, so choose.

![A new incident during Typhoon Aftermath](screenshots/08-alert.png)

### 6. Bring it home

When you are done, return to base. The vehicle waits above the weather if needed, flies the approach and lands. You get a debrief and go back to the mission map.

### Missions and stars

| Mission | Theme |
|---|---|
| Flight School | Guided tutorial |
| First Light | Your first stratospheric flight |
| Island Connect | Connectivity for remote islands |
| Wildfire Watch | Fire detection over two regions |
| Dark Fleet | Maritime surveillance |
| Flood Response | Disaster-zone communications |
| Northern Winter | Short days and long nights at high latitude |
| Ridge Fire Rescue | Search and rescue, fires and emissions mapping at once |
| Typhoon Aftermath | Incident response after a storm |
| Quake Relief | Incident response after an earthquake |
| Sandbox Skies | Free play |

Flown well, each mission's recommended vehicle earns **1 or 2 stars**. **3 stars** needs a design suited to the job: more endurance, a bigger envelope, the right sensor or a second payload. The star bars were tuned by flying every mission with a test bot.

### Alerts and auto slow-down

Long missions run with time warp. When a warning or caution starts, time drops to real time and a card explains:

- what happened
- what to do, with a **Show me** button that points at each control
- why it happens

You choose which alerts do this on the airfield before launch, or in flight with the **⚑** button. Everything is also kept in the **Events & log** panel on the outside view.

The **Academy** tab explains the trade-offs and has a full guide to responding to alerts.

![Academy](screenshots/09-academy.png)

### Sound

The **Sound** menu has a volume control and three switches:

- **Interface clicks** for buttons, sliders and the hangar.
- **Alerts, uplinks and mission events.**
- **World sounds** heard from the outside camera: wind that grows with airspeed, propeller hum that follows motor power, and the launch release, cut-down and touchdown. Everything gets quieter with altitude, because the air at 20 km is about 14 times thinner. A balloon riding the wind is almost silent.

### Controls

| Key | Action |
|---|---|
| `Space` | Pause |
| `]` / `[` | Faster / slower time |
| `1` `2` `3` | Chase, high-orbit and free cameras |
| `4` | Payload camera (when a camera is fitted) |
| `T` | Trail: full, fading or off |
| `G` / `V` | Ground station / outside view |
| `Esc` | Menu |

## What is simulated

The physics is simplified but follows the real design drivers:

- **Atmosphere:** International Standard Atmosphere density and temperature with altitude.
- **Aerodynamics:** lift, induced and parasitic drag, stall speed rising with altitude and bank, bank-to-turn flight.
- **Buoyancy:** superpressure balloons and airships that rise because they are lighter than the air around them.
- **Energy:** solar geometry by latitude, day of year and hour; solar cell efficiency; battery state of charge; night survival by gliding down to spend stored height.
- **Structure:** wing bending at each joint, gust load factors and the structural limit in g.
- **Weather:** surface wind, gusts, convective storms, fronts, the jet stream and winds aloft.
- **Guidance:** waypoint routes, orbit holds with wind-corrected crab angle, an altitude band, and altitude steering for balloons.
- **Sensors:** mobile-network and Wi-Fi coverage, thermal IR, optical cameras, radar, AIS ship receivers and an emissions spectrometer, each with its own range and day/night limits.
- **Operations:** line-of-sight or satellite command links, uplink acknowledgement and an operating-area boundary.
- **Launch:** real-time dolly, crew, winch and balloon-drop launches, with momentum carried into flight.

## Files

| File | Purpose |
|---|---|
| `Stratos Haps Programme.html` | The whole game in one file: HTML, CSS and JavaScript |
| `README.md` | This file |
| `screenshots/` | Images used in this README |

Progress (stars), your designs, save slots and sound and alert settings are stored in your browser's local storage. They stay on this computer and this browser only.
