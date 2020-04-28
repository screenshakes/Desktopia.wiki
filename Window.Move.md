Moves the window of a given distance, in pixel.

```c#
public void Move(int x, int y)
{
    MoveWindow(
        Handle,
        (int) Rect.x + x,
        (int) Rect.y + y,
        (int) Rect.width,
        (int) Rect.height,
        true
    );

    Rect.Set(Rect.x + x, Rect.y + y, Rect.width, Rect.height);
}
```

```c#
public void Move(Vector2 distance)
{
    Move((int) distance.x, (int) distance.y);
}
```