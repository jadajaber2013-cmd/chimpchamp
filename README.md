# ChimpChamp website

ChimpChamp is a fitness app for teen student-athletes, made for an MYP Personal Project. It has workouts built from your answers, a weekly weigh-in graph, a food tracker and Chimp, the AI coach.

This repo is the website. Cloudflare Pages puts it online.

- `index.html` is the landing page: the promo video, the features, and the **Download ChimpChamp** button.
- `app/` is the app itself. It installs to a phone or computer like a normal app.
- `functions/api/chat.js` is Chimp's AI server. It keeps the Gemini key secret.
- `ChimpChamp.html` is the app as one file, for the "Download as a single file" link.

Don't edit these files by hand. They are built from the Chimp Dev repo: run `bash build.sh` there.

## Putting the site online (one time, about 10 minutes, nothing to download)

### 1. Get a free Gemini key
1. Go to **aistudio.google.com** and sign in with a Google account.
2. Click **Get API key**, then **Create API key**.
3. Copy the key. Keep it secret: don't paste it into the code or a chat.

### 2. Put the site on Cloudflare
1. Go to **dash.cloudflare.com** and sign up (free).
2. Open **Workers & Pages**, click **Create**, choose the **Pages** tab, then **Connect to Git**.
3. Connect your GitHub account and pick the **chimpchamp** repo.
4. Build settings:
   - Framework preset: **None**
   - Build command: leave it empty
   - Build output directory: `/`
5. Click **Save and Deploy**. Your site is now at an address like `chimpchamp.pages.dev`.

### 3. Turn on Chimp's AI
1. In the Cloudflare project, open **Settings**, then **Variables and Secrets**, then click **Add**.
2. Type: **Secret**. Name: `GEMINI_KEY`. Value: paste your Gemini key. Save.
3. Open **Deployments** and click **Retry deployment** on the latest one, so the site picks up the key.

Open the site, go to Chimp, and the badge should say **Live AI coach**.

From then on, every push to this repo updates the website automatically.
