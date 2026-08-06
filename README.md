# Last Call

A bartending story game. Play by opening `index.html` (keep the `art/` folder next to it).

## Project layout

```
index.html          Game code + UI
art/
  backgrounds/      Bar venues + title art
  characters/       Customer / ID / fight atlases
  hands/            Hand pose color variants
  props/            Bottles, drinks, cash, pickup
  ui/               HUD, tutorial, events
  fx/               Liquid + mix effects
```

Images are loaded as normal files, e.g. `art/backgrounds/bg.webp`.

## Local play

Open `index.html` in Chrome, Edge, or Firefox, **or** serve the folder locally:

```bash
npx --yes serve .
```

Then open the URL it prints (usually `http://localhost:3000`).

## Host on Render (static site)

1. Push this repo to GitHub.
2. Go to [https://dashboard.render.com](https://dashboard.render.com) and sign in.
3. Click **New +** → **Static Site**.
4. Select this repository.
5. Use these settings:

   | Field | Value |
   | --- | --- |
   | **Name** | `last-call` (or any name you like) |
   | **Branch** | `main` |
   | **Root Directory** | leave blank |
   | **Build Command** | leave blank |
   | **Publish Directory** | `.` |

6. Click **Create Static Site**.
7. Open the URL Render gives you when the deploy finishes.

Render redeploys automatically on pushes to `main`.

### Notes

- Keep `index.html` and the full `art/` folder together when hosting or sharing.
- No Node, Python, or environment variables are required for the game itself.
- Free Render static sites may spin down after idle time; the next visit can be a bit slower.
