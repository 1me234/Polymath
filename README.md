# Polymath

A single-page study app.

## Running locally

Serve the folder rather than opening `index.html` directly, so the data files load:

```sh
python3 -m http.server 8000
# then open http://localhost:8000/
```

GitHub Pages also works: Settings → Pages → deploy from the `main` branch.

Progress is kept in the browser's `localStorage`, per browser and per origin.

