# ChimpChamp website

ChimpChamp is a fitness app for teen student-athletes, made for an MYP Personal Project. It has workouts built from your answers, a weekly weigh-in graph, a food tracker and Chimp, the AI coach.

This repo is the website: **https://chimpchamp.pages.dev**. Cloudflare Pages builds it from this repo on every push.

- `public/index.html` is the landing page: the promo video, the features, and the **Download ChimpChamp** button.
- `public/app/` is the app itself. It installs to a phone or computer like a normal app.
- `public/ChimpChamp.html` is the app as one file, for the "Download as a single file" link.
- `worker.js` serves the site and runs Chimp's AI at `/api/chat` (`functions/api/chat.js`, Cloudflare Workers AI, no key).
- `wrangler.jsonc` holds the Cloudflare settings, including the AI.

Don't edit these files by hand. They are built from the Chimp Dev repo: run `bash build.sh` there.

## Putting the site online (one time, about 10 minutes, nothing to download)

An adult should own the Cloudflare account, because Cloudflare's terms are for adults.

### How it is set up on Cloudflare (already done)
- Workers & Pages > Create > Pages > Import an existing Git repository > **chimpchamp**.
- Project name `chimpchamp`, framework preset None, no build command, build output directory `public`.
- Settings > Bindings > Add > **Workers AI**, variable name `AI`, then redeploy.

Cloudflare Pages runs `functions/api/chat.js` as Chimp's AI server. (`worker.js` and `wrangler.jsonc` do the same job if the site is ever deployed as a Worker instead.)

The free plan covers a few dozen chats a day. If it runs out, Chimp switches to his built-in replies until the next day.

Every push to this repo updates the website automatically.
