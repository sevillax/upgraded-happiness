# Explore Retirement Visa Processing Services

The website for Priscilla A. Sevilla's SRRV business. It is a plain website made of two files, so there is nothing to install or build:

- `index.html` has all the words on the page.
- `styles.css` has the colors and layout.
- `images/logo.svg` is the logo (`images/logo.png` is a copy for link previews).

## Putting the site online (free, with GitHub Pages)

GitHub Pages is free only for **public** repositories. This site has no secrets in it, so making the repository public is fine: **Settings > General**, scroll to the bottom ("Danger Zone"), **Change visibility > Make public**. (The other choice is a paid GitHub Pro plan.)

1. On GitHub, open this repository and click **Settings**.
2. In the left menu, click **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Set **Branch** to `main` and the folder to `/ (root)`, then click **Save**.
5. Wait a minute or two and refresh. GitHub shows the address of the live site at the top, something like `https://sevillax.github.io/upgraded-happiness/`.

Every time you save a change to `main`, the live site updates by itself within a minute or two.

## Optional: a custom address (like exploreretirementvisa.com)

A domain costs about US$10 to $15 a year. Porkbun, Cloudflare and Namecheap all sell them at fair prices.

1. Buy the domain from one of those sites.
2. In the domain seller's DNS settings, add these records:
   - Four `A` records for `@` pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - One `CNAME` record for `www` pointing to `sevillax.github.io`
3. Back in GitHub, **Settings > Pages > Custom domain**, type the domain and click **Save**.
4. Once it shows a green check (this can take up to a day), tick **Enforce HTTPS**.

## Making simple changes

You can edit right on github.com: open `index.html`, click the pencil icon, change the text, then click **Commit changes**.

- **FAQ:** in `index.html`, find `<!-- FAQ`. Each question is a `<details>` block; copy one to add a question. (The same questions are also listed near the top inside `FAQPage` for Google; update both if you change them.)
- **Quick message form:** it needs no account. It opens WhatsApp or email with the visitor's message already typed. The number and email it uses are at the bottom of `index.html` under `EDIT ME`.
- **Contact details:** search the file for `EDIT ME`. Each spot says what to put there.
- **Prices and SRRV rules:** these are in the section that starts with `<!-- SRRV OVERVIEW -->`. Check them against [pra.gov.ph/srrvisa](https://www.pra.gov.ph/srrvisa) now and then, since the PRA can change them.
- **Accreditation:** the number and expiry date appear near `TRUST STRIP` and in the footer. Update them when the accreditation is renewed (it is valid until October 26, 2027).
- **Logo:** replace `images/logo.svg` and `images/logo.png` with new files of the same names.
- **Colors:** change the color codes at the top of `styles.css`.

Please never put a photo of the PRA ID card, a birthdate, TIN or signature on the site.
