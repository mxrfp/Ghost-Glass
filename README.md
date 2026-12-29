# Ghost Glass

**Windows 11 x64 · Windhawk · v1.0.0 · [mxrfp](https://github.com/mxrfp)**

Turn desktop icons into glass. Move the pointer across the desktop to shift the highlights, then click an icon to send a ripple through its surface. Windows still handles selection, dragging, renaming and opening shortcuts.

![Chrome, Firefox, Windhawk and Rainmeter shown with their original artwork, Mercury Glass, Clear Glass and a click ripple](images/ghost-glass.png)

## Try it locally

1. Open the mod editor in [Windhawk](https://windhawk.net/) and create a local mod.
2. Replace the template with the entire [Ghost Glass source](mods/ghost-glass.wh.cpp). Compile and enable it.
3. Start with **Mercury Glass** and **Balanced**. Press **Ctrl+Alt+L** to compare the effect with the original desktop. Saving settings resets this temporary toggle.

## Choose a finish

| Material | Appearance |
| --- | --- |
| Mercury Glass | A silver sheen with some of the original color. The default transmits 42% of the background across flat areas. |
| Clear Glass | Colorless faces with etched details, bright rims and optional rainbow fringes. |
| Liquid Glass | Full color beneath a broad highlight. |
| Ice Glass | Cool blue edges. |
| Obsidian Glass | Darker glass with bright highlights. |
| Chrome | Strong, high-contrast reflections. |
| Soft Gel | A softer, more rounded surface. |
| Custom | Direct control over the material settings. |

## See the wallpaper bend

![The same diagonal lines through Clear Glass with background refraction off, on and during a click](images/refraction.png)

Look at the stripes near the outer rim and the center ring. **Background refraction** bends the wallpaper there. **Internal refraction** bends the icon artwork independently. Try a patterned wallpaper to see both effects clearly.

**Clear Glass dispersion** is on by default. Switch it off for neutral edges. The wallpaper retains its own colors. Eco disables dispersion, including when the mod switches to Eco on battery.

Both figures use the mod's renderer with enlarged application icons and controlled backgrounds. Actual results vary with icon size, wallpaper and Windows rendering.

## Compatibility

Ghost Glass uses the artwork Windows supplies, including third-party shortcuts and their badges. It also supports folders, files, the Recycle Bin and cached thumbnails. Each category has its own switch. The mod leaves icon files and shortcuts unchanged.

- If icons appear unchanged, refresh the desktop with **F5**. A custom desktop renderer may bypass native icon drawing.
- If an animated wallpaper looks misaligned, turn off **Background refraction**. The fallback uses the local static wallpaper.
- With Ghost Icons, set both opacity controls to 100% for full visibility and enable hover zoom in only one mod.
- For lower CPU usage, keep **Cache textures** enabled and select **Eco**.

See the [submission guide](PUBLISHING.md) for the Windhawk pull request and release checks.
