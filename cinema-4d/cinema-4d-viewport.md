# Cinema 4D Viewport

- `PgUp`: Toggle active view (toggle the four direction panels, note the viewport needs to be focused)
- `⇧V`: Toggle view settings
- On each viewport you can choose between `Top`, `Bottom`, `Perspective`, etc... under `Cameras`.
- `View > Frame Default`: Reset the camera to the default position

## Objects

- `O`: Frame selected objects (center and fill the viewport with the selected objects)
- `S`: Frame selected elements (center the selected objects, or the selected polygons/edges/points in component modes; note the viewport needs to be focused, since `S` over the Object Manager scrolls to the selection instead)
- `H`: Frame geometry (fit all objects except lights and cameras in the viewport)
- `⌥` + `S`/`O`/`H`: Frame in all viewports instead of only the active one
- `⇧⌘Z`: Undo view (each viewport has its own view undo history)

## Viewport HUD

`Viewport Settings (⇧V) > HUD` options:

- `Total Polygons` / `Selected Polygons`

## Hiding UI

- The `Filter` menu can toggle individual parts of the UI, to hide everything and just see the geometry, toggle on `Filter > Geometry Only`.

## Grid

- Toggle the grid under view settings (`⇧V`), `Filter`, `Workplane`

## Shading

To switch between shading and wireframes.

- `N A` / `Display > Gouraud Shading`: Gouraud Shading
- `N G` / `Display > Lines`: Lines

## Troubleshooting

- If the little camera indicator at the top of the viewport is missing, that might be because the wrong panel is selected. Try choosing `Panel > View 1`.
