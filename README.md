# Joyce–Collingwood Station 3D model

An interactive 3D model of Joyce–Collingwood SkyTrain station, built with three.js.

## Files

- `index.html` – the page and scene code
- `three-bundle.js` – bundled three.js
- `buses.json` – bus data loaded by the page

## Running locally

The page loads `buses.json` with `fetch`, so serve the folder over HTTP rather than opening the file directly:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.
