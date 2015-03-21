This page describes how chunks are saved and sent via WebSockets:  
Example:  

```json
{
  "position": {
    "X": 0,
    "Y": 0
  },
  "owner": "7e8d96773f4a10b",
  "data": [
    [
      {
        "height": 20,
        "ground": 22,
        "build": 69
      },
      .
      .
      .
    ],
    .
    .
    .
  ]
}
```

A chunk is a 16 times 16 area of the game that is owned by a specific player (and also his faction).