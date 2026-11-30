# Hong Kong Pocket Guide

[한국어](README.md) · **English**

An offline-first map guide to 194 places in Hong Kong and Macau, built from first-hand visits.
Each place notes whether cards are accepted, whether you need a reservation, and where to stand for the sunset shot.
Places that aren't in the guide can be added as **My places** and shown on the same map.

**Live page:** https://effortball-cloud.github.io/hk-guide/ (UI in Korean)

<img src="docs/screenshot-map.jpg" alt="Map screen" width="300">

## Why this exists

Most travel guides are closed apps that need an account and a network connection. This one is a single static page:

- **No server, no account, no API key.** Everything ships as one `index.html` plus data files on free GitHub Pages.
- **Works offline.** After the first visit, lists, routes and notes open without data (only the map tiles need a connection).
- **Your data stays on your phone.** "My places" are saved in the browser and can be exported/imported as JSON. Nothing is sent anywhere.
- **Forkable for any city.** Swap the data in `src/` and you have a pocket guide for your own city.

## What's inside

| Tab | Content |
|---|---|
| Map | 164 places in Hong Kong, 30 in Macau. Filters by type, favorites, "reservation required" / "no cards" flags, your location, add your own place |
| Routes | A sample 4-night, 5-day itinerary (arrival, sunset photo walk, Macau day trip, Kowloon, departure) |
| Eat | 95 restaurants, cafes and bars, filterable by area, cuisine, card payment and Michelin |
| Photo | 4 photo walks timed for the 17:00–19:00 sunset (spots, timing, travel time, dinner nearby) |
| Info | Manage your places, airport to city, money and payments, 32 places that don't take cards, Macau ferry tips, links to 67 reels and 16 reviews used as sources |

## Run locally

Node.js 18+ is all you need. There are no packages to install.

```bash
node build.mjs          # src/ → dist/ (single-file index.html + icons + offline cache)
cd dist && python -m http.server 8000
# http://localhost:8000
```

## Make your own city guide

1. Fork this repository.
2. Edit the data in `src/`:

   | File | Content |
   |---|---|
   | `src/places.js` | One place per line. Field notes are in the comment at the top of the file |
   | `src/data_extra.js` | Areas, sample routes, photo walks, info cards, source links |
   | `geo.json` | Coordinates (used when a place in `places.js` has no `ll`) |

   Common place fields: `n` name · `l` local name · `c` type (food, cafe, bar, photo, sight, shop, move) · `a` area · `ad` address · `h` hours · `p` budget per person · `m` menu · `cd` card payment (true / false / "?") · `pay` payment methods · `rv` reservation · `t` tip · `s` source

3. In your fork, set **Settings → Pages → Source** to **GitHub Actions**.
4. Push to `main`. `.github/workflows/pages.yml` builds and publishes to `https://<your-id>.github.io/hk-guide/`.

A JSON file exported from "My places" uses the same fields as `src/places.js`, so you can collect places on your phone and paste them in as official entries.

## Contributing

Found a closed shop or a wrong price? Open an [issue](https://github.com/effortball-cloud/hk-guide/issues), or fix it and send a pull request. Issues and PRs in English or Korean are both welcome.

## License and sources

- Code: [MIT](LICENSE) · data and content terms: [DATA_LICENSE.md](DATA_LICENSE.md)
- Guide text and place data (`src/places.js`, `src/data_extra.js`, `geo.json`): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Map: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors · [Leaflet](https://leafletjs.com/)
- Instagram reels, blogs and YouTube videos are referenced by **link and account name only**. No videos, photos or original text are included; rights stay with their creators. Ask in Issues and a link will be removed.
- Payment info is based on OpenRice, Google Maps and on-site checks as of October 2026. Hours, prices and payment methods change, so double-check important places before you go.

Made by hwarang
