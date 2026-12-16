# Input

Every scene has a `Controller`. Instead of checking for keys all over your code, you name an **action**, say which keys trigger it, and then ask about the action.

## Bind actions in `OnEnter`

```csharp
Controller.Rebind("jump", InputBinding.Keyboard(KeyboardKey.Space));
Controller.Rebind("fire", InputBinding.Mouse(MouseButton.Left));
Controller.Rebind("zoom", InputBinding.MouseWheel());
Controller.Rebind("move",
    InputBinding.KeyboardAxis(KeyboardKey.A, KeyboardKey.D),
    InputBinding.KeyboardAxis(KeyboardKey.Left, KeyboardKey.Right));
```

One action can have as many bindings as you like, so `move` above works with A/D and the arrows.

## Read them in `Update`

| You want | Ask | Gives you |
|---|---|---|
| Movement, steering | `Controller.Value("move")` | a number from -1 to 1 |
| Is it held right now? | `Controller.IsDown("fire")` | `true` while held |
| Jump, open a menu | `Controller.WasPressed("jump")` | `true` for the one frame it goes down |
| Fire on let go | `Controller.WasReleased("fire")` | `true` for the one frame it comes up |
| How charged is the shot? | `Controller.HeldTime("fire")` | seconds it has been held so far |
| How charged *was* it? | `Controller.LastHeldTime("fire")` | seconds the last hold lasted |
| Combos, cooldowns | `Controller.TimeSincePressed("jump")` | seconds since it was last pressed |

## Example: hold to charge, let go to fire

```csharp
if (Controller.WasReleased("fire"))
{
    float power = Math.Min(Controller.LastHeldTime("fire"), 2f);
    Shoot(power);
}
```

## Good to know

- `Bind` **adds** keys to an action, `Rebind` **replaces** them, `Unbind` removes the action. Use `Rebind` in `OnEnter`, or the keys pile up each time the scene opens.
- Action names ignore case. Asking about one you never bound throws an error telling you its name.
- One `Controller` is shared by all scenes.
- The game loop calls `Controller.Update(dt)` for you. If your project was made from an older version of the template and no input registers, add `_scenes.Controller.Update(dt);` just before `_scenes.Current?.Update(dt);` in `Core/Game.cs`.

The code is in [Wriggle.Core](https://github.com/Ibi-bit/Wriggle.Core).
