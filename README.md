# Brick Breaker — Data Persistence Project

A small Unity exercise that carries a player name into a brick-breaker game and preserves the best score between sessions.

## How to play

Enter your name in the menu and start a run. Move the paddle with the horizontal controls (left/right arrows or A/D). Press Space to launch the ball and break bricks. Press Space after game over to restart.

## Learning context and contribution

This project uses Unity Learn’s Brick Breaker starter for the Junior Programmer data persistence exercise. Unity provided the base brick-breaker game. I added the menu and [scene-flow logic](Assets/Scripts/MenuUIHandler.cs), and implemented [persistence](Assets/Scripts/MainManager.cs) for the name and record. A persistent manager carries the current name across scenes and stores the best player and score as JSON under Unity’s persistent data path.

## Open in Unity

Add the repository root to Unity Hub with **Unity 6000.3.4f1** and let Unity resolve the [packages](Packages/manifest.json), including URP 17.3.0. Open the [menu scene](Assets/Scenes/menu.unity) before entering Play Mode. This is a desktop keyboard exercise.

## Preview

A public demo or capture of the best score surviving a restart is pending.
