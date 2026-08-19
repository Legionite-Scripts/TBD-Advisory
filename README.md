# TBD Advisory Limited — "Meridian"

A second advisory site. Same purpose and information architecture as
questsandsolutions.org — rebuilt with a different name, a different mark, a
different visual language, different typography, and fresh copy throughout.

**The name is a placeholder.** "TBD" appears in the page title, the nav and
footer lockups, the social meta tags, the hero paragraph, and the copyright
line. Search the file for `TBD` to find all eight.

## Files

```
index.html      the entire site — no build step, no framework
assets/
  og-image.png          1200×630 social preview
  apple-touch-icon.png  180×180
  favicon.png           64×64
  mark.png              512×512 transparent
```

## The mark

An open trajectory: a solid origin node sitting on a ground line, an arc, and an
open ring where it lands. It is the Corridors diagram from the page compressed
into a mark — capital leaving somewhere definite and arriving somewhere not yet
closed.

It deliberately shares nothing with the Quests & Solutions hexagon:

| | Q&S mark | TBD mark |
|---|---|---|
| Form | closed polygon | open path |
| Geometry | straight edges | single curve |
| Composition | concentric, centred | asymmetric, diagonal |
| Symmetry | six-fold rotational | none |
| Weight | uniform hairline | solid fill + two stroke weights |
| Feeling | enclosing, static | directional, in motion |

Drawn inline as SVG in both lockups, so it recolours with the theme. `assets/`
carries raster copies for anywhere SVG will not go.

## Design system

| Role | Value |
|---|---|
| Night (hero, strips, corridors, footer) | `#0E1726` |
| Chalk (body sections) | `#E9EAE6` |
| Ink (text on chalk) | `#131619` |
| Petrol (accent) | `#0F6F6C` / `#4FA9A4` on dark |
| Up / down | `#3E9B76` / `#C4574A` |
| Display | Bricolage Grotesque |
| Body | Newsreader (serif) |
| Data / labels | IBM Plex Mono |

Deliberately inverted from the original: sans display over serif body, light
sections over a dark frame, teal instead of gold.

## The market strip

`MARKET.endpoint` points at the **qs-markets Cloudflare Worker** — the same
deployment that backs the questsandsolutions.org reel, source in
`quests-and-solutions/worker.js`. It fronts Yahoo's chart endpoint (which sends
no CORS headers), normalises the payload, and caches for five minutes, so a busy
page costs one upstream call rather than many. It returns:

```json
{
  "updated": "2026-08-19T15:19:59Z",
  "delayed": true,
  "sources": ["Yahoo"],
  "quotes": { "DJI": { "label": "Dow Jones", "price": 53594.13,
                       "changePct": -0.33, "ok": true } }
}
```

Which levels appear, and in what order, is `MARKET_INSTRUMENTS` in the script
block — home market first, then London, New York, continental Europe, and the
Asian sessions. The same Worker also carries FX (`USDNGN`, `EURUSD`, `USDJPY`,
`GBPUSD`, `USDCNY`, `USDCAD`, `AUDUSD`, `USDCHF`, `EURJPY`, `GBPJPY`,
`EURGBP`) — add a key to that list to have it show.

Figures are never simulated, interpolated, or carried over from a previous
session. A symbol the Worker cannot source comes back `ok:false` and is skipped,
so an outage shortens the strip rather than showing a stale level. NGX ASI is in
the list and currently resolves `ok:false` — Yahoo retired `^NGSEINDX` and there
is no free public feed at present; it will reappear on its own if a source
returns. If the whole request fails, the strip stays empty and the note reads
"Indicative · data unavailable".

The footer already carries the indicative/delayed/not-investment-advice
disclaimer that displaying market data requires.

## The clocks

Nine meridians: Lagos, London, Dubai, New York, Singapore, Mumbai, Shanghai,
Seoul, Tokyo. Read from the visitor's own device clock and converted per IANA
zone via `Intl.DateTimeFormat`. No network call, no licence, nothing fabricated.
The dot lights up when a city is inside working hours (08:00–18:00 local,
weekdays). Add or remove a city by editing the markup in `#clockTrack` — the
zone is the `data-tz` attribute, and Mumbai's is `Asia/Kolkata`.

## The drifting strips

Either strip row auto-scrolls when its contents are wider than the space they
have — always true of the market row, and true of the clocks on a phone. The
lane clones its set once and drifts by exactly one set-length, so the loop has
no seam; speed is constant (`DRIFT_PX_PER_SEC`, 32px/s), so a longer strip
scrolls for longer rather than faster. Hover or touch holds it. A lane whose
contents fit stays perfectly still. Visitors who ask for reduced motion get a
static lane they can scroll by hand instead.

## Before publishing — needs your confirmation

1. **Stat figures.** `20+ / 15+ / 60+` are carried from the original site as I
   read them. Verify all three, and the labels.
2. **The name.** `TBD` throughout, with `Advisory Limited` kept as the entity
   descriptor. Replacing it means editing the eight occurrences and re-running
   the asset generation for the wordmark on the OG card.
3. **Email, phone and domain.** `info@tbd.example` uses the IANA-reserved
   `.example` TLD, so it cannot accidentally reach a real inbox. The `+234`
   number and the `https://tbd.example/` canonical and Open Graph URLs are
   placeholders too.
4. **Office address.** Currently just "Lagos, Nigeria".
5. **All body copy** is newly written. It is written to be true of the firm as
   positioned, but it is my drafting, not theirs — read it as a draft.
6. **The `$200M` figure** was commented out on the original site, so I have
   deliberately not reintroduced it.
7. **OG card typeface.** Rendered with DejaVu Sans Bold as a stand-in, since
   Bricolage Grotesque could not be fetched in the build environment. Regenerate
   it with the real face before the link gets shared widely. The mark itself
   is vector-accurate — only the wordmark is substituted.

## Deploying

Static single file. Cloudflare Pages, same as the existing site: new repo,
connect it, build command empty, output directory `/`. Add a `CNAME` file if
it goes on a custom domain.
# TBD-Advisory
