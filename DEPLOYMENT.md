# Continental Agro Tarai Seeds: Netlify Forms setup

## Project and deployment

This is a static HTML, CSS, and JavaScript site with eight public pages, a contact page, and a submission confirmation page. The separate Next.js app at the workspace root belongs to another website. The workspace-root `netlify.toml` builds this folder into `dist/` and deploys the static site.

The canonical origin defaults to `https://continentalagro.com`, matching the live domain shown in the supplied screenshot. Confirm that this is the final canonical host before launch. The displayed footer hours (Mon-Sat, 9:30 AM-6:00 PM) were adopted from the requested visual reference and should be confirmed by the company.

## Enable form detection

1. Open the site in Netlify and go to **Forms**.
2. Select **Enable form detection**. Netlify only scans forms on a subsequent deploy.
3. Redeploy the site from the latest source. The contact page contains a static HTML form named `contact`, `data-netlify="true"`, an explicit `form-name` field, and a `bot-field` honeypot.
4. After the deploy finishes, return to **Forms** and verify that `contact` appears under active forms.
5. Submit one test enquiry on `/contact` and verify it appears in that form's submissions. Successful submissions redirect to `/contact-success`.

This implementation uses Netlify Forms directly. It does not use Supabase, a custom contact API, a CAPTCHA provider, or server secrets. Netlify's form spam filtering and the included honeypot are the spam protections configured here. Form submissions are stored and managed in the Netlify dashboard; configure submission notifications there if the team wants email alerts.

## Deploy through Git

1. Push the workspace repository to a Git provider and create a Netlify site from it.
2. Keep the base directory set to `continental-agro-tarai-seeds`. The workspace-root `netlify.toml` sets the build command to `node scripts/build.mjs` and publish directory to `dist`.
3. Enable form detection in **Forms** before deploying.
4. Trigger a deploy from the latest commit. Check `/`, `/contact`, `/contact-success`, `/robots.txt`, and `/sitemap.xml`.
5. Submit a test enquiry, verify it in **Forms**, and configure submission notifications if needed.
6. Confirm `continentalagro.com` is attached to the Netlify site, configure DNS using Netlify's provided records, and enable HTTPS.

The site needs no environment variables for the contact form. `.env.example` only contains optional build values for the canonical site URL, GA4, and Search Console. The build script defaults to `https://continentalagro.com` and does not load `.env` files.

## Optional analytics and search verification

For GA4, create a GA4 property and web stream for the production domain, then set `GA4_MEASUREMENT_ID` to its `G-...` measurement ID as a build environment variable. Deploy and confirm page views in GA4 Realtime.

For Search Console HTML-tag verification, add the production URL prefix, copy the verification token into `GOOGLE_SITE_VERIFICATION` as a build variable, deploy, then complete verification in Search Console. Submit `https://continentalagro.com/sitemap.xml` after confirming that exact canonical origin. No analytics property or Search Console verification is configured by this project.

## Local checks

Run `node scripts/build.mjs` to create the deployable `dist/` folder. Run `node --test tests/site-build.test.mjs` to check page metadata, sitemap output, Netlify form markup, and deploy contents.
