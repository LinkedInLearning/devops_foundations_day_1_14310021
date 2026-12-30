# Vervium CloudAI

A small Node.js web app built with [Express](https://expressjs.com/) and [EJS](https://ejs.co/). It serves a single landing page for a fictional company, used as a training app for DevOps classes.

## Prerequisites

- [Node.js](https://nodejs.org/) 18 or later (npm is included). The dev container config pins Node 25.9.0.

Check your version:

```sh
node --version
```

## Run the app

Run these commands from this `app` folder.

1. Install the dependencies:

   ```sh
   npm install
   ```

2. Start the server:

   ```sh
   npm start
   ```

3. Open <http://localhost:8080> in your browser.

To stop the server, press `Ctrl+C`.

## Change the port

The app listens on port `8080` unless the `PORT` environment variable is set.

macOS, Linux, or Git Bash:

```sh
PORT=3000 npm start
```

Windows PowerShell:

```powershell
$env:PORT = 3000; npm start
```

In PowerShell, the variable stays set until you close the window. To clear it, run `Remove-Item Env:PORT`.

## Project layout

| Path | Purpose |
| --- | --- |
| `app.js` | Starts the server and renders the page at `/` |
| `views/hello.ejs` | Page template and styles |
| `package.json` | Dependencies and the `start` script |

The metrics shown on the page are hard-coded in `app.js`.

## Troubleshooting

- **`EADDRINUSE`**: Another program is using the port. Stop it, or [choose a different port](#change-the-port).
- **`Failed to lookup view "hello"`**: The server was started from another folder. Change to the `app` folder and start it again.
