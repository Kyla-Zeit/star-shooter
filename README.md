# Star Shooter

A small arcade shooter built with C# and Windows Forms. Click Play on the start screen, move your ship left and right along the bottom of the window, and shoot the enemy ship and alien as they descend. Each hit adds a point, and the game ends if an enemy reaches your ship.

This is a small learning project. There is one level, two enemies, and no restart button: close the game window and click Play again for another run.

## Controls

- Left and Right arrow keys move the ship.
- Spacebar fires a bullet.

## Build and run

This is a .NET Framework 4.8 project, so it builds and runs on Windows.

1. Install [Visual Studio 2022](https://visualstudio.microsoft.com/) with the
   ".NET desktop development" workload.
2. Open `StarShooter\StarShooter.sln`.
3. Press F5 to build and run.

From a Developer PowerShell for Visual Studio, the equivalent commands are:

```powershell
msbuild StarShooter\StarShooter.sln /p:Configuration=Release
.\StarShooter\bin\Release\StarShooter.exe
```

## Project layout

- `StarShooter/StartScreen.cs` - the start screen with the Play button.
- `StarShooter/Form1.cs` - the game itself: movement, bullets, collisions, and scoring.
- `StarShooter/images/` - the sprite images, also embedded as resources.
- `StarShooter/Program.cs` - application entry point.
