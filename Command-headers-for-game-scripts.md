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
  float wait,
  bool isblocking
)
```