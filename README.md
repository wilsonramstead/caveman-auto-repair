# The Caveman Auto Repair — demo site

Single-page demo built by **Wilson Innovations** as an unsolicited pitch piece.
Not an official site for the business. `noindex, nofollow` is set.

- **Business:** The Caveman Auto Repair, auto repair
- **Owner:** Juan (evidenced — Kim M.'s review: "what a great and caring guy Juan, the owner is"; Joe A.: "Thank you Juan and your team!")
- **Address:** 1090 Innovation Ave, Unit A112, North Port, FL 34289
- **Phone:** (941) 564-6329
- **Hours:** Mon–Fri 8:00 AM – 5:00 PM. Sat/Sun closed.
- **Rating at build:** 5.0 from 35 Google reviews
- **Existing website:** none (re-confirmed via Places API at build time — `websiteUri` absent)
- **Wave:** 83 (south file), manifest index 9
- **Built:** 2026-08-28
- **Live:** https://wilsoninnovations.net/caveman-auto-repair/

---

## Tier & design

**Tier 2 — dark glow showpiece.**

Palette: **basalt black + cave-painting ochre + bone.**

| Token | Hex | Role |
|---|---|---|
| `--basalt` | `#0A0908` | page ground |
| `--stone` / `--stone-2` / `--stone-3` | `#131010` / `#1B1614` / `#241D19` | panels |
| `--ochre` | `#B0532B` | cave-painting ochre — earth-rust |
| `--ochre-hi` | `#DE8449` | glow / accent |
| `--bone` | `#EFE6D6` | primary text |

The name is the design brief. The angle is **primal as bedrock strength, read as
premium** — deep basalt ground, ochre earth-rust pigment, bone text. Explicitly
**not cartoon**: no caveman clipart anywhere in the design. The single abstract
motif is a set of five ochre stroke marks (inline SVG) standing in for a cave
tally marking, used as a section opener.

### Palette separation from siblings

Checked by grepping shipped `index.html` custom properties, not from memory:

| Sibling | Their accent | Separation |
|---|---|---|
| `dans-mobile-v-twin` | leather-tan `#cfa367` + chrome | ochre is far darker and redder; no chrome in this build |
| `jrs-speed-shop` | candy-red `#e01f28` + chrome/steel-blue | ochre is earth-rust, not candy; no chrome, no blue |
| `305-finest-detailing` | Miami-teal `#12CBB4` + gold `#F0B429` | no shared hue |
| `gulf-coast-chopperz` | gulf-teal (concurrent wave-83 build) | no shared hue |
| `jdb-auto-body` | chip-orange `#ff5f0a` + silver | **flagged hard in manifest.** `#B0532B` is desaturated brick/rust, not chip-orange; accent text is bone, not silver |
| `1-up-auto-worx` | pixel-green `#00e436` | no shared hue |
| `auto-phix` | cobalt `#1F45CE` | no shared hue |

### Fonts

**Ribeye** (display) + **Cabin** (body). Both live-verified `200` on
`fonts.googleapis.com/css2` at build time, and confirmed loaded in-browser via
`document.fonts.check()`. Ribeye is new to the portfolio — the only prior hit was
`Ribeye Marrow` (a different family) assigned to `two-brothers-upholstery` in
wave 44, which shipped Patua One instead.

**Ribeye legibility tuning.** Ribeye is an ornamented display face with an inline
highlight carved inside every glyph, so it fails if used like a normal heading
font. Rules applied and documented in a comment block at the top of the
stylesheet:

1. Never below `1.5rem` — the inner ornament fills in and the glyph becomes a blob.
2. `letter-spacing >= .02em` — stops one glyph's ornament merging into the next.
3. Title case only; long all-caps runs in Ribeye read as noise.
4. `line-height` 1.08–1.18.
5. Display only — never body, buttons, labels, table figures or phone numbers. Cabin carries all of those.
6. A warm low-opacity `text-shadow` on the dark ground so the ornament reads as carved depth rather than dirt.

The H1 uses an explicit `.l2` block span to hold it at exactly two lines from
390px up; Ribeye's wide advance widths wrapped it to three otherwise.

---

## Content provenance

Every factual claim traces to the manifest or the business's own published
material. No invented facts.

- **Reviews** are verbatim, reproduced character-for-character (validated by an
  automated paragraph-level diff against the manifest). Attributed first name +
  last initial. No dates shown. The aggregate line ("5.0 from 35 Google reviews")
  is never quote-styled.
- **The two roadside stories** are the narrative centerpiece, both quoted in full:
  Geri R.'s belt failure on I-75 (towed in, part ordered, back on the road) and
  Kim M.'s flat tire where the Caveman truck arrived before AAA and Juan refused
  payment. Framed strictly as customer testimony — the site does **not** advertise
  roadside assistance or mobile service as an offering, since neither is evidenced
  as a service.
- **Dealership-switch proof** is the pull-quote: Lorraine's "Glad I made the switch
  from my local Honda dealership to coming here." Exact substring of her review.
- **Service list** (24 items) is transcribed from the shop's own services graphic
  on their Google Business Profile. Listed flat, ungrouped — grouping them would
  have invented a structure the source does not have.
- **Owner's full name and "Owner & Technician" title** appear on the shop's own
  business card photo; the site uses just "Juan" to stay with the manifest.
- **ASE badge deliberately not reproduced.** It appears on the shop's own services
  graphic, but reproducing a third-party certification mark on a demo carries
  needless risk, and the demo does not depend on it. Worth confirming with Juan on
  the call — it is a genuine selling point if current.
- No contact form anywhere. Phone CTAs only (`tel:` links). Texting is not claimed,
  since it is not evidenced.

---

## Images

**All four shipped photographs are the business's own** Google Business Profile
photos, pulled via the Places API and self-hosted under `img/`. No stock, no
Unsplash, **zero collision surface** — the portfolio-wide Unsplash ID dedup grep
(2,818 IDs across `websites/*/index.html`, `websites/*/README.md` and
`templates/*/index.html`) was run before download and re-run before commit; this
build contributes and consumes none.

| File | Source | Notes |
|---|---|---|
| `caveman-shopfront-porsches.jpg` | own GBP | hero + gallery. **License plate blurred** (see below) |
| `caveman-shopfront-sign.jpg` | own GBP | shop sign above the A112 entrance |
| `caveman-waiting-lounge.jpg` | own GBP | customer waiting lounge |
| `caveman-customer-lounge.jpg` | own GBP | coffee bar and merchandise |

All re-encoded with PIL, progressive JPEG, each ≤350KB (309 / 271 / 75 / 66 KB).

### Screening — every photo inspected individually

The profile carries 9 photos, all self-attributed. Only 4 are photographs; the
other 5 are marketing graphics, and all 5 were rejected:

- **Stock-agency watermark (hard reject).** One logo graphic carries a visible
  repeating **Dreamstime** watermark across the artwork. Caught by zooming the
  center of the image. This is exactly the third-party-watermark case the
  foreign-brand rule exists for.
- A washed-out duplicate of the same logo — quality reject.
- A business-card graphic — not a photograph, and it exposes the shop's email
  address, which the demo has no reason to publish.
- A text-only hours poster — not a photograph.
- The services-list graphic — carries third-party Facebook and ASE marks. **Its
  text was transcribed as the service list**, but the image itself is not shipped.

Checks run against the four survivors:

- **Painted-phone check — passed.** Every visible digit on the shop signage in
  both storefront photos reads `941-564-6329`, verified at 3× zoom, matching the
  manifest number exactly. No stale number is displayed anywhere.
- **License plate — one found and blurred.** A readable plate on a car parked in
  the dark left-hand bay of the storefront photo. Redacted with a
  pixelate-then-blur pass (irreversible, not a recoverable Gaussian), and the
  result re-inspected at 4× zoom to confirm the characters are gone.
- **GPS / timestamp watermark screen — clean.** No location, address or timestamp
  overlays on any of the four. The suspected mark in the corner of the sign photo
  resolved to asphalt texture under zoom.
- **Foreign-brand screen — clean.** No third-party company logos, watermarks or
  vehicle wraps. Manufacturer badges on customer cars (Porsche, BMW) are the
  shop's actual customer vehicles and are not third-party *business* branding.
- **Alt text verified against what is actually in each frame.**

---

## Build rules honored

Verified by automated check plus headless-browser measurement at 390 / 768 / 1440px:

- H1 renders **2 lines at 390px** (measured, not estimated)
- **No horizontal scroll** at any of the three widths; zero overflowing elements
- **No touch target under 44px** anywhere on the page
- Reviews grid: **1 column mobile, 2 columns desktop.** Never 3
- **No contact form.** No bottom call bar
- Base image rule includes **`height:auto`** — `img{max-width:100%;height:auto;display:block}`
- Reveal animations are **JS-gated** via a `.js` class on `<html>`; with JS off nothing is ever hidden. `prefers-reduced-motion` respected
- `noindex, nofollow` + DEMO comment in `<head>`
- Open Graph URL and image are absolute
- JSON-LD `AutoRepair` with address, hours and aggregate rating
- Exactly **one** footer credit → https://wilsoninnovations.net
- US spellings throughout

---

## Call notes for Wilson

- **Alvarez Towing referral pipeline — the B2B nugget.** Geri R.'s review states
  Alvarez Towing picked her up, *recommended Caveman*, and delivered her straight
  there within about 30 minutes. So a towing company is actively feeding Juan
  work. Worth asking how much of his book comes in that way, and whether he wants
  a page that converts those tow-in arrivals. **This is a conversation opener, not
  a claim** — the site never states or implies a partnership. The only place
  Alvarez appears on the page is inside Geri's verbatim quote, which is her words.
- **He has no website at all.** Re-confirmed at build. Re-check once more before
  dialing.
- **Two roadside rescue stories are his best marketing asset and he is not using
  them.** The Kim M. story in particular — stopping unprompted for strangers,
  fixing the tire, refusing payment — is the kind of thing no competitor can copy.
  It is the emotional center of the demo; lead the call with it.
- **Dealership-switch angle.** Lorraine left a Honda dealership for him, and
  "never feel ripped off" language shows up more than once. That is the wedge
  against dealership service departments in North Port.
- **Young shop with growth appetite** — 1090 Innovation Ave is the new tech-park
  corridor, and the review book is fresh (1–5 months at enrichment).
- **Ask about ASE certification** — the badge is on his own services graphic but
  was deliberately left off the demo. If it is current, it belongs on the real site.
- Ask whether he wants the mobile/roadside capability advertised. He clearly has a
  service truck, but it is not listed as a service, so the demo stays silent on it.

---

*Demo built 2026-08-28 · Wave 83 · Wilson Innovations*
