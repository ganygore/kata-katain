# KATA-KATAIN — Mind Twist Game (prototype)

Retro 8-bit Indonesian word-puzzle game. Three self-contained static pages:

- `index.html` — Game Zone hub (landing page)
- `solo-arcade.html` — Solo Arcade mode
- `cup-mode.html` — Cup / Tournament mode

No build step, no server, no dependencies to install. All CSS/JS is inline,
audio is generated procedurally (Web Audio), and the art is pure CSS. The only
external request is the Google Fonts CDN (Press Start 2P).

## Run locally

Just open `index.html` in a browser, or serve the folder:

```bash
npx serve .
# then visit the printed http://localhost:3000
```

## Deploy to Vercel

From **inside this folder**:

```bash
cd ~/word-puzzle-game/prototype

# first time: log in (opens a browser)
npx vercel login

# preview deploy → gives a temporary URL
npx vercel

# production deploy → gives your public URL
npx vercel --prod
```

That's it — share the `*.vercel.app` URL and anyone can play.

To update later, just run `npx vercel --prod` again after editing the files.

## Notes
- `vercel.json` keeps direct `.html` links (no redirects) and sets light
  security/cache headers.
- The game is responsive (phones → desktop). Audio starts after the first tap
  (browser autoplay policy); music/SFX toggles + volume live in Settings ⚙️.
