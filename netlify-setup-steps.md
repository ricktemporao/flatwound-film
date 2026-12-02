# Moving flatwoundfilm.com from Wix to Netlify

Same steps as the Keepsake Docs move. **Don't cancel Wix yet.** Cancel only after Part 4.

## Part 1: GitHub (2 minutes)

1. Go to **github.com/new** (you're already signed in as ricktemporao).
2. Repository name: **flatwound-film**. Leave everything else unticked. Click **Create repository**.
3. Tell Claude "repo's made". Claude pushes the website files to it.

## Part 2: Netlify (5 minutes)

1. Go to **app.netlify.com**. Sign in with GitHub (you already have an account from Keepsake Docs).
2. **Add new project** > **Import an existing project** > **GitHub** > pick **flatwound-film**.
   - If it's not listed, click **Configure Netlify on GitHub** and give it access to flatwound-film.
3. Leave the build settings empty. Click **Deploy**.
4. You get a temporary address like `something-123.netlify.app`. Send it to Claude.
5. **Contact form emails:** in the project, go to **Forms**, click **Enable form detection**, then redeploy (Deploys > Trigger deploy). After the first test message, go to **Forms > Form notifications > Add notification > Email notification** and enter the address where you want messages.

## Part 3: Point the domain at Netlify (5 minutes, Claude can walk you through it)

1. In Netlify: **Domain management** > **Add a domain** > type `flatwoundfilm.com`. When asked about DNS, keep your current provider (Wix). Don't pick Netlify DNS. Set **www.flatwoundfilm.com** as the primary domain.
2. In Wix: **Domains** > flatwoundfilm.com > **Manage DNS Records**.
   - **A record** for the root (`@` / blank host): replace the Wix values with **75.2.60.5**.
   - **CNAME** for `www`: change it to your Netlify address from Part 2, step 4.
   - **Leave MX and TXT records alone.** They handle email and verification.
   - Save.
   - If Wix won't let you edit DNS while the site is connected, first go to the site's dashboard > **Settings > Domains** and disconnect the domain from the Wix site (this doesn't cancel or remove the domain).
3. Wait for the padlock in Netlify (minutes, sometimes up to a few hours). Netlify sets up HTTPS on its own.

## Part 4: Check, then cancel Wix

1. Open www.flatwoundfilm.com and flatwoundfilm.com on your phone and computer. Play a video. Send yourself a test message through the form.
2. In Wix: **Account > Premium Subscriptions**. Cancel the **site plan** only. Make sure the **domain subscription** stays active (auto-renew on).
   - If the domain came free with the plan, Wix still keeps it as its own subscription after the first year. Just confirm it shows on its own with a renewal date.

## Updating the site later

Ask Claude to change `index.html`, then push. Netlify updates the live site in about 30 seconds.
