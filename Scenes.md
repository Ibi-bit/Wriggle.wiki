# Scenes

A scene is one screen of your game: a menu, a level, a game over screen. Wriggle calls your scene's methods for you:

```text
OnEnter()              once, when the scene opens
  |
  +--> Update(dt)      every frame: change things
  |    Draw()          every frame: show things
  |    DrawDebugUI()   every frame: dev tools
  +--- (repeat)
  |
OnExit()               once, when you leave
```

## What goes where

**Variables at the top of the class** are for anything that must be remembered between frames: position, health, score, a list of enemies, a loaded texture. A variable declared inside `Update` is recreated every frame.

**`OnEnter`** is set up. Give things their starting values, load images and sounds, bind keys. It runs again if you come back to the scene later.

**`Update(dt)`** is game logic: read input, move things, check collisions, decide if the player has won. Don't draw here, and don't load files here.

**`Draw`** is only for putting things on screen. The screen is already cleared for you. Later things appear on top of earlier things.

**`DrawDebugUI`** is for [debug tools](Debug-Tools).

**`OnExit`** is clean up. If you loaded it in `OnEnter`, unload it here.

## What is `dt`?

Delta time: how many seconds the last frame took. Multiply anything that happens over time by it.

```csharp
position += speed * dt;   // same speed on every computer
position += speed;        // twice as fast at 120 fps as at 60
```

## When a scene gets big

Move chunks into methods (`SpawnEnemy()`, `DrawHealthBar()`). When something has its own variables, like a player or an enemy, give it its own class in its own file.

## Adding another scene

1. Make `Scenes/MenuScene.cs` (use your project's name in the namespace):

```csharp
using Raylib_cs;
using Wriggle.Core;

namespace MyGame.Scenes;

public sealed class MenuScene : Scene
{
    public override string Name => "Menu";

    public override void Update(float dt)
    {
        if (Raylib.IsKeyPressed(KeyboardKey.Enter)) Scenes.ChangeTo<GameScene>();
    }

    public override void Draw()
    {
        Raylib.DrawText("Press Enter to play", 100, 100, 30, Color.White);
    }
}
```

2. Register it in `Core/Game.cs`, next to the existing one:

```csharp
_scenes.Register<MenuScene>(static () => new MenuScene());
```

3. To start on it, change `_scenes.ChangeTo<GameScene>();` in `Run()` to `_scenes.ChangeTo<MenuScene>();`.

From any scene, `Scenes.ChangeTo<T>()` switches to another. The switch happens once the current `Update` has finished. Scenes are kept in memory, so going back to one gives you the same object; set anything that should reset in `OnEnter`.
