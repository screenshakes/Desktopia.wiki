Returns the desktop windows list.

```c#
public static Dictionary<IntPtr, Window>.ValueCollection List
{
    get
    {
        return dictionary.Values;
    }
}
```