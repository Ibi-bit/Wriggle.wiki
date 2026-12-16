# Getting started

## Install

Mac or Linux, in a terminal:

```bash
curl -fsSL https://raw.githubusercontent.com/Ibi-bit/Wriggle/master/install.sh | bash
```

Windows, in PowerShell:

```powershell
irm https://raw.githubusercontent.com/Ibi-bit/Wriggle/master/install.ps1 | iex
```

Answer the questions. You'll get a folder with your game in it.

## Run it

```bash
cd MyGame
dotnet run
```

You should see a square. Move it with WASD or the arrow keys.

## What all the files are

| File or folder | What it is | Will I edit it? |
|---|---|---|
| `Scenes/` | Your game | Constantly |
| `Content/` | Images, sounds, fonts, levels | Constantly |
| `Core/Game.cs` | The main loop, and the list of scenes | When you add a scene |
| `Core/GameConfig.cs` | Window size, title, FPS | Occasionally |
| `UI/DebugUI.cs` | The debug window | If you want more dev tools |
| `Program.cs` | Starts the game | Almost never |
| `Modules/` | The engine's own code | No |

## First things to try

Open `Scenes/GameScene.cs` and:

1. Change `_playerSpeed = 300f` to `900f` and run it again.
2. Change `Color.SkyBlue` to `Color.Red`.
3. Change `DrawRectangleV` into a circle: `Raylib.DrawCircleV(_playerPosition, _playerSize / 2f, _playerColor);`

Then read [Scenes](Scenes).

## Changed the window size and nothing happened?

The first run saves your settings to `gameconfig.json` next to the built game (in `bin/Debug/...`) and reads that from then on. Edit that file, or delete it to get the values from `GameConfig.cs` again.
