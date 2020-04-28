Changes the title of the window.

```c#
public void SetTitle(string title)
{
    SetWindowText(Handle, title);
    Title = title;
}
```