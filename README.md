# ChimpChamp website

ChimpChamp is a fitness app for teen student-athletes, made for an MYP Personal Project. It has workouts built from your answers, a weekly weigh-in graph, a food tracker and Chimp, the AI coach.

This repo is the website. Cloudflare Workers puts it online.

- `public/index.html` is the landing page: the promo video, the features, and the **Download ChimpChamp** button.
- `public/app/` is the app itself. It installs to a phone or computer like a normal app.
- `public/ChimpChamp.html` is the app as one file, for the "Download as a single file" link.
- `worker.js` serves the site and runs Chimp's AI at `/api/chat` (`functions/api/chat.js`, Cloudflare Workers AI, no key).
- `wrangler.jsonc` holds the Cloudflare settings, including the AI.

Don't edit these files by hand. They are built from the Chimp Dev repo: run `bash build.sh` there.

## Putting the site online (one time, about 10 minutes, nothing to download)

An adult should own the Cloudflare account, because Cloudflare's terms are for adults.

### Put the site on Cloudflare
1. Go to **dash.cloudflare.com** and sign up (free).
2. Open **Workers & Pages**, click **Create**, then **Import a repository**.
3. Connect your GitHub account and pick the **chimpchamp** repo.
4. Keep the project name **chimpchamp** and the default commands (deploy command: `npx wrangler deploy`). Click **Deploy**.
5. Your site is at an address like `chimpchamp.<your-name>.workers.dev`.

Chimp's AI is switched on by `wrangler.jsonc`, so there is nothing else to set up. Open the site, go to Chimp, and the badge should say **Live AI coach**.

The free plan covers a few dozen chats a day. If it runs out, Chimp switches to his built-in replies until the next day.

From then on, every push to this repo updates the website automatically.
