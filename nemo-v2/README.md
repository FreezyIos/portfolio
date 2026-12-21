[← Selected work](../)

<p><sub>GAMEPLAY PROTOTYPE · UNREAL ENGINE 5 · WINDOWS</sub></p>

# NEMO v2

A Windows prototype about a robot exploring the ocean floor at Point Nemo, locating signals with a hydrophone, and reviewing the expedition archive at a surface station.

[Development history](#development-history) · [Implemented functionality](#implemented-functionality) · [Design](#design) · [Technology stack](#technology-stack)

<img src="images/mir-wreck.webp" alt="NEMO-01 among fish and aquatic plants near the wreck of Mir" width="100%">

<sub>NEMO-01 at the wreck of Mir · in-engine capture.</sub>

---

## Development history

The prototype began with an expedition route from orbit to the surface station and down to the wreck. Later development focused the playable build around what the player does on a dive: navigate the robot, use the hydrophone to find signals, and return to the station to review recordings.

## Implemented functionality

- **Robot movement.** Underwater navigation makes thrust, ballast, and the remaining energy part of the player’s decisions.
- **Signal exploration.** The hydrophone helps the player identify a source and distinguish it from reflections.
- **Station and archive.** The station is a place to review recordings and continue the expedition.
- **Local play.** The prototype supports local save and continue, keyboard/mouse, and gamepad controls.

## Design

The expedition moves from an orbital opening to a warm surface sunset, then into a cooler underwater palette. The hydrophone lives in the gameplay HUD so that searching and navigation stay connected. The station console turns collected signals into records the player can revisit.

<p><a href="images/orbital-intro.webp"><img src="images/orbital-intro.webp" alt="NEMO orbital introduction" width="49%"></a> <a href="images/surface-station.webp"><img src="images/surface-station.webp" alt="NEMO surface station at sunset" width="49%"></a></p>

<sub>Environment · orbital introduction and surface station.</sub>

<p><a href="images/hydrophone.webp"><img src="images/hydrophone.webp" alt="NEMO hydrophone HUD underwater" width="49%"></a> <a href="images/station-console.webp"><img src="images/station-console.webp" alt="Station archive and expedition console" width="49%"></a></p>

<sub>Interface · hydrophone HUD and station console.</sub>

<a href="images/main-menu.webp"><img src="images/main-menu.webp" alt="NEMO v2 main menu" width="54%"></a>

<sub>Main menu · start or continue a local expedition.</sub>

## Technology stack

| Layer | Technologies | What they do |
| :--- | :--- | :--- |
| Engine and gameplay | **Unreal Engine 5.8, C++** | Robot control, simulation, exploration, and runtime logic. |
| Interface | **UMG, Slate** | Menus, HUD, and station interfaces. |
| World geometry | **Procedural Mesh Component** | Procedural meshes used in the prototype. |
| Target | **Windows, Direct3D 12** | The verified desktop build and graphics backend. |

<sub>All screenshots were captured in-engine.</sub>
