# ATK Player 0.6.1

Drawing keeps up with the pen, on pen displays and with large brushes.

## Fixed

- **Ink shows across the whole picture while you draw.** On a display scaled
  above 100% in Windows, such as a 4K Cintiq, the line you were drawing
  stopped partway across the video: about two thirds of the way at 150%, and
  halfway at 200%. The same happened toward the bottom. The rest appeared only
  when you lifted the pen. It now follows the pen everywhere, with every
  drawing tool.
- **Large brushes no longer fall behind.** Long strokes with a wide pen,
  pencil, brush or marker lagged further behind the longer you drew.
- **Lighter erasing, shapes and moving of drawings.** These share the same
  improvement, so they leave more time for the pen.

## Good to know

- Strokes wider than about 24 pixels have very slightly smoother edges,
  including in drawings you have already made.

## Upgrading

Install the 0.6.1 MSI over 0.6.0, 0.5.9, 0.5.8, 0.5.7, 0.5.6, 0.5.5, 0.5.4,
0.5.3, 0.5.2, 0.5.1, 0.5.0, 0.4.x or 0.3.0. It upgrades in place and keeps
your preferences, projects, media and Review Library. The project format has
not changed since 0.6.0.

## Requirements

- Windows 11 x64 (the currently verified release platform)
- Microsoft Visual C++ 2015–2022 x64 Redistributable

## Unsigned Build Notice

The Windows 0.6.1 MSI and executable are unsigned. Windows may show an
Unknown Publisher or Microsoft Defender SmartScreen warning. Click
**More info → Run anyway**, or right-click the MSI → **Properties** → tick
**Unblock**. Verify the download against the published SHA-256 checksum.
