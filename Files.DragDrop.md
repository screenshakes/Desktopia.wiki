Adds a function that is called when a file is dropped in the window.

```c#
public static Action<string[], Vector2> AddCallback(Action<string[], Vector2> callback)
{
    onDrop.Add(callback);
    return callback;
}
```

Removes a callback.

```c#
public static void RemoveCallback(Action<string[], Vector2> callback)
{
    onDrop.Remove(callback);
}
```