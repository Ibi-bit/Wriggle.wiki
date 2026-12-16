# Drawing and the camera

## Coordinates

`(0, 0)` is the top left of the screen. X goes right and **Y goes down**.

## Shapes and text

```csharp
Raylib.DrawRectangle(100, 100, 200, 50, Color.Red);
Raylib.DrawCircle(400, 300, 40f, Color.Gold);
Raylib.DrawLine(0, 0, 400, 300, Color.White);
Raylib.DrawText($"Score: {_score}", 12, 12, 20, Color.White);
```

## Images

Put `player.png` in `Content/textures/`.

```csharp
private Texture2D _playerTexture;

public override void OnEnter()
{
    _playerTexture = Raylib.LoadTexture(
        Path.Combine(AppContext.BaseDirectory, "Content", "textures", "player.png"));
}

public override void Draw()
{
    Raylib.DrawTextureV(_playerTexture, _playerPosition, Color.White);
}

public override void OnExit()
{
    Raylib.UnloadTexture(_playerTexture);
}
```

`Color.White` means "no tint".

## Sound effects

Same idea, with a `.wav` in `Content/audio/`:

```csharp
_jumpSound = Raylib.LoadSound(Path.Combine(AppContext.BaseDirectory, "Content", "audio", "jump.wav")); // OnEnter
Raylib.PlaySound(_jumpSound);   // Update, when they jump
Raylib.UnloadSound(_jumpSound); // OnExit
```

## World and HUD

Anything between `BeginMode2D` and `EndMode2D` moves with the camera. Anything after stays fixed to the screen.

```csharp
Raylib.BeginMode2D(_camera);
// level, characters, effects
Raylib.EndMode2D();
// health bar, score, menus
```

## Moving the camera

- `_camera.Target` is the point in the world it looks at. Set it to the player's position to follow them.
- `_camera.Offset` is where on the screen that point appears. Usually the middle.
- `_camera.Zoom` is `1` for normal, `2` for twice as big. **A camera with zoom 0 draws nothing.**
- `Raylib.GetScreenToWorld2D(Raylib.GetMousePosition(), _camera)` gives you where the mouse is in the world.

Everything raylib can draw is on the [raylib cheatsheet](https://www.raylib.com/cheatsheet/cheatsheet.html).
