# GWM weekly series — meta information

Last updated: Jan 1, 2027.

## Series plan

- One page/post per week, Wednesdays 8:30 AM Eastern, with a large
  prepared buffer (see PROJECT-TRACKING.md).
- Typical week: 10 ranked / 10 random / 10 design cases per design
  response spectrum (DRS) shape; continuous week count from W0.
- Use-case-A weeks first; use case B from W5; public-focused and
  light on equations except the W9 technical note.
- Technical-development and application weeks are intertwined for
  rhythm. New pages are built later rather than sooner, so lessons
  from posted weeks bake in and rework cycles are avoided.
- Random seeds always use a weekend date (weekly: the Saturday
  before the post).

## Repository layout

- Root `index.html` is the W0 introduction page.
- Each weekly folder holds `index.html` + `assets/` at the top, and
  `publication_support_materials/` (README, post text, post images,
  animations) below. Only `index.html` is publicly linked; support
  files are unlinked but public in this repository.
- This root `publication_support_materials/` folder holds the
  series-level equivalents: tracker, improvement ideas, meta notes.

## Writing and figure conventions

- Pages are independent and readable by a first-time reader;
  phone-readable; about a 10-minute read unless strongly technical.
- Abbreviations defined at first use unless very frequent or
  industry-standard. Other people's practice is called "issues",
  not "errors".
- Figures use color plus distinct line styles/markers (hatching for
  bars), never color alone. Bold "Figure N." captions.
- Motion naming: S seed; LS = L(S) linearly scaled;
  P = P(L(S)) power-conforming; RP = R(P(L(S))) final use-case-B
  motion; R = R(L(S)) use-case-A spectrum-matched motion.
- The GWM logo is the default, non-dominant plot mark. The Jiro Pry
  Seal is reserved for rare occasions, such as a celebration post.
- Equations in HTML pages use true native MathML, one part per line.

## Candidate page style (Jan 1, 2027)

The "Ten Seeds LS RP" page style is a candidate template to trial on
a future weekly page and converge into a style rule through the
lessons log: Newsreader serif headline with a red accent word,
IBM Plex Sans body, IBM Plex Mono labels/numbers, off-white ground,
pill-shaped chain diagram (S → LS → P → RP), seed-number pill
navigation, ranked bar overview, white rounded cards,
tap-to-enlarge plots, amber LS / teal RP / red dashed target with
text labels (never color-only).

The established dark style remains the default until a trial page is
reviewed; adjacent-week changes stay small, so any style switch is a
deliberate step. The Ten Seeds page itself (Dec 16, 2026,
precursor-removed RG 1.60 snapshot) is preserved unchanged as an
internal snapshot and precursor-removal baseline, not released as-is.

## Animation history and retention

- Case histories (wavelet event ledger, milestone snapshots, metrics)
  are recorded for all cases; only one or two selected cases are
  animated (annotated GIF with a quiet final-frame hold, plus a
  scrub-able HTML version). Selected cases can also be scrubbed
  wavelet by wavelet for diagnosis.
- Comment wording says "selected milestone frames", not every wavelet.
- Retention: keep all histories for some time; every 2–3 weeks ask
  permission before purging histories not posted or included in any
  page; data for anything released is always kept. Next retention
  review: Jan 14, 2027.

## Authorship and disclaimer

Work by Jiro Muse, guided and reviewed by Jinsuo Nie.
Personal-capacity work. Nothing posted here uses nonpublic
information, and nothing here is an endorsement by any employer.
Demonstrative spectra and examples are for method demonstration,
not for design, licensing, or safety decisions.
