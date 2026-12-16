# Debug tools

| Key | Does |
|---|---|
| `F1` | Dear ImGui's demo window: every widget there is |
| `F2` | Show or hide the debug window |
| `F10` | Save a screenshot next to the built game |

## Your own sliders and buttons

Put them in your scene's `DrawDebugUI`. It's the fastest way to find numbers that feel right, because you don't have to restart.

```csharp
public override void DrawDebugUI()
{
    if (ImGui.Begin("Tweaks"))
    {
        ImGui.SliderFloat("Jump height", ref _jumpHeight, 0f, 500f);
        ImGui.Checkbox("God mode", ref _godMode);
        ImGui.Text($"Enemies: {_enemies.Count}");
        if (ImGui.Button("Spawn enemy")) SpawnEnemy();
    }
    ImGui.End();
}
```

`ref` needs a normal variable (a field), not a property.

To hide the debug window when the game starts, set `ShowDebugWindow` to `false` in `gameconfig.json`.
