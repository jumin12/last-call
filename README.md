# Last Call

A single-file bartending story game (`index.html`). Open the file in a browser locally, or host it as a static site.

## Local play

Open `index.html` in Chrome, Edge, or Firefox (double-click or drag into a browser window).

## Host on Render (static site)

1. Push this repo to GitHub (already set up if you cloned from the remote).
2. Go to [https://dashboard.render.com](https://dashboard.render.com) and sign in (GitHub login works well).
3. Click **New +** → **Static Site**.
4. Connect the GitHub account if prompted, then select this repository.
5. Use these settings:

   | Field | Value |
   | --- | --- |
   | **Name** | `last-call` (or any name you like) |
   | **Branch** | `main` |
   | **Root Directory** | leave blank |
   | **Build Command** | leave blank |
   | **Publish Directory** | `.` |

6. Click **Create Static Site**.
7. When the deploy finishes, open the URL Render gives you (e.g. `https://last-call.onrender.com`).

Render will redeploy automatically whenever you push to `main`.

### Notes

- This game is one HTML file with embedded images (~18 MB). First load may take a few seconds.
- No Node, Python, or environment variables are required.
- Free Render static sites may spin down after idle time; the next visit can be a bit slower.
