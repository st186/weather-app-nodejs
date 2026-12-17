# Weather app in Node.js

Type in a place and get its forecast. A small Express app I built while learning Node.js, following Andrew Mead's course.

> **The forecast no longer works.** It used the Dark Sky API, which has shut down. The pages still load, but searches will fail until the app uses another weather service.

## How it works

1. The browser sends the place name to `/weather?address=...`.
2. The server asks Mapbox for the coordinates of that place.
3. It asks the weather service for a forecast at those coordinates.
4. The page shows the result without reloading.

| Path | What it holds |
|---|---|
| `src/app.js` | The server and its routes |
| `src/utils/` | The Mapbox and Dark Sky requests |
| `templates/` | Handlebars pages: home, about, help and 404 |
| `public/` | Styles, images and browser code |

## Run it

`package.json` does not list the dependencies, so install them by name:

```bash
npm install express hbs request
npm start
```

Then open `http://localhost:3000`.

## To get it working again

- **Replace Dark Sky** in `src/utils/forecast.js`. [Open-Meteo](https://open-meteo.com) is free for non-commercial use and needs no key.
- **Fix the coordinates** in `src/utils/geocode.js`. Mapbox returns longitude first, but the code reads it as latitude.
- **Move the API keys** out of the code and into environment variables.
- **Replace `request`**, which is no longer maintained, with the `fetch` built into Node.
