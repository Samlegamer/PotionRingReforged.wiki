Since this version, item models have changed, and color registration is now done in items/ring_of_*.json

Example :

```
{
  "model": {
    "type": "minecraft:model",
    "model": "potionring:item/ring_of_another_effect",
    "tints": [
      {
        "type": "minecraft:constant",
        "value": -1
      },
      {
        "type": "minecraft:constant",
        "value": -4569494
      },
      {
        "type": "minecraft:constant",
        "value": -1
      }
    ]
  }
}
```