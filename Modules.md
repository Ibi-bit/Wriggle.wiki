# Modules

| Module | What it does | Property |
|---|---|---|
| [Wriggle.Core](https://github.com/Ibi-bit/Wriggle.Core) | Scenes and the [input Controller](Input) | always on |
| [Wriggle.VisualEffects](https://github.com/Ibi-bit/Wriggle.VisualEffects) | Sprite sheets, effects, explosions | `UseWriggleVisualEffects` |
| [Wriggle.Physics](https://github.com/Ibi-bit/Wriggle.Physics) | Physics bodies, destructible terrain, area effects | `UseWrigglePhysics` |
| [Wriggle.Sound](https://github.com/Ibi-bit/Wriggle.Sound) | 2D sound through rooms, doorways and walls. Linux x64 only; BASS needs a licence for commercial games | `UseWriggleSound` |

The installer asks which you want.

## Adding one later

1. In your project folder:

```bash
git submodule add https://github.com/Ibi-bit/Wriggle.Physics.git Modules/Wriggle.Physics
```

2. In your `.csproj`, add this as the **first line** inside the first `<PropertyGroup>` (the order matters for Physics):

```xml
<UseWrigglePhysics>true</UseWrigglePhysics>
```

3. `dotnet run`.

Swap `Physics` for `VisualEffects` or `Sound` for the others. Each module's README explains how to use it.
