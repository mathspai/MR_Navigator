# AR/VR Campus Navigator

Quest 3 MR indoor navigation prototype built with Unity. The project focuses on placing persistent spatial anchors in a real room, selecting a saved point, and drawing a navigation line from the user to the selected destination.

## Environment

- Unity 6 LTS, tested with `6000.0.67f1`
- Android build target
- Meta Quest 3 or Quest 3S
- Meta XR SDK, OpenXR, AR Foundation, MR Utility Kit, AI Navigation

## Main Scenes

- `Assets/Scenes/SpatialAnchorMVP.unity`
  - Main MVP scene for Quest 3 spatial-anchor navigation.
- `Assets/Scenes/Quest3_APK_TestScene.unity`
  - APK test scene for Quest 3 build verification.
- `Assets/Scenes/SampleScene.unity`
  - Original integration scene kept for project-level testing.

## Features

- Quest 3 mixed-reality passthrough setup.
- Spatial anchor placement for navigation points.
- Saved anchor metadata stored locally on the headset.
- Automatic loading and localization of saved anchors on startup.
- Anchor marker creation in the scene.
- Preset destination names such as Entrance, Exit, Bedroom, Kitchen, Office, and more.
- Anchor selection panel.
- Start navigation to the selected anchor.
- Clear saved anchors from the local anchor store.
- Real-time navigation line from the user camera to the selected destination.
- NavMesh path support when a valid NavMesh path is available.
- Straight-line fallback when NavMesh or scene route data is unavailable.
- MRUK room and door-frame assisted routing support.
- Left-hand index pinch to show or hide the navigation menu.
- Quest 3 build helper scripts for APK test scenes and project setup.
- Hand interaction UI helpers for Quest-style world-space UI.

## Before Running on Quest 3

Before testing navigation, use the Quest 3 system room setup to scan the physical space first.

1. Put on the Quest 3.
2. Open the Quest room or boundary setup flow.
3. Scan the room, walls, floor, and important openings such as doors.
4. Make sure the room mesh / scene data is saved successfully.
5. Then launch this app and test anchor placement and navigation.

This step is important. MRUK room data, door-frame routing, floor height detection, and stable spatial anchors all depend on a good Quest 3 space scan.

## Basic Run Flow

1. Open the project in Unity.
2. Switch the build target to Android.
3. Open `Assets/Scenes/SpatialAnchorMVP.unity`.
4. Connect the Quest 3 with developer mode enabled.
5. Build and run to the headset.
6. In the headset, pinch with the left index finger to show or hide the menu.
7. Choose a point name if needed.
8. Place an anchor at the current target location.
9. Select a saved anchor.
10. Press start navigation to draw the route line.

## Notes

- Spatial anchors save destination points; they do not automatically understand every wall or obstacle.
- Wall-aware navigation depends on MRUK / Scene API data and NavMesh availability.
- If scene route data is not ready, the app falls back to a direct line so the MVP can still be tested.
- The project suppresses app-level boundary visibility where supported, but it cannot disable the Quest system Guardian itself.
- AI handoff files, work logs, local Unity cache folders, build outputs, and download caches are intentionally ignored by Git.
