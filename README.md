# Stratos HAPS Program

A browser game about designing, launching and flying **High-Altitude Platform Stations (HAPS)**: solar-powered wings, airships and balloons that live in the stratosphere, about 20 km up, for days or weeks at a time.

You build a vehicle in the hangar, read the weather at the airfield, launch it, then fly it from a ground control station, the way real HAPS operators do. You get there by trial and error, not by reading a manual first.

## Why this game exists

This game takes its inspiration from **Kerbal Space Program**. KSP showed that a game could teach real orbital mechanics. Players learned it by building rockets, watching them fail and working out why. A generation of players came to understand delta-v, orbits and staging because the game made the physics *playable*, and many went on into aerospace because of it.

The stratosphere deserves the same treatment. HAPS sit between aircraft and satellites. They can:

- bring connectivity to remote islands and disaster zones
- watch for wildfires, floods and illegal fishing
- observe the Earth for weeks at a time

They do this on sunlight alone, without a rocket launch, and can be brought home and reused. That makes them one of the most promising tools for **sustainable Earth observation and communication**. They are also hard to get right. Every gram of battery has to be carried through the night, and fragile wings must survive the gusty lower atmosphere. The wind decides where you can go.

Stratos HAPS Program aims to inspire the **next generation of sustainable stratospheric flight**. It lets players discover these trade-offs for themselves: lift against mass, solar energy against the night, structure against turbulence, wind against airspeed. Then they can apply them to missions that matter.

## How to play

Open `index.html` in a modern desktop browser (Chrome, Edge or Firefox). No install or build step is needed.

> An internet connection is required the first time it loads, because the 3D engine (three.js r128) comes from a CDN.

1. **Missions:** pick a mission. Start with **Flight School**, the guided tutorial.
2. **Hangar:** snap parts together on a 3D grid: fuselage, wing panels, solar skin, batteries, motors, avionics and payloads. The engineering check tells you whether it flies, closes its energy budget through the night and survives gust loads. You can also open the **Library** to:
   - load one of 8 proven templates
   - save your own designs into 8 save slots
3. **Airfield:** choose a launch hour from the forecast. Check the wind mast, release a radiosonde, then make the GO / NO-GO call. Launch by runway dolly, ground crew, winch or balloon drop.
4. **Flight deck:** the vehicle climbs to the stratosphere. Use the **ground station** to plan waypoints, set the altitude band, manage energy and payload, and send commands over a realistic radio or satellite link.
5. **Return to base:** when you are done, bring it home. It holds above the weather if needed, flies the approach and lands on the runway. Then you see the mission debrief.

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

You choose which alerts do this on the airfield before launch, or in flight with the **⚑** button. The **Academy** tab has a full guide to responding to alerts.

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

Progress (stars), save slots and alert settings are stored in your browser's local storage. They stay on this computer and this browser only.
