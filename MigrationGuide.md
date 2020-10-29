# 5.2 -> 6.0

| old semantic | new semantic | notes |
| ---- | --- | --- |
| `Behavior.RemoveNewlines` | `Configuration.Initialize(c => c.RemoveNewlines = true\|false)` | default behavior is the same (`false`) |