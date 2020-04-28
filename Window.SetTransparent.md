Sets wether or not the window is transparent.

```c#
public void SetTransparent(bool transparent)
{
    Transparent = transparent;
    SetWindowLong(Handle, GWL_STYLE, transparent ? WS_POPUP | WS_VISIBLE : baseStyle);

    int marginValue = transparent ? -1 : 0;
    Margins margins = new Margins() { cxLeftWidth = marginValue, cxRightWidth = marginValue, cyTopHeight = marginValue, cyBottomHeight = marginValue };
    DwmExtendFrameIntoClientArea(Handle, ref margins);
}
```