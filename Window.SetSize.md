Sets the size of the window, in pixel.

```c#
public void SetSize(int width, int height)
{
    MoveWindow(
        Handle,
        (int) Rect.x,
        (int) Rect.y,
        width,
        height,
        true
    );

    Rect.Set(Rect.x, Rect.y, width, height);
}
```

```c#
public void SetSize(Vector2 size)
{
    SetSize((int) size.x, (int) size.y);
}
```