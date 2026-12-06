<h1 align="center">sticker-cursor</h1>

<p align="center">
  <b>A cursor that peels off the screen like a sticker, floats while you move, and sticks back down when you stop.</b><br>
  Made for promo videos, product demos and screen recordings.
</p>

<p align="center">
  <img alt="MIT license" src="https://img.shields.io/badge/license-MIT-ffc800?style=flat-square">
  <img alt="zero dependencies" src="https://img.shields.io/badge/dependencies-0-10c98a?style=flat-square">
  <img alt="single file" src="https://img.shields.io/badge/single-index.html-1c1924?style=flat-square">
</p>

<p align="center">
  <img src="docs/demo-yellow-light.gif" alt="Sticker cursor demo: peels off, floats, lands, hovers a button and clicks" width="800">
</p>

## Sticker physics

<p align="center"><img src="docs/physics.png" alt="Four states: stuck, peeling, floating, landing" width="100%"></p>

- **Start moving.** The tail peels up first, then the whole sticker lifts off the page.
- **While moving.** It floats high above the page, tilts into the motion, swings like a pendulum and flutters slightly. The faster you move, the stronger the effect.
- **Stop.** It comes down still curled. The tip touches first, then it rolls flat toward the tail.
- **Shadow.** It follows both the height and the curl: tight when the sticker is stuck, far and soft when it floats.

## Loud clicks

<p align="center"><img src="docs/click.png" alt="Click effect: flash, rings, burst lines and confetti" width="100%"></p>

On click, the sticker slaps into the screen with a flash, two rings, burst lines and confetti. All the effects use the cursor's own color, with white sticker outlines.

## Two colors, two shapes

<p align="center"><img src="docs/colors.png" alt="Yellow and emerald, arrow and hand" width="100%"></p>

The cursor comes in **yellow** and **emerald**, each a single color with a highlight that slides across it. Over buttons, links and cards, the arrow turns into a pointing hand.

<p align="center">
  <img src="docs/demo-emerald-dark.gif" alt="Emerald cursor on a dark background" width="800">
</p>

## Quick start

No build and no install. Open `index.html` in a browser, or serve the folder locally:

```sh
python -m http.server 5173
# open http://localhost:5173
```

The demo page has placeholder buttons so you have things to hover and click. Swap them for your own UI.

### Controls

| Key | Action |
| --- | --- |
| <kbd>H</kbd> | Hide or show the control panel (do this before recording) |
| <kbd>1</kbd> / <kbd>2</kbd> | Yellow / emerald |
| <kbd>B</kbd> | Cycle backgrounds: light, dark, chroma-key green |

The panel also has sliders for **size** and **float strength**.

### URL options

You can preset everything through the URL, which is handy when you record several takes:

```
index.html?theme=emerald&bg=dark&size=1.1&float=1.4&panel=0
```

| Option | Values |
| --- | --- |
| `theme` | `yellow`, `emerald` |
| `bg` | `light`, `dark`, `key` (chroma-key green) |
| `size` | `0.5`–`1.4` |
| `float` | float strength, `0.3`–`1.8` |
| `panel` | `0` hides the panel |
| `pose` | `rest`, `peel`, `float`, `land`, `click` freezes the cursor in that pose (for thumbnails and stills) |
| `shape`, `x`, `y` | `arrow` / `hand` and the cursor position, used with `pose` |
| `script` | `1` makes the cursor fly a fixed route; time advances through `window.__advance(seconds, fps)`, for frame-by-frame capture |

### Using it on your own page

Copy the sticker CSS, the two elements (`<canvas id="fx">` and `<div id="cur">…</div>`) and the script. Any element matching `a, button, [data-hover], input[type=range], label` switches the cursor to the hand.

## Recording tips

- Record at **60 fps**. The motion is spring-based and looks best when it is smooth.
- To cut the cursor out and put it over your own footage, use the **chroma key** background.
- For the strongest float, raise **float strength** and use quick, wide moves followed by a clear stop.

---

<details>
<summary><b>По-русски</b></summary>

Курсор-стикер для промо-роликов. Когда ведёшь мышью, он отлипает и парит над страницей. Когда останавливаешься, прилипает обратно: сначала носиком, потом хвостом. Над кнопками курсор становится пальцем, клик даёт заметный эффект. Есть два цвета, жёлтый и изумрудный, а также тёмный фон и хромакей.

Чтобы начать, открой `index.html`. <kbd>H</kbd> прячет панель, <kbd>1</kbd>/<kbd>2</kbd> переключают цвет, <kbd>B</kbd> меняет фон. Настройки можно задать в адресе, например `?theme=emerald&bg=key&panel=0`.

Курсор можно свободно использовать в своих роликах, в том числе коммерческих (лицензия MIT).
</details>

## License

[MIT](LICENSE). Use it in commercial and non-commercial videos.
