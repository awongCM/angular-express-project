# angular-express-project

A small full-stack JavaScript demo app built as a **candidate coding project for Isentia** (circa 2015) by [Andy Wong](https://github.com/awongCM).

This repository is **preserved as-is** for historical reference. The stack reflects mid-2010s tooling and is not actively maintained or modernized.

## History

This project was originally submitted as a technical exercise demonstrating:

- Coding standards, comments, and style
- Unit test strategy
- Overall solution design

It showcases a classic **AngularJS + Express** architecture from that era: a browser UI backed by a Node server that proxies Flickr's public photo feed API. The goal was not to ship a product, but to demonstrate how to wire together a frontend, API layer, build pipeline, and tests in a coherent way.

## What it does

The app is a simple **Flickr photo gallery**:

1. On load, it fetches public photos from Flickr's JSONP feed (via the Express backend).
2. Users can search by comma-separated tag keywords.
3. Results are displayed in a Bootstrap grid with thumbnails, titles, tags, and links to the original Flickr pages.

### Request flow

```
Browser (AngularJS)  →  GET/POST /photos  →  Express  →  Flickr public feed API
```

- `GET /photos` — loads the default public photo feed (empty tags).
- `POST /photos` — searches photos by user-supplied tags (`req.body.tags`).

## Tech stack

This project uses tooling common in the mid-2010s JavaScript ecosystem:

| Layer | Technologies |
|-------|--------------|
| Frontend | AngularJS 1.x, Bootstrap, Sass |
| Backend | Node.js, Express |
| Build | Gulp, Browserify, Bower, BrowserSync |
| Tests | Mocha, Nock, Should.js |

**Note:** Dependencies target Node `^0.12.x` and npm `^2.1.x`. AngularJS, Gulp 3, Bower, and the `request` package are all end-of-life. Running this project today may require an older Node version or dependency workarounds.

## Project structure

```
src/           AngularJS frontend (controllers, services, styles)
server/        Express API (Flickr proxy, validation, JSONP parsing)
dist/          Production build output
test/          Unit tests (Mocha)
gulpfile.js    Build and dev server tasks
```

## Getting started

> These instructions reflect the original setup. Expect friction on modern Node versions.

1. Clone this repository.
2. Navigate to the project folder.
3. Install dependencies:

   ```bash
   bower install && npm install
   ```

### Start the Express server

```bash
node server/express.js
```

The server listens on port `8080` and serves static files from `dist/`.

### Gulp commands

- `gulp clean` — remove the `dist/` build folder
- `gulp dev` — start the app with BrowserSync (proxies the Express server)
- `gulp prod` — build all assets into `dist/` for production
- `gulp test` — run unit tests

## Why this repo is left unchanged

After review, the codebase is best kept as a **historical snapshot** rather than salvaged for modern use:

- The stack is end-of-life across the board (AngularJS, Node 0.12, Gulp 3, Bower).
- The app is a thin wrapper around Flickr's public feed with no auth, database, or domain logic.
- Modernizing would effectively mean a rewrite; the value here is as a reference for how full-stack JS projects were structured at the time.

If you want to build something similar today, take the *idea* (tag search → API proxy → gallery UI) and start fresh with current tooling.

## License

ISC — see [LICENSE](LICENSE).
