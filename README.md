# Forge and PM Tracker website

Plain HTML and CSS with no build step. Links are relative, so the site works on GitHub Pages and on any later host.

| Path | Page |
|---|---|
| `index.html` | Home, both products |
| `forge/` | Forge |
| `pm-tracker/` | PM Tracker |
| `contact/` | Contact form |
| `privacy/` | Privacy note |
| `assets/site.js` | Contact form settings |

No license or customer data belongs in this repo. It is public.

## Changing prices

Double-click `tools/edit-prices.bat`. Edit, press Save, then Publish. Prices live in `data/pricing.json`, and the pricing page reads them when it loads. On another PC, clone this repo and press "Pull latest prices" first.

## Rebuilding the PDFs

Run `python tools/build_overviews.py` after changing screenshots or wording, or when the domain changes. The PDFs leave out prices.

## Before launch

- [x] Paste the Web3Forms key into `assets/site.js`, then send a test message. It arrived on 2026-10-31.
- [ ] Create a GoatCounter site and paste its code into `assets/site.js` to switch on analytics.
- [x] Check the demo customer names in Forge's screenshots against real companies (Summit Surgical, Horizon Avionics, Keystone Orthopedics and others). Keep the "Sample data" labels on all screenshots, because the data is staged. Done 2026-12-24 for Forge's five screenshots; PM Tracker's not retaken.
- [x] Use generic machine names in screenshots and clips. Ravi ruled on 2026-12-11 that real machine-tool makers (DMG Mori, Haas, Mazak, Okuma, Zeiss, Brown & Sharpe) come out of anything public. They are neither customers nor competitors, so the rule above doesn't catch them, but real trademarks in our marketing can read as an affiliation we don't have. Done 2026-12-24 for Forge's five screenshots; PM Tracker's not retaken.
- [ ] Don't claim digital inspection recording at the floor station until it's built. Ravi ruled this on 2026-10-30, because it will take time. Note for later: Forge's licensing rules list inspection recording as part of the paid Shop Floor add-on, so the add-on as ruled and the add-on as built are not the same thing. The Shop Floor summary in `data/pricing.json` leaves it out on purpose. Don't add it back to match the licensing doc; Forge confirmed this on 2026-12-11.
- [ ] Don't show the audit trail of Forge's sample NCR-000009. Its record dates were set by hand, so the audit trail reads the build date. The old NCR-000003 and CAPA-000007 shouldn't be used either.
- [ ] Add the demo videos (marked on the product pages). Deferred: see Future needs below.
- [ ] Swap the email in `assets/site.js` for the dedicated address.
- [ ] Remove `<meta name="robots" content="noindex">` from every page.
- [ ] Replace "Forge + PM Tracker" with the company name, and add a logo.
- [ ] Confirm the PM Tracker name.
- [ ] Check that PM Tracker's asset and PM imports, its read-only state after a licence ends, its reading limits, its repair requests from failed checks and its machine history report have reached a released build. The site already describes them. They were on `dev` on 2026-10-30.
- [ ] PM Tracker's Core and Complete plans (added 2026-11-06) are fully enforced on `dev` as of 2026-11-09, but not in a released build. Don't sell them as separate plans until that release ships.
- [ ] Don't sell PM Tracker Core from the released build of 2026-08-02. Fixes Core's records rely on are only on `dev`: imports that save, approval of Critical machines' PMs, consumables, rejected work orders printing correctly, and backups.
- [ ] Check that Forge's Shop Floor extras on the pricing page exist: documents and drawings at the terminal, downtime reasons and scrap at the machine, and wall boards, which include live job displays. Forge's session hadn't checked which are built as of 2026-10-31. Don't claim machine or people performance or scrap figures on the boards until they're built.
- [ ] Never use PM Tracker's `login.png`, which shows demo passwords. Don't show drawings.
- [ ] Re-check every claim with the product sessions. Don't say "compliant", "certified" or "validated", and don't name competitors.
- [ ] Don't say jobs "ship on time". DUE on a Forge work order is the job's due date, not a ship date, confirmed by Forge's session on 2026-12-11, so a job coming in on time is not the same as a shipment going out on time. Use the app's own words, "come in on time". Checked on 2026-12-11: no page claims this today.
- [ ] BLOCKS PUBLISHING. The pricing page now says "**Unlimited terminals**" in the Forge section and still lists the Shop Floor add-on at "$5 per terminal per month" further down the same page. Ravi ruled on 2026-12-11 that terminals are unlimited and in bold, and that only inspection data collection centres are paid, "under phase 3". Forge's session is asking him whether Shop Floor stays per-terminal. Until he answers, the page contradicts itself: a shop owner reads unlimited terminals, then a per-terminal price. Don't push the site with both on it. Fix the Shop Floor unit in `data/pricing.json` once he rules, rather than softening the bold claim.
- [ ] Don't put inspection data collection on the site, paid or otherwise. Ravi placed it in phase 3 on 2026-12-11, and it is not built. A roadmap item is not a feature, and the floor-station inspection rule above still stands.
- [x] Forge's confirmed terminal wording is on the home page and the pricing page as of 2026-12-11: "Unlimited operators. Floor terminals for clock-in and job time never use a paid seat." Leave it at that. A shop owner asked for "unlimited operator terminals" on 2026-12-10; Forge's session answered on 2026-12-11 that the blanket claim is not safe. The licence counts concurrent seats and carries no terminal count, but the paid Shop Floor add-on is ruled to be priced per terminal, and the pricing page already shows "$5 per terminal per month", so the claim would contradict a price on the same page. What is true: a floor terminal opens no session, the device is the principal and operators badge in per transaction, so neither the terminal nor the operators at it take a seat, and crew-app-only logins are unmetered. Clock in and out, job and operation start and stop and good quantity are in Core on every plan. Pricing is Ravi's call: he approved this wording on 2026-12-11, then ruled the same day that "Unlimited terminals" goes beside it in bold. Both now sit on the page, with the seat sentence kept. ⛔ SUPERSEDED 2026-12-24 (Ravi: "Clock-in terminal as unlimited. but when the User gets the inspection point of access for inspection they should be charged" … "keep inspection terminals ones out of it for now."): the bold claim is now "Unlimited clock-in terminals", the pricing page adds that the Shop Floor add-on is priced per terminal, and inspection stations are not mentioned until station inspection is built.
- [ ] Add real customer logos, results and quotes, with permission (marked on the home page).
- [ ] Add pricing if you decide to publish it.
- [ ] Add a real domain, `sitemap.xml` and `robots.txt`.

## Future needs

Both of these came out of a shop owner's review of Forge on 2026-12-10. Neither belongs on GitHub Pages: media and articles would inflate the repo and the published site. They wait on proper media hosting.

- **Short product videos.** 10-30 seconds, silent, one task each ("raise an NCR", "try Saturday overtime in a what-if"), hosted on our own site rather than YouTube. At least 1920 wide (Ravi, 2026-12-11), because screen text has to stay readable. Full format notes are in `media/NOTES.md`. Forge's session is cutting clips from its recorded demo flows so they are on hand, and writes them straight into the folder below. ffmpeg with libx264 was installed on 2026-12-11 and the first pair of clips was cut and rejected the same day, on content rather than encoding. The overtime what-if clip is blocked as of 2026-12-11: Ravi's ruling was "find a better scenario", and Forge found that on the current demo data no honest overtime scene exists, because the overtime that recovers a late job makes up to 10 others later. That is a demo-data problem, not an editing one, so don't accept a re-cut that only hides the numbers. The file sitting in `media/clips/` is a rejected take, not an approved one; `media/NOTES.md` has the rule and the history. Clips live in `media/clips/`, which `.gitignore` keeps out of the repo, because everything committed here is published: `.nojekyll` means GitHub Pages serves every file in the branch, so there is no unpublished folder inside the repo.
- **A knowledge centre.** How-to articles for shop users, sitting alongside the videos.

Both must follow the same rules as the screenshots: no real company or customer names, no competitor names, "Sample data" labels kept on screen, and nothing from the Before launch list that we have agreed not to show.
