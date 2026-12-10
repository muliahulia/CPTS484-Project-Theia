# CPTS484-Project-THEIA

Project THEIA is an accessible indoor navigation application designed to help blind, low vision, and deafblind individuals move safely and independently through indoor spaces. This project is developed by Team The Stakeholders for the CPTS 484 course at Washington State University (WSU).

## Team Members
- Julia Smith (Team Liaison)
- Vijay Deva
- Aryan Puthran

## Project Overview
THEIA guides users from exterior building entrances to interior rooms across connected buildings. Rather than relying solely on screen readability or spoken audio, the interface combines voice commands, real-time spoken turn cues, audio chimes, directional haptic feedback, and high-contrast visuals.

For Phase II, THEIA is delivered as an interactive, client-side web prototype hosted on GitHub Pages. The prototype models Floors 1 and 2 of WSU's Schweitzer Engineering Hall, implements all 19 specified prototype features (`PF-1` through `PF-19`), and includes a built-in Environment and Sensor Simulator for end to end testing without physical beacons or backend servers.

## Core Features
- **Wayfinding and Route Selection:** Voice search, typed search, frequent destination cards, building entrance transitions, and comparison between stair-free Comfortable routes (using elevators and excluding escalators) and Shortest routes.
- **Precise Indoor Turn Navigation:** Live directional arrow, distance readouts in feet or meters, 2-meter advance corner warnings, missed-corner stop alerts, multi-floor map view, Repeat Instruction, Where Am I?, optional step calibration, and one-tap Return to Start.
- **Hazards, Crowds, and Dynamic Rerouting:** Floor-level obstacle alerts (with overhead hazard notices), hallway closure detours, high crowd density rerouting, Campus ID badge door warnings, and user-reported temporary hazard pins.
- **Automated Emergency Response:** Two-phase fall detection (filtering out hard bumps) with a 10-second cancellation countdown and voice cancel, SOS dispatch logging with indoor coordinates and accessibility profile, signal-loss stop alerts, and fire alarm elevator-free evacuation routing.
- **Multi-Sensory Accessibility:** Low-vision support with `7:1+` Maximum Contrast mode and up to `200%` text scaling, Deafblind Haptic Mode with vibration pattern previews, automatic quiet-zone muting, and a quick-mute gesture.
- **Caretaker Portal and Schedule Integration:** PIN-protected Caretaker Portal (default PIN `1234`) for emergency contact management, priority ordering, arrival check-ins, and user-approval safeguards, alongside a Schedule tab with proactive 5-minute class prompts and cached offline building maps.

## Prototype and Controls
The web prototype runs directly in modern desktop and mobile browsers via GitHub Pages, saving user preferences and settings in browser local storage.
- **Navigation Tabs:** `Navigate`, `Schedule`, `Haptics`, and `Settings`, paired with a live haptic indicator and voice caption dock.
- **Environment and Sensor Simulator:** Test walking steps, 3-foot obstacles, hallway closures, high crowd density, signal drops, fire alarms, class prompts, hard bumps, falls, and three one-click scenario presets (`Closure Reroute`, `Obstacle & Hazard`, and `Multi-Event Crisis`).
- **Keyboard Shortcuts:** `R` (repeat instruction), `L` (announce current location), `M` (mute/unmute audio), `W` (walk forward 10 ft / 3 m), `H` (report temporary hazard), and `Esc` (close overlay or step back).

## Repository Structure
- `Phase I`: Initial submission documents, including the preliminary WRS document, recorded scenario presentation, conceptual prototype mockups, and preliminary user manual.
- `Phase II`: Final submission deliverables, including the updated WRS with KAOS models, IDEF0 Process Specification, Vision and Scope Document, updatd Project Plan, updated User Manual, AI Usage Report, Demo Presentation slides, and the functioning client-side web prototype.