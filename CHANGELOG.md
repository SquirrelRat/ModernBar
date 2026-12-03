# Changelog

## v1.1

- Anchor: the bar can stay under the game's left panel (default) or be pinned
  to any corner, edge or the centre of the screen. X/Y offsets now nudge from
  that anchor, and the bar is clamped so it always stays fully on screen.
- Docked near the bottom, the XP line, preload strip and hover cards flip above
  the bar instead of running off the bottom edge.

## v1.0.1

- Bar renders late (Order 1000) so Radar and other Order-0 plugins no longer
  paint over it.

## v1.0

- Settings window rebuilt on house UI v2.
- Duplicate preload names get one color per duplicate group and a matching
  outline on each display-name input.
- Clicking a preload color now opens a color picker popup.
- Reset colors has its own spacing below the color rows.
