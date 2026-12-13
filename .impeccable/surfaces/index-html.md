---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: []
---

# Surface brief: brooklynwood.studio home (index.html)

- **Mode:** Persuade.
- **Audience:** presenters and orchestras booking her as a violinist/soloist, and commissioners of new works. See PRODUCT.md.
- **Job:** make a presenter believe she is equally strong as a performer and as a composer, then send an email enquiry.
- **Proof:** the PEI Symphony commission, with Brooklyn as soloist (2026), CAI First Prize and Carnegie Hall (2025), VSO substitute, the trombone consortium, the Cherry Classics score, the Curtis premiere, and the Vivaldi prizes. All of it is real and already on the site.
- **Constraints:**
  - Strict CSP: add `font-src 'self'` (approved by the user 2026-12-12), and recompute the script hash.
  - Bio text stays verbatim until Brooklyn signs off. The one exception is changing CBC 2021 to 2022.
  - No new images beyond the 4 photos.
  - Single file, plus a fonts/ folder.
  - Fix all 35 critique findings, accessibility first.
- **References:** the user's Dribbble concepts (DELT/Post Malone, Mikhail, Anneq) set the craft bar only.
- **Open decisions:** whether to switch to a domain email address, and whether Brooklyn should choose the featured videos.

## Direction contract

**THESIS:** This is a Swiss concert poster for a violinist-composer, where every shape is abstract notation. Five-line staves set the spacing, circles are noteheads, and bars are stems and barlines. It rejects the dark luxury portfolio and the white classical-musician template with its big serif name.

**OWN-WORLD:**
- **Ground and ink:** unprinted poster paper (cool off-white) and objective black ink in Archivo.
- **Colour:** one signal colour per movement, vermilion for Violinist and cobalt for Composer.
- **Geometry:** solid and outlined circles at fixed notehead sizes, five-line rule groups, and thick vertical bars.
- **Photos:** only ever cropped as circles or half-circle arcs that sit on a staff. Exception: the Photos section shows the four photos as full 2:3 rectangles, because presenters download them for programmes and need the whole frame.
- **Grid:** a visible 12-column hairline grid.
- **Controls:** typographic links and black blocks. A play button is an outlined notehead that becomes solid when struck.

**STORY:** In ten seconds the visitor reads her name, both roles, and three credits as round marks. They hear one featured performance and one featured work, scan the ledgers, then reach a close that asks for a booking or commission and makes emailing effortless.

**FIRST VIEWPORT:**
- At desktop, the name is set vertically up the left edge at full viewport height.
- A five-line staff crosses at mid-height. The portrait sits on it as a large circular notehead, with a stem bar rising from it.
- To the right, three credential noteheads taken from what the bio leads with (VSO and Orchestre de l’Agora substitute; commissions; published by Cherry Classic Brass). Updated 2026-12-12 at Jack's request; do not call the PEI piece a concerto.
- "Violinist · Composer · Montréal" is set on the grid, and a black "Book or commission" block sits on the bottom staff line.
- The inline nav is in the top bar.

**FORM:** Swiss International Style concert-poster wall, fused with the user's own steer: "a cross between the first two, kind of like an abstract sheet music thing". It was the dealt challenger in reroll round 1 (verdict: wins), fused with that round's assigned "Tune book". seed:c7c57cba375cdf96.

**FINISH:** "unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance"


## Revision 2026-12-12 (Jack's direction)
- The three credential noteheads are gone. The bio opens the page: paragraph one in the opening, the rest unfolds in place.
- The opening staff is five pluckable strings (canvas), adapted from Jack's "Resonant Strings" sketch into ink hairlines.
- Featured videos: tried records in sleeves (WebGL vinyl from Jack's "Vinyl Grooves" sketch); Jack preferred the headshots as the main graphic, so the headshot noteheads are back and the video still is attached to the play control instead.
- Photos section has no captions; section spacing tightened.
- With reduced motion, the strings still answer the pointer (never animate on their own).
- About became Honours (portrait, Commissions, Awards).
- Every staff is pluckable; on touch screens scrolling strums them. Every plain circle is a small record that turns with the scroll (labels carry state). `?motion=on` / `?touch=on` preview hooks.
- Honours portrait got its own staff; phone scroll strum made much stronger; tap strums a staff; even 48px spacing around photos on phones.
- Strum strength set between the two earlier versions and scaled to scroll speed; scroll strum on desktop too; rolling-shutter wave drawing. `?touch=on` hook removed.
- Desktop movement heads: summary dropped; title → staff → big record flush right. Feature realigned: photo fills cols 1-5, play still sits on the staff line. Booking headline line-height 1.02.
- Honours renamed Commissions & Awards (title and nav; anchor stays #honours). Nav gets its own row at 861-1180px. Tap rings a staff ~3s with a light haptic.
- Tab icon: round crop of her face from photo1.jpg (images/favicon.png, 96px; images/apple-touch-icon.jpg, 180px).
