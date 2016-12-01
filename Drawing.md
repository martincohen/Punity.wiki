## Primitives

Punity can currently draw following primitives:

- Pixel (`pixel_draw`)
- Line (`line_draw`)
- Rectangle (filled) (`rect_draw`)
- Rectangle (frame and fill) (`frame_draw`)
- Bitmap (`bitmap_draw`)
- Text (`text_draw`)

## Canvas

Some of the draw functions use properties set in `CORE->canvas`:

- `CORE->canvas.clip` is a `Rect` that specifies clip. Set with `clip_set` which does additional checks. Also see other `clip_*` functions.
- `CORE->canvas.translate_x` and `CORE->canvas.translate_y` are used to translate the drawing operations. You can also use `camera_*` functions.
- `CORE->canvas.font` is used in `text_draw` to get the font.
- `CORE->canvas.flags` is used to set additional properties for bitmap drawing like horizontal or vertical flip, or mask that will cause every non-transparent pixel to be drawn with color set in `CORE->canvas.mask` (this is how text is being drawn, for example).

## Draw lists

Along with standard [the painter's algorithm](https://en.wikipedia.org/wiki/Painter's_algorithm) drawing, Punity also supports deferred sorted drawing via draw list. All primitives (except for `pixel_draw`) are available. Function names are the same, but sport a `_push` suffix and one additional argument for `z` coordinate at the end. The lower `z`, the sooner the draw operation is made.

By default, `CORE->draw_list` is used to store the draw commands. This draw list is automatically initialized and drawn each frame.