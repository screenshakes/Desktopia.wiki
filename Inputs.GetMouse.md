Returns true while the mouse button is hold.

```c#
public static bool GetMouseButton(int button)
{
    return mouseHold.Contains(button);
}
```

Returns true the first frame the mouse button is pressed.

```c#
public static bool GetMouseButtonDown(int button)
{
    return mouseDown.Contains(button);
}
```

Returns true the during frame the mouse button is released.

```c#
public static bool GetMouseButtonUp(int button)
{
    return mouseUp.Contains(button);
}
```