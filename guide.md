# Make a keyboard

A keyboard is a folder with a `keyboard.json` and one SVG per layer. [`keyboards/chrumm-trackball/v2.1`](keyboards/chrumm-trackball/v2.1) is an example.

The quickest way to work on one is to choose its folder in the app, under **Keyboards** in the menu. The app reads it again every time you save.

## Drawings

Start each drawing with its [schema version](#schema-version):

```svg
<svg xmlns="http://www.w3.org/2000/svg" data-hud-schema="1" viewBox="0 0 1458 836">
```

The app finds everything by its tags, and not by where it is in the file:

| What | How it is tagged |
| --- | --- |
| A key | A group with an id such as `key-07`, its number in QMK `LAYOUT` order, and the keycode in `data-kc`. The id can have something in front, such as `layer-base-key-07`. |
| The shape of a key | The class `keycap` and one for its category, such as `keycap key-alpha` |
| A label that isn't the main one | [`data-label`](#key-labels) |
| The outline of the board | The class `case-outline`, on a `path` |
| The legend, and the places that the board sets aside | The ids `legend`, [`layer-display`](#layer-display), [`legend-display`](#legend-display), [`lock-display`](#lock-display) and [`resize-handles`](#resize-handles) |

- Groups, `transform` attributes and `<use>` can be around and inside any of these. So can the elements that SVG editors add.
- The order of the keys and of the attributes, the spaces, and where the `<style>` is make no difference.
- Whatever has no tag is drawn behind the keys.
- If a tag is missing or wrong, the app leaves the keyboard out, and names the file and the key under **Show keyboards** in its menu.
- All layers need the same view box and the same styles, and their keys in the same places. They may write those differently.
- A `transform` must be an attribute, and not part of a `style`.
- A drawing can't have scripts, links, images or animations, and its styles can't load anything: no `@import`, and a `url()` must start with `#`. The styles only count for the drawing.
- Files of more than 2 MB are left out.

Centre each label on its `x` and `y` and set its `font-size` in `px`, such as with a class. The [font size option](https://github.com/mroukema/qmk-keymap-hud#options) needs both, and a `rect` as the shape, to keep bigger labels inside their keys. A part named `legend` holds the same shapes in a row, each followed by its text.

Draw the outline of the board as one `path`. The floating window is transparent outside it. Without one, the window shows the whole drawing on a plain background.

## Schema version

`data-hud-schema` on the `<svg>` element says which version of this guide's rules for drawings the SVG follows. The version is now 1.

- If the app doesn't know the version, it reads the drawing anyway and shows a warning under **Show keyboards** in its menu. Parts may then be missing or wrong. If the drawing can't be read at all, the message says that the version may be why.
- Without a version, the app reads the drawing as version 1, and warns too.
- The version makes no difference to what a drawing may hold. Scripts, links and the like are always refused.
- `check-keyboards.mjs` counts these warnings as mistakes, so that a drawing here always has a version that the app knows.

### When the version goes up

It is a whole number. It goes up when an app that only knows the old version would refuse a correct new drawing or show it wrong, or when an old drawing would get another meaning. Examples are a tag that gets another name, a new value for `data-label`, and a default that changes.

It stays the same for what an older app can leave out without harm, such as a new optional attribute, and for any change to the app that needs nothing from the drawings. The version of `keyboard.json` is its own [`format`](#keyboardjson).

## Key labels

A label on a key is its main label, which says what the key does without Shift. Mark any other label with `data-label`:

| `data-label` | Meaning |
| --- | --- |
| `shifted` | What the key does with Shift. It takes the place of the main label while you hold Shift, and the main label becomes the small one. |
| `small` | A note about the key, such as `KP` or `Macro`. Shift doesn't change it. |

```svg
<text class="key-sub" x="0" y="-12" data-label="shifted">!</text>
<text class="key-label" x="0" y="7">1</text>
```

- The app doesn't guess any of this from the text, its size or the keycode. A key with two main labels is a mistake, so you can't forget a mark.
- A label can have any length.
- A key with a `shifted` label needs a main label, and two `<text>` elements in all.
- To print the main and shifted labels side by side, put the shifted one in a `<tspan>`. While you hold Shift, it then takes the place of the small label:

```svg
<text class="key-sub" x="0" y="-12" data-label="small">KP</text>
<text class="key-label" x="0" y="7">. <tspan data-label="shifted">,</tspan></text>
```

## Layer display

This part is optional. To choose where the layer names go on the board, add a group named `layer-display` with one `rect` over a free area:

```svg
<g id="layer-display">
  <rect x="712" y="122" width="112.8" height="290" fill="none" />
</g>
```

- The app doesn't draw the `rect`. It fits the names into it when the [layer display option](https://github.com/mroukema/qmk-keymap-hud#options) is on. `fill="none"` hides it in other programs too.
- The area belongs to the whole board, so one layer's SVG is enough. If more of them have it, it must be the same in each, with the same attributes.
- It must not be turned by a `transform`, and lie inside `closeUp`, or inside the drawing's view box if there is no `closeUp`.
- Without it, the names stay in a row above the board, centered on it. If your board's middle is elsewhere, set [`layerNamesCenter`](#keyboardjson).

The names are stacked from the bottom up, with the highest layer at the top. Two attributes of the group change that. They work the same for the layer, legend and lock displays:

```svg
<g id="layer-display" data-flow="left-right" data-align="center">
```

- `data-flow` is the direction: `bottom-up`, `top-down`, `left-right` or `right-left`, from the lowest layer to the highest.
- The area is split evenly between all layers along that direction, so give `left-right` and `right-left` a wide one.
- `data-align` is where the names go together while only some of them show: `start`, `center` or `end`. They keep their size and order, and leave no gaps between them. `start` is where the direction starts, so the bottom for `bottom-up`. Without `data-align` it is `start`.
- These only count inside the board's own area. The row above the board always runs from left to right.

## Legend display

This part is optional too, and works like the layer display. To choose where the legend goes when the [legend display option](https://github.com/mroukema/qmk-keymap-hud#options) is on, add a group named `legend-display` with one `rect`:

```svg
<g id="legend-display">
  <rect x="1404" y="70" width="300" height="350" fill="none" />
</g>
```

- It can be beside the board, also outside `closeUp` and the view box. The app then shows a wider or taller drawing while the legend is on, and the usual one while it is off.
- Every category gets an equal part of the area, one below the other from the top down. For another direction, add `data-flow` to this group too: `top-down`, `bottom-up`, `left-right` or `right-left`, from the first category to the last.
- The keycaps and texts grow to fit the longest category, so all have the same size. If they are too small, make the area wider.
- In an adaptive legend, the categories that are left keep their size and close the gap, and the background shrinks to fit them. [`data-align`](#layer-display) says where they go: at the `start` of the direction, in the `center` or at the `end`. The window keeps its size.
- It takes its categories from the part named `legend`, so at least one drawing needs that.
- As with the layer display, one layer's SVG is enough, and if more of them have the group, it must be the same in each, with the same attributes.
- Without it, or with the [legend display option](https://github.com/mroukema/qmk-keymap-hud#options) off, the legend is a row below the board, centered on it. In the floating window its background fits the categories on show.

## Lock display

This part is optional too. To show the locks on the board, add a group named `lock-display` with one `rect` over a free area:

```svg
<g id="lock-display" data-flow="left-right" data-align="center">
  <rect x="658.4" y="654" width="220" height="48" fill="none" />
</g>
```

- It follows the rules of the [layer display](#layer-display), and takes the same `data-flow` and `data-align`. Without them, the locks go from left to right, from the left end.
- The locks are in the order Caps Lock, Caps Word, Scroll Lock, Num Lock. Each is as big as when all four share the area, also when you show fewer.
- A name is on one line or on two, whichever gets the bigger letters.
- Without it, or with the [lock display option](https://github.com/mroukema/qmk-keymap-hud#options) off, the locks are a row above the layer names, centered like them.

## Resize handles

This part is optional too. The floating window puts its resize handles just inside the corners of the box around the board: around `case-outline`, or around the whole drawing without one. To put them elsewhere or change their look, add a group named `resize-handles` with a `circle` in the middle of each spot you want:

```svg
<g id="resize-handles" display="none" fill="#1967d2" stroke="#fff" stroke-width="2">
  <circle data-corner="top-left" cx="164.8" cy="58.9" r="16" />
  <circle data-corner="bottom-right" cx="1388.8" cy="567" r="16" fill="#188038" />
</g>
```

- `data-corner` is `top-left`, `top-right`, `bottom-left` or `bottom-right`. It says which corner of the window the handle drags. A corner that you leave out keeps its usual place.
- `fill`, `stroke` and `stroke-width` set the look of the handles. On the group they count for all four, also for a corner without a circle, and on a circle only for that one. You can leave out the circles to set only the look.
- Without them, a handle is blue with a border in the colour of the page, 2 pixels wide.
- Write a colour as `#rrggbb` or `#rgb`, as a name, as `none`, or as `light-dark(…, …)` with two of these. A colour in `#` form gets [a dark version](#keyboardjson) by itself.
- `stroke-width` is in pixels of the window, from 0 to 9. The handles are the same size on every board and at every size of the window, so `r` doesn't count. It is there for when you look at the circles in an SVG editor.
- `display="none"` hides the circles in other programs. The app doesn't draw them either way.
- As with the layer display, one layer's SVG is enough, and if more of them have the group, it must be the same in each. The spots must lie inside `closeUp` or the view box.

## keyboard.json

`keyboard.json` holds:

- `format`, the version of this format, which is 1. An app that is too old for it says so.
- `id`, its name for the app, made of letters, digits, dots, dashes and underscores. It must be the only one in the repo with that id. Pick one and keep it, because the app stores the key colors that somebody chose under it. Firmware with the HUD can report it as its `HUD_BOARD_ID`, if it has at most 19 characters. That decides between two keyboards with the same USB ids and version, such as two keymaps for one board.
- `name`, the name that people see
- `device`, to recognise the keyboard when it connects: its USB ids, the version its firmware reports, and its pairing keys in words. Leave it out if there is only a drawing.
- `closeUp`, the part of the drawing to show in the floating window, as an SVG view box. Fit it closely around the board, so that you can resize the window by the board's edges. Leave it out to show all of it. The floating window also hides the parts named `header` and `legend`.
- `legend`, where the part named `legend` is, as an SVG view box. The app centers the legend below the board at that height. The floating window shows it as a row of its own, because it would be too small to read in the drawing. Without this, the legend stays where it is drawn, and the floating window has none. A board with a [legend display](#legend-display) doesn't need this.
- `layerNamesCenter`, the x in the drawing that the rows of layer names and locks above the board are centered on. Leave it out for the middle of `closeUp`. Set it if the halves of the board are not equally wide, as on the Chrumm, where the names belong above the trackball.
- `shiftKeycodes`, which most keyboards don't need. The app knows `KC_LSFT` and `KC_RSFT`, and shows the [`shifted` labels](#key-labels) while you hold one. If another key is your Shift, such as `LSFT_T(KC_A)`, list the keycodes of all your Shift keys here, as they are in `data-kc`. The list replaces the usual two. The labels themselves are only in the drawings.
- `defaultLayer` and `layers`, with QMK's layer numbers
- `transparentKeycodes`, the keycodes that fall through, including any aliases
- `matrix`, the `[row, column]` of each key in `LAYOUT` order, from the `matrix` fields in QMK's `keyboard.json`
- `layerActions`, what each layer key does. Only the simulator uses this.

The dark theme needs no work. The app makes a dark version of every colour written as `#rrggbb` or `#rgb`. Named colours such as `white` stay the same in both themes, and you can write `light-dark(…, …)` yourself to pick both.

`node tools/check-keyboards.mjs <folder>` checks a folder in the same way as the app.
