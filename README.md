# sticker-cursor

A cursor that behaves like a sticker: it **peels off** the screen when you move, **floats** high above the page while moving, and **sticks back down** when you stop. It was made for recording promo videos and product demos.

One HTML file. No dependencies, no build step.

## Features

- **Sticker physics.** When you start moving, the tail peels up first, then the whole sticker lifts off. While moving, it floats, tilts into the motion, swings like a pendulum and flutters slightly. When you stop, it comes down still curled: the tip touches first, then it rolls flat toward the tail. The shadow follows both the height and the curl.
- **Two cursors.** An arrow, and a pointing hand that appears over buttons, links and cards.
- **Loud click.** The sticker slaps into the screen, followed by a flash, rings, burst lines and confetti.
- **Two monochrome colors.** Yellow and emerald, each with a sliding highlight.
- **Recording-friendly.** Light, dark and chroma-key green backgrounds, plus a control panel you can hide.

## Usage

Open `index.html` in a browser. A local server also works:

```sh
python -m http.server 5173
# → http://localhost:5173
```

The demo page with placeholder buttons is there so you have things to hover and click. Replace it with your own UI.

### Controls

| Key | Action |
| --- | --- |
| `H` | Hide or show the control panel (do this before recording) |
| `1` / `2` | Yellow / emerald |
| `B` | Cycle backgrounds: light, dark, chroma key |

The panel also has sliders for **size** and **float strength**.

### Using it in your own page

Copy the `#cur`, `#fx` and sticker CSS, the two elements (`<canvas id="fx">` and `<div id="cur">…</div>`), and the script. Elements matched by `a, button, [data-hover], input[type=range], label` switch the cursor to the hand.

## Tips for recording

- Record at 60 fps. The motion is spring-based and looks best when smooth.
- Use the **Chroma key** background to cut the cursor out and composite it over your own footage.
- For the strongest float effect, raise **float strength** and use wide, quick movements followed by a clear stop.

---

**RU:** курсор-стикер для промо-роликов. Когда ведёшь мышью, он отлипает и парит над страницей, а когда останавливаешься, снова прилипает: сначала носиком, потом хвостом. Есть палец над кнопками и заметный эффект клика. Два цвета: жёлтый и изумрудный. Чтобы начать, просто открой `index.html`. `H` прячет панель, `1`/`2` переключают цвет, `B` меняет фон (есть хромакей).

## License

[MIT](LICENSE). Free to use in commercial and non-commercial videos.
