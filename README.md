# Starship / Starbase

[Open the interactive 3D simulation](https://yegorcherov.github.io/Starship/)

Explore Starbase, follow the flight timeline, and switch between camera views. Drag to orbit, right-drag to pan, and scroll to zoom. Press **Space** to play or pause.

Choose **Flight 4** to follow both stages onto the water, or **Flight 16** for the two tower catches. Select **Glide** to watch the ship approach, flip and brake. The water landing replays use a simulated Gulf recovery zone within sight of Starbase. The mission facts describe the original destinations.

Turn on the **speaker** to hear original SpaceX flight highlights. Open **Mission facts (I) → Webcast highlights** to jump to a clip. Adjust the webcast volume separately in **Scene settings**. The clips work offline and follow the timeline when you pause, seek or change speed.

The 122 selections cover Starhopper, seven SN prototypes and Flights 1–16. They use SpaceX flight footage from the [SpaceX archive](https://www.spacex.com/content), [SN8](https://archive.org/details/Starship-SN8-High-Altitude-Flight-Test) and [SN9](https://archive.org/details/starship-sn-9-high-altitude-flight-test) webcast archives, and SpaceX footage carried by Space.com for [SN10](https://www.space.com/spacex-starship-sn10-test-launch-landing-explosion), [SN11](https://www.space.com/spacex-starship-sn11-rocket-launch-2nd-attempt), [SN15](https://www.space.com/spacex-starship-sn15-launch-landing-success), [Flight 12](https://www.space.com/space-exploration/launches-spacecraft/spacex-starship-v3-megarocket-first-test-flight) and [Flight 16](https://www.space.com/space-exploration/launches-spacecraft/spacex-starship-flight-16-ship-landing-holy-grail-of-rocketry-success). Each recording keeps its original pauses. The scene follows the recording while it plays, with simulated effects muted until the clip ends.

Press **G** or choose **Explore Earth** in the camera menu. Keys **1–7** jump between Earth, daybreak, polar lights, the Gulf Coast, cloud tops, dunes and the highlands. Drag to look, scroll to change altitude and move the Sun slider to relight the landscape. **P** hides the controls. **Esc** returns to flight.

[![Starbase simulation preview](Starbase-Preview.jpg)](https://yegorcherov.github.io/Starship/)

For offline use, save [Starbase.html](https://yegorcherov.github.io/Starship/Starbase.html) and open it in a browser with WebGL 2. This standalone edition includes the models, scripts, credits and all 122 webcast clips.

The hosted edition uses `index.html` and `assets/`. It loads compressed models in parallel and requests recordings only when sound is enabled. Workers prepare geometry, textures, geography and flight predictions. The renderer compiles upcoming camera views in small batches during playback. Serve the repository over HTTP to run this edition locally.

GitHub Pages publishes the root of `main` automatically.
