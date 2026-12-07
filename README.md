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

Open `index.html` in a modern desktop browser (Chrome, Edge or Firefox). No install or build step is needed.

> An internet connection is required the first time it loads, because the 3D engine (three.js r128) comes from a CDN.

### 1. Pick a mission

Start with **Flight School**, the guided tutorial. Each mission card shows a preview of its map.

![Mission board](screenshots/01-missions.png)

### 2. Build in the hangar

Snap parts together on a 3D grid: fuselage, wing panels, solar skin, batteries, motors, avionics and payloads. The engineering check tells you whether the design flies, has enough battery to last the night and survives gust loads.

![Hangar with the engineering check](screenshots/02-hangar.png)

The **Library** has 8 proven templates to start from, and 8 slots to save your own designs.

![Design library](screenshots/03-library.png)

### 3. Read the weather at the airfield

Choose a launch hour from the forecast, watch the wind mast, release a weather balloon to measure the real winds aloft, then make the GO / NO-GO call. Launch by runway dolly, ground crew, winch or balloon drop.

![Airfield with a weather balloon going up](screenshots/04-airfield.png)

![Lift-off from the runway dolly](screenshots/05-launch.png)

### 4. Fly from the ground station

The vehicle climbs to the stratosphere. From the **ground station** you plan waypoints, set the altitude band, manage energy and payload, and send commands over a radio or satellite link.

![Ground control station](screenshots/07-ground-station.png)

### 5. Bring it home

When you are done, return to base. The vehicle waits above the weather if needed, flies the approach and lands on the runway. Then you get the mission debrief.

### Missions

| Mission | Theme |
|---|---|
| Flight School | Guided tutorial |
| First Light | Your first stratospheric flight |
| Island Connect | Connectivity for remote islands |
| Wildfire Watch | Fire detection with thermal imaging |
| Dark Fleet | Maritime surveillance |
| Flood Response | Disaster-zone communications |
| Northern Winter | Short days and long nights at high latitude |
| Sandbox Skies | Free play |

### Alerts and auto slow-down

Long missions run with time warp. When a warning or caution starts, time drops to real time and a card explains:

- what happened
- what to do, with a **Show me** button that points at each control
- why it happens

You choose which alerts do this on the airfield before launch, or in flight with the **⚑** button.

![An alert card after time slowed down](screenshots/08-alert.png)

The **Academy** tab has a full guide to responding to alerts.

![Academy alert guide](screenshots/09-academy.png)

### Controls

| Key | Action |
|---|---|
| `Space` | Pause |
| `]` / `[` | Faster / slower time |
| `1` `2` `3` | Chase, high-orbit and free cameras |
| `G` / `V` | Ground station / outside view |
| `Esc` | Menu |

## What is simulated

The physics is simplified but follows the real design drivers:

- **Atmosphere:** International Standard Atmosphere density and temperature with altitude.
- **Aerodynamics:** lift, induced and parasitic drag, stall speed rising with altitude and bank, bank-to-turn flight.
- **Energy:** solar geometry by latitude, day of year and hour; solar cell efficiency; battery state of charge; night survival by gliding down to spend stored height.
- **Structure:** wing bending at each joint, gust load factors and the structural limit in g.
- **Weather:** surface wind, gusts, convective storms, the jet stream and winds aloft.
- **Guidance:** waypoint routes, orbit holds with wind-corrected crab angle, and an altitude band.
- **Operations:** line-of-sight or satellite command links and an operating-area boundary.
- **Launch:** real-time dolly, crew, winch and balloon-drop launches, with momentum carried into flight.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole game in one file: HTML, CSS and JavaScript |
| `README.md` | This file |
| `screenshots/` | Images used in this README |

Progress (stars), save slots and alert settings are stored in your browser's local storage. They stay on this computer and this browser only.
