Sets the cursor position, in pixel.

```c#
public static void SetPosition(int x, int y)
{
    SetCursorPos(x,y);
}
```

```c#
public static void SetPosition(Vector2 position)
{
    SetCursorPos((int) position.x, (int) position.y);
}
```