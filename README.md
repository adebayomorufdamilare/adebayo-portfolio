# Adebayo Moruf Damilare, AI video producer

Portfolio site with 20 short vertical films made with AI: client launches, studio ads, spec ads and a three-minute original short, The Handoff.

Live site: https://adebayo-moruf.netlify.app

## How it's built

- One static page, `index.html`, with no build step.
- Films live in `assets/films` as `{id}.mp4` (720p web copy), `{id}-preview.mp4` (6-second silent loop) and `{id}-poster.jpg`.
- The film list is the `films` array near the end of `index.html`. To add a film, drop its three files in `assets/films` and add one line to the array.

## Deploys

Netlify deploys the `main` branch automatically. Push to `main` and the live site updates within a minute or two.
