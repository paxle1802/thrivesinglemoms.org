# thrivesinglemoms.org

Single-page static site for **Thrive Single Moms**, a 501(c)(3) nonprofit in Redlands, California. Built 2026-08-19 with the organisation's consent (Karen Kamenwa, officer of record, by phone on 2026-08-19).

No build step, no framework, no external requests. `index.html` plus one stylesheet. The organisation can open the file and edit the words.

## Deploy — GitHub Pages

1. Push to the default branch.
2. Settings → Pages → Source: **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. The site is live at `https://<owner>.github.io/<repo>/`.
4. **Only after `thrivesinglemoms.org` is registered**, add a `CNAME` file containing `thrivesinglemoms.org`, then set the custom domain in Settings → Pages. Adding `CNAME` before the domain exists makes Pages redirect to a hostname that does not resolve, which takes the live site down.

DNS at the registrar, once the domain is registered:

```
A     @     185.199.108.153
A     @     185.199.109.153
A     @     185.199.110.153
A     @     185.199.111.153
CNAME www   <owner>.github.io
```

`.nojekyll` is present so files starting with `_` are served as-is.

## Every claim on the page, and where it came from

Nothing here was invented. Sources are the organisation's own former website (Internet Archive captures of `thrivesinglemoms.org`, 2018–2021) and *Redlands Community News* coverage (2019, 2020).

| On the page | Source |
|---|---|
| Created by single moms, for single moms | the org's own description |
| Weekly food distribution | org description / press |
| Community closet of women's clothing | org description |
| Workshops: parenting, budgeting / financial security, homeownership, healthy relationships | org description / press |
| Community dinners where newcomers learn what help is available | press |
| Empower · Engage · Equip | the org's own former programme pages (`/empower-program`, `/engage-program`, `/equip-program`) |
| Retreats and annual events | archived event pages (annual 5K, ThriveGiving, retreats) |
| Founded in Redlands in 2016 by Brandi Dailey, single mother of three | press |
| 501(c)(3) | IRS Business Master File, subsection 03, status 01 |
| (909) 253-5294 · P.O. Box 9956, Redlands, CA 92375 | the org's own "Get In Touch" block, archived 2020 |

**Deliberately absent:**

- **No EIN.** Requested by the client.
- **No photographs.** We have none the organisation owns and has cleared. Stock imagery would misrepresent the org, so the page is typographic instead.
- **No statistics.** No participant counts, years-of-service figures or programme totals, because none are verified. Do not add them to fill space.
- **No contact form.** A static page cannot receive one; a form that silently discards messages while thanking the sender is worse than no form. Phone and mailing address instead.
- **No donate link.** Not yet confirmed whether the org takes online donations or where it would point.
- **No email address.** The org's published address `thriveoutreach@thrivesinglemoms.org` died with the domain. A new mailbox goes on only after it exists and its credentials belong to the organisation.

## Open questions for the organisation

To be answered before handoff. None may be guessed:

1. What is running **right now** (2026)? The programme descriptions come from 2018–2021 material.
2. Is Thrive **independent of The Blessing Center**? It launched in 2016 under that organisation's fiscal sponsorship before receiving its own exemption.
3. Is **Hannah's House** a Thrive programme or a separate organisation? It appears alongside Thrive in press coverage and is currently not mentioned on the page.
4. Which address is current — IRS records show `2 W Olive Ave, 92373`; the most recent filing shows `2 W Olive St, 92374`. The page uses only the P.O. box, which avoids the conflict but may not be what visitors need.
5. Is `(909) 253-5294` still the right number?
6. Photographs the organisation owns and wants published.
7. Leadership names for an "our team" section, if wanted.
8. Donations — do they take them, and through what?

## Handoff checklist

The domain and this repository belong to Thrive Single Moms. At handoff, all seven:

1. Registrar name and login path
2. Exact expiry date and renewal cost — into **their** calendar
3. EPP / auth transfer code
4. Full DNS record set (the A records and `www` CNAME above, plus any MX)
5. This repository — transferred, or a static export
6. Named person at the organisation who holds the login
7. Auto-renew decision, stated explicitly in writing

⚠️ **No catch-all email on this domain, ever.** `thriveoutreach@thrivesinglemoms.org` was the organisation's publicly published contact address for years and is still printed in third-party profiles. Mail sent there by donors and agencies must not land with anyone but the organisation. The only mailbox created is the officer's, and its credentials go to her.
