Returns all the keys that were pressed during the frame.

```c#
public static HashSet<KeyCode> PressedKeys
{
    get { return down; }
}
```

Returns all the keys that were hold during the frame.

```c#
public static HashSet<KeyCode> HoldKeys
{
    get { return hold; }
}
```

Returns all the keys that were released during the frame.

```c#
public static HashSet<KeyCode> ReleasedKeys
{
    get { return down; }
}
```