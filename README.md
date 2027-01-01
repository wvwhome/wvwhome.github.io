# The sky from Vermont, December 2026

This is the home page at **https://wvwhome.github.io/**. It links to web pages that show the Moon and planets moving across the Vermont sky on particular nights.

## The pages

| Night | What it shows | Page | Code |
|---|---|---|---|
| December 31 to January 1, sunset to sunrise | When Saturn, Jupiter, Mars and Venus are in view, and why Mercury isn't | [Open](https://wvwhome.github.io/planets_2026_12_31/) | [planets_2026_12_31](https://github.com/wvwhome/planets_2026_12_31) |
| December 31, before dawn | Venus low in the southeast, the Moon beside Spica, Mars and Jupiter high in the southwest | [Open](https://wvwhome.github.io/moon_venus_2026_12_31/) | [moon_venus_2026_12_31](https://github.com/wvwhome/moon_venus_2026_12_31) |
| December 28–29 | The Moon, Mars and Jupiter in a long, bent line | [Open](https://wvwhome.github.io/moon_jupiter_2026_12_28/) | [moon_jupiter_2026_12_28](https://github.com/wvwhome/moon_jupiter_2026_12_28) |
| December 26–27 | The Moon closing in on Jupiter, about 4° away before dawn | [Open](https://wvwhome.github.io/moon_jupiter_2026_12_26/) | [moon_jupiter_2026_12_26](https://github.com/wvwhome/moon_jupiter_2026_12_26) |

## Using a page

1. Set a start time and a stop time. All times are Eastern Standard Time.
2. Choose a speed, from real time to 30 minutes per second (1 hour on the planets page).
3. Press **Start** to watch the sky move.

You can also drag across the chart to pick a time. Tables under it give rise and set times. The Moon pages can also zoom in, and they show the distance between objects and each one's height and azimuth. The planets page shows when each planet is in view.

## Where the positions come from

The Moon and planet positions are from [NASA/JPL Horizons](https://ssd.jpl.nasa.gov/horizons/). Each page adjusts them for one spot in Vermont: Vergennes for the planets page, and near 44.18° N, 73.22° W for the others. Elsewhere, heights and rise times will differ. Hills and trees will delay the rise times.

The positions are stored in each page, so a saved copy works without the internet.

## Adding a page to the list

This repository holds only the home page, `index.html`. Each sky page has its own repository, published with GitHub Pages.

1. Publish the new page from its own repository.
2. In `index.html`, copy one of the `<li>` blocks and put it at the top of the list.
3. Change its address and words, and the small Moon to match how much is lit that morning.
4. Add a row to the table above.
5. Commit and push to `main`. The site updates in a minute or two, but a browser can show the old page for about 10 minutes.
