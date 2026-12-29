# Starship / Starbase

[Open the interactive 3D simulation](https://yegorcherov.github.io/Starship/)

Explore Starbase, follow the flight timeline, and switch between camera views. Drag to orbit, right-drag to pan, and scroll to zoom. Press **Space** to play or pause.

Choose **Lunar Starship** or **Mars Starship** to follow one mission from the Starbase countdown to touchdown. Watch the tanker launch in the second camera, catch up from its lower orbit, approach from below and connect side by side. **Resupply** compresses the later launches; the numbered controls select a particular tanker pass. Choose **Trajectory** for the map and **Mission** to return to the vehicle at the same time. Direct links: `#moon`, `#mars`, `#moon-tanker`, `#mars-match`, `#moon-landing`, `#mars-landing`.

These are guided concepts with time compression. The recipient raises its orbit to 400 km. Its parking maneuvers use idealized impulses. Each tanker uses the ascent model, a launch window computed from Earth rotation, two finite burns and relative motion under gravity and thruster control. Each of the six lunar or eleven Mars deliveries debits the supply ship and preserves its return reserve. The departure and landing legs use planar patched conics, finite burns and damped gear contact. The illustrative launch cadence assumes coplanar parking orbits and ready stacks. Mars adds lift and drag in a rotating exponential atmosphere.

Both landers adapt [SpaceX Starship Crew by clarence365](https://sketchfab.com/3d-models/spacex-starship-crew-f8f06c984ce64490946d96f57f1ff56e) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) with remapped materials, new landing hardware and propulsion. Orbital imagery: [NASA SVS CGI Moon Kit](https://science.nasa.gov/svs/cgi-moon-kit/) and [NASA Mars 3D model](https://science.nasa.gov/resource/planet-mars-3d-model/).

Choose **Flight 4** to follow both stages onto the water, or **Flight 16** for the two tower catches. Select **Glide** to watch the ship approach, flip and brake. The water landing replays use a simulated Gulf recovery zone within sight of Starbase. The mission facts describe the original destinations.

Turn on the **speaker** to hear original SpaceX flight highlights. Open **Mission facts (I) â†’ Webcast highlights** to jump to a clip. Adjust the webcast volume separately in **Scene settings**. The clips work offline and follow the timeline when you pause, seek or change speed.

The 122 selections cover Starhopper, seven SN prototypes and Flights 1â€“16. They use SpaceX flight footage from the [SpaceX archive](https://www.spacex.com/content), [SN8](https://archive.org/details/Starship-SN8-High-Altitude-Flight-Test) and [SN9](https://archive.org/details/starship-sn-9-high-altitude-flight-test) webcast archives, and SpaceX footage carried by Space.com for [SN10](https://www.space.com/spacex-starship-sn10-test-launch-landing-explosion), [SN11](https://www.space.com/spacex-starship-sn11-rocket-launch-2nd-attempt), [SN15](https://www.space.com/spacex-starship-sn15-launch-landing-success), [Flight 12](https://www.space.com/space-exploration/launches-spacecraft/spacex-starship-v3-megarocket-first-test-flight) and [Flight 16](https://www.space.com/space-exploration/launches-spacecraft/spacex-starship-flight-16-ship-landing-holy-grail-of-rocketry-success). Each recording keeps its original pauses. The scene follows the recording while it plays, with simulated effects muted until the clip ends.

Press **G** or choose **Explore Earth** in the camera menu. Keys **1â€“7** jump between Earth, daybreak, polar lights, the Gulf Coast, cloud tops, dunes and the highlands. Drag to look, scroll to change altitude and move the Sun slider to relight the landscape. **P** hides the controls. **Esc** returns to flight.

[![Starbase simulation preview](Starbase-Preview.jpg)](https://yegorcherov.github.io/Starship/)

For offline use, save [Starbase.html](https://yegorcherov.github.io/Starship/Starbase.html) and open it in a browser with WebGL 2. This standalone edition includes the models, scripts, credits and all 122 webcast clips.

The hosted edition uses `index.html` and `assets/`. It loads compressed models in parallel and requests recordings only when sound is enabled. Workers prepare geometry, textures, geography and flight predictions. The renderer compiles upcoming camera views in small batches during playback. Serve the repository over HTTP to run this edition locally.

GitHub Pages publishes the root of `main` automatically.
