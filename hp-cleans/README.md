# Hydro Performance Cleaning website (rebuild)

This is a rebuild of the Hydro Performance Cleaning site. The original was made on Manus and went down when Manus deleted all accounts in August 2026.
It's a plain static site: one `index.html` plus `images/`. There's no build step and no server, so it can be hosted anywhere for free.

## Where the content came from
- **Photos:** the 9 before/after photos Ashley Phelps emailed on May 15, 2026 (subject "Hydro"). They are resized for the web.
- **Business details:** Hunter's interview notes (`Pressure_Washing_Field_Observations_v1.docx`) and the AI Systems pipeline sheet.
- **Logo and banner:** Hunter's own artwork (`images/logo-full.jpg`, `logo-mark.jpg`, `banner.jpg`, `favicon.png`).
- **Contact:** 205-728-9796 (the number on the logo) and ashley.hpcleans@gmail.com.
- **Domain:** hydroperformancecleaning.com, registered at Namecheap on Hunter's account (`hpcleansllc`) on May 18, 2026, for 2 years.

## Confirm with Hunter or Ashley before launch
- [x] Business name: Hydro Performance Cleaning (confirmed from the original Manus site, hydroclean-br7fqq9h.manus.space)
- [x] Real logo and services banner (added)
- [x] Phone: 205-728-9796 (from the logo). The email is ashley.hpcleans@gmail.com.
- [ ] Service area wording ("Birmingham, AL")
- [ ] Service list. The photos show roof soft washing, but his notes say he limits roof work.
- [x] Licensed & Insured (stated on his banner)
- [ ] Facebook page link and any reviews to add

## Quote form
The form doesn't need a server. It opens the visitor's text or email app with their details filled in.
To get submissions in an inbox instead, point the form at a free Formspree or Netlify Forms endpoint.

## Going live (about 10 minutes)
1. **Host it.** Either option works:
   - **Netlify:** go to app.netlify.com, choose "Add new site", then "Deploy manually", and drag this `hp-cleans` folder in.
   - **Cloudflare Pages / Vercel:** connect this repo and set the root directory to `hp-cleans`.
2. **Point the domain.** In Namecheap, open Domain List, then the domain, then Advanced DNS. Add the records the host gives you (usually an `A` or `ALIAS` record for `@` and a `CNAME` for `www`). Delete any old records that pointed at Manus.
3. **Turn on HTTPS** in the host's settings. Netlify and Cloudflare do this automatically once DNS resolves.
4. **Turn on auto-renew** for the domain in Namecheap.
