The command headers can't be simply copied from anywhere in the DLL source code. Instead it needs to be determined from the implementation of that command in `BurikoScriptFile.cs`. This takes time so we don't have the headers for all commands. Here are the ones we have. `unused` means that the argument does not do anything.

```
DrawBustshot(
    int layer,
    string texture,
    int x,
    int y,
    int z,
    bool move,
    int oldx,
    int oldy,
    int oldz,
    int unused,
    int unused,
    int unused,
    int type,
    int priority,
    int wait,
    bool isblocking
)

MoveBustshot(
    int layer,
    string textureName,
    int x,
    int y,
    int z,
    int wait,
    bool flag
)

DrawSprite(
    int layer,
    string texture,
    string mask,
    int x,
    int y,
    int z,
    int originx,
    int originy,
    int angle,
    bool unused,
    bool unused,
    int style,
    int alpha,
    int priority,
    int wait,
    bool isblocking
)

MoveSprite(
    int layer,
    int x,
    int y,
    int z,
    int angle,
    int alpha,
    int easetype,
    int wait,
    bool flag
)
```