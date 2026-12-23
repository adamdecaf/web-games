# web-games

Mobile-first HTML5 canvas games for iOS Safari. Each title is a single self-contained HTML file with no build step, ready to add to the home screen.

**Live site:** [https://ashannon.us/web-games/](https://ashannon.us/web-games/)

GitHub Pages publishes the `docs/` folder. The same site is also available at [https://adamdecaf.github.io/web-games/](https://adamdecaf.github.io/web-games/).

## Games

| Game | File | Description |
| --- | --- | --- |
| Oil Rush | [`docs/games/oil-rush.html`](docs/games/oil-rush.html) | Turmoil-inspired oil drilling with a frontier Campaign and Quick Play: scan for pockets, place rigs, lay pipes, store crude, and sell to rival buyers. |
| Racing Live | [`docs/games/racing-live.html`](docs/games/racing-live.html) | Storm8 Racing Live-style click RPG: properties, street jobs, rival/payback races, cars and parts, crew recruiting, bank, and skill points. |

More single-file games can be added under `docs/games/` and listed on the selector in `docs/index.html`.

## Play locally

Serve the `docs/` directory as static files:

```bash
python3 -m http.server 8080 --directory docs
```

Then open `http://localhost:8080/` in a browser. Portrait phone viewports work best.

## GitHub Pages

The live site is served from the `docs/` folder at [https://ashannon.us/web-games/](https://ashannon.us/web-games/) and [https://adamdecaf.github.io/web-games/](https://adamdecaf.github.io/web-games/). Add new games as self-contained HTML files in `docs/games/` and link them from `docs/index.html`.
