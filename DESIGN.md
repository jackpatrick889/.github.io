---
name: Brooklyn Wood
description: Violinist and composer. A Swiss concert poster set as abstract sheet music.
colors:
  paper: "#eff0f1"
  ink: "#0d0d0c"
  ink-2: "#52555a"
  violinist-red: "#c82916"
  composer-blue: "#1e3fc2"
  hairline: "rgba(13, 13, 12, 0.9)"
  grid-line: "rgba(13, 13, 12, 0.075)"
typography:
  display:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "min(6rem, 6.6vw)"
    fontWeight: 850
    lineHeight: 0.82
    letterSpacing: "-0.04em"
  headline:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "clamp(3rem, 7.2vw, 6rem)"
    fontWeight: 800
    lineHeight: 0.88
    letterSpacing: "-0.035em"
  roles:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "clamp(2.6rem, 4.6vw, 4.25rem)"
    fontWeight: 800
    lineHeight: 0.98
    letterSpacing: "-0.03em"
  title:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "clamp(2rem, 3.4vw, 3.25rem)"
    fontWeight: 800
    lineHeight: 0.98
    letterSpacing: "-0.025em"
  ledger-head:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 750
    lineHeight: 1.2
    letterSpacing: "0.03em"
  body:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 400
    lineHeight: 1.6
    fontFeature: "tnum"
  lead:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 500
    lineHeight: 1.45
  meta:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 400
    lineHeight: 1.45
  label:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "0.8125rem"
    fontWeight: 650
    lineHeight: 1.3
    letterSpacing: "0.05em"
  email:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "clamp(1.5rem, 2.7vw, 2.375rem)"
    fontWeight: 800
    lineHeight: 1.15
    letterSpacing: "-0.02em"
rounded:
  none: "0px"
  notehead: "50%"
spacing:
  unit: "12px"
  staff: "48px"
  gutter: "24px"
  edge: "clamp(20px, 3.4vw, 48px)"
  bar-height: "64px"
  section-top: "120px"
  section-bottom: "144px"
components:
  block:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.paper}"
    rounded: "{rounded.none}"
    padding: "0 24px"
    height: "52px"
  block-hover:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
  block-line:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "0 24px"
    height: "52px"
  block-line-hover:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.paper}"
  text-link:
    textColor: "{colors.ink}"
    height: "44px"
  play-disc-violinist:
    textColor: "{colors.violinist-red}"
    rounded: "{rounded.notehead}"
    size: "72px"
  play-disc-violinist-struck:
    backgroundColor: "{colors.violinist-red}"
    textColor: "{colors.paper}"
  play-disc-composer:
    textColor: "{colors.composer-blue}"
    rounded: "{rounded.notehead}"
    size: "72px"
  play-disc-composer-struck:
    backgroundColor: "{colors.composer-blue}"
    textColor: "{colors.paper}"
  play-still:
    width: "216px"
    rounded: "0px"
  ledger-row:
    typography: "{typography.body}"
    height: "84px"
  ledger-row-notehead:
    backgroundColor: "{colors.ink}"
    rounded: "{rounded.notehead}"
    size: "56px"
  top-bar:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    height: "{spacing.bar-height}"
  now-playing:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    width: "480px"
---

# Design System: Brooklyn Wood

## Overview

**Creative North Star: "The Abstract Score"**

The site is a Swiss concert poster printed on cool, unprinted paper, where every shape is a piece of notation. Five-line staves set the spacing, circles are noteheads, and thick black bars are stems and barlines. Her name runs up the left edge like a poster's spine; her portrait sits on the staff as the biggest notehead on the page; credits, recordings and works are smaller noteheads on ruled rows. The page ends on a final double barline.

Black ink does almost all the work. Two signal colours mean one thing each: vermilion is the Violinist, cobalt is the Composer. Photos are cropped to circles everywhere except the Photos section, where presenters need the whole frame. It rejects the dark luxury portfolio and the white classical-musician template with a big serif name.

The whole site is one `index.html` with inline CSS and one inline script, a self-hosted Archivo font in `fonts/`, and four photos in `images/`. A strict Content-Security-Policy is part of the design, not an afterthought.

**Key Characteristics:**
- Cool paper, black ink, one signal colour per movement.
- Spacing is counted in staff spaces (12px).
- Circles are noteheads; square black blocks are controls.
- A faint, visible 12-column grid behind the opening and the close.
- One opening motion: the staff is ruled, then the notes land on it.

## Colors

Paper and ink, with two signal colours that each belong to one side of her work.

### Primary
- **Violinist Red** (#c82916): the Violinist section's dot, its play disc, its row rings and playing state, the VSO credential notehead, and the docked player's dot. Paper text on red passes at 4.9:1.

### Secondary
- **Composer Blue** (#1e3fc2): the Composer section's dot, play disc, rings and playing state, and the player's dot when a work plays. It is also the focus outline for the whole site (3px, offset 3px).

### Neutral
- **Paper** (#eff0f1): the ground of every surface, the bar, the player and the paper-filled noteheads.
- **Ink** (#0d0d0c): all type, blocks, stems, barlines, thick 3px section rules and solid noteheads.
- **Ink 2** (#52555a): secondary text only (meta lines, the location label, footer, hover on text links). 6.6:1 on paper.
- **Hairline** (ink at 90%): staff lines and 1px rules between rows.
- **Grid line** (ink at 7.5%): the 12-column background grid, nothing else.

### Named Rules
**The One Colour Per Movement Rule.** Red appears only in the Violinist movement and blue only in the Composer movement (blue's one shared job is the focus ring). About, Press, Photos and Contact are black and paper. There is no third colour.

## Typography

**Font:** Archivo variable (weights 100 to 900), self-hosted in `fonts/` as two files (latin and latin-ext), with Helvetica Neue, Helvetica, Arial as fallback. One family does everything; contrast comes from weight, size and case. Numbers are tabular site-wide.

### Hierarchy
- **Display** (850, up to 6rem, line-height 0.82, -0.04em, uppercase): the name only, set vertically up the left edge on desktop and horizontally on phones.
- **Roles** (800, 2.6 to 4.25rem, 0.98, -0.03em, uppercase): "Violinist" and "Composer" in the opening, each led by its colour dot.
- **Headline** (800, 3 to 6rem, 0.88, -0.035em, uppercase): section titles, led by a dot. The contact headline is slightly smaller (2.5 to 5.5rem), capped at 14ch and balanced.
- **Title** (800, 2 to 3.25rem, 0.98, -0.025em, sentence case): the featured piece in each movement.
- **Ledger head** (750, 1.125rem, 0.03em, uppercase): list headings such as Classical, Commissions, Awards.
- **Lead** (500, 1.125rem, 1.45, max 34ch): the one sentence beside a section title.
- **Body** (400, 1.0625rem, 1.6, max 68ch): the bio and row titles (row titles at 700).
- **Meta** (400, 0.9375rem, 1.45, Ink 2): the line under a title, counts, captions.
- **Label** (650, 0.8125rem, 0.05em, uppercase): the location line under the roles and the footer. Never above a heading.
- **Email** (800, 1.5 to 2.375rem, -0.02em, 3px underline): the address in the close.

### Named Rules
**The Titles-In-Italics-Without-Italics Rule.** Work titles are wrapped in `<i>` or `<em>` for meaning but set upright in ledger rows; in running bio text they stay italic.

## Layout

- **Staff space:** one unit is 12px. A five-line staff is 4 units tall (48px). Section spacing, gutters and component gaps are multiples of the unit; only small offsets inside the bar and nav (4 to 10px) fall between.
- **Container:** max 1440px, centred, with a side edge of 20 to 48px (scales with width).
- **Grid:** 12 columns with a 24px gutter. It is drawn as faint hairlines behind the opening and the contact close.
- **Bar:** a sticky top bar, 64px tall on desktop. The script measures the real bar height and writes it to `--bar-h`, so anchor links land below the bar at every width.
- **Sections:** 96px above, 108px below (72px each on phones), each closed by a 3px ink rule. Section header: title and lead on one baseline over a 1px rule, then 60px to the content.
- **Opening:** the vertical name holds columns 1 to 2 and stays pinned to the bottom of the screen while the bio is open. Roles sit in columns 3 onward, the five strings cross columns 3 to 12, the portrait sits on them at the right, and the bio's first paragraph fills columns 3 to 7 below.
- **Two-column movements:** the featured headshot sits in columns 1 to 5, its text and play still in columns 7 to 12. Ledgers are two lists side by side (6 columns each); Commissions & Awards puts its two lists beside the portrait.

### Breakpoints
- **Above 1100px:** full poster. Name vertical, portrait 300 to 432px.
- **1180px and below:** the nav takes its own row under the name and button. **1100px and below:** tighter nav, portrait 240 to 320px, bio in columns 3 to 8, Commissions & Awards lists stacked.
- **860px and below (phones):** one column. The name turns horizontal; the bar becomes two rows, with the section nav as a scrolling row under a hairline that fades out on the right as a "more" cue. The portrait shrinks to 168px on strings that run full width; the bio's first paragraph is cut to five lines until it is opened. Photos go two across. The player docks full-width to the bottom.
- **400px and below:** the header tightens to stay on one row down to 320px: the brand dot is hidden, the name and the "Book or commission" block get smaller.

## Elevation & Depth

The page is flat paper. Depth comes from ink weight: 1px hairlines between rows, 3px rules between sections, solid black stems and blocks.

**Shadow Vocabulary:**
- `0 18px 40px -18px rgba(13, 13, 12, 0.45)`: the docked player only, because it floats over the page.
- `0 0 0 4px <signal colour>`: not a shadow but a ring, drawn round a row's notehead on hover and while it plays.

### Named Rules
**The Only One Floats Rule.** The docked player is the one object that sits above the paper. Nothing else gets a shadow.

## Shapes

Two shapes only. Circles (50%) for noteheads, photo crops, dots and play discs. Square corners (0px) for blocks, the bar, the player and the Photos rectangles. Stems are 16px solid ink bars (10px on phones). The close ends on a final barline: a staff, a 3px bar and a 12px bar.

Photos are circles: on the strings with a stem in the opening, as large noteheads in the two features, and beside Commissions & Awards. The Photos section is the single exception: full 2:3 rectangles with no captions, so presenters can download the whole frame.

## Components

### Staff
Five hairlines, one staff space apart, 49px tall. Always decorative (`aria-hidden`). The close uses one for the final barline.

### Strings (every staff)
Every staff on the page (the opening, both featured pieces, the Commissions & Awards portrait and the final barline) is drawn on a canvas as five strings. Moving the pointer across a line plucks it: the line bends (at most 5px), briefly takes the movement's colour (Violinist Red by default, Composer Blue in the Composer section), and settles in about two seconds. Tapping or clicking a staff strums all five lines and lets them ring for about three seconds (a slower fade than any other pluck); it also sends a light buzz to the phone where the phone allows it (the Vibration API on Android; on iPhone with iOS 18 or later, the light tick a switch control gives, from a hidden switch). Starting a scroll on a staff does not count as a tap. On every screen, scrolling a staff past a reading line 40% down the screen strums it, harder the faster you scroll (from about 3px to at most 9px of bend). After the first instant of a pluck the string is drawn as a phone camera films a guitar string: the rolling shutter turns the vibration into slow waves (about 150px long) crawling along the line, fading with the note. When the page opens, the opening strings are ruled left to right and strummed once; opening the full bio strums them again. With reduced motion the strings never move on their own (no opening strum, no scroll strum) but still answer the pointer. Without JavaScript a plain CSS staff shows instead.

### Records (every plain circle)
Every circle that isn't a photo or a play button is a small record: grooved ink vinyl, a label, and a paper spindle hole, with a two-band light sheen. That covers the brand mark, the role and section dots, the nav markers, the Play markers on rows, the bio and "Show more" toggles, the player's dot and the empty "no recording" notehead. The label carries state: paper at rest; ink (or the movement's colour) when current, open or played. All records turn together as the page scrolls (0.6° per pixel, clockwise going down). With reduced motion they stay still.

Preview hook: adding `?motion=on` to the address shows the motion even on a computer set to reduce motion.

### Movement heads (Violinist, Composer, desktop)
On desktop the Violinist and Composer heads carry no summary line. The title sits on the left; a five-line staff (pluckable like every other) runs out of it into a large record, 1.5 times the title size, flush with the right edge, with a label in the movement's colour. The record turns with the scroll. On phones the head keeps its small record before the title and the summary below it.

### Featured pieces
Each movement leads with one featured piece: a headshot cropped as a large circle notehead with a 16px stem, sitting on its own staff, with the title and details to the right. On desktop the headshot fills columns 1 to 5 (at most 560px) and the staff leaves its centre and runs straight into the play still, which sits exactly on that line: title and details above it, the second link below, all starting at column 7. Every main photo (hero, both features, Commissions & Awards) has a staff running out of the circle's centre. On phones the staff runs from the circle's centre to the right edge, the stem stops level with the circle's edge (12px wide), and the photo keeps 48px clear above and below.

### Play control with still
The featured play control carries the video's own still (YouTube's largest frame grab, falling back to the next size): a 216px 16:9 frame (168px on phones), greyscale at rest, held in a 1px hairline frame 5px out. The 56px play notehead sits on its centre: paper with a ring in the movement's colour, filling solid on hover and once played, while the still turns to colour. The feature's staff runs into the still's left edge.

### Bio
The bio opens the page: its first paragraph in the opening, with a "Read the full bio" toggle (outlined circle that fills when open, `aria-expanded`) that unfolds the other two paragraphs in place. Without JavaScript all three paragraphs show and the toggle stays hidden. The wording is Brooklyn's own: change it only with her sign-off.

### Noteheads and stems
- **Portrait notehead:** a circle-cropped photo on a staff, with a 16px stem rising from (or hanging off) its edge.
- **Section dot:** a record 0.62em wide before each section title; red label for Violinist, blue for Composer, paper elsewhere.

### Blocks (buttons)
Square black blocks, 52px tall (44px in the bar), 24px side padding, weight 750. Hover inverts to paper with an ink border. The **line** variant is outlined and fills black on hover. Used for "Book or commission", "Write an email", "Copy address" and the score link.

### Text links
Weight 700 with a 2px underline drawn as a border, at least 44px tall, often with a small inline-SVG arrow. Hover turns them Ink 2. In the opening, "Hear her play" sits beside the Book block on a 1px hairline.

### Play disc
A 72px outlined notehead (3px ring in the movement's colour) with a play triangle. Hover, playing and played all fill it solid ("struck"); hover also grows it to 106%.

### Ledger rows (recordings and works)
A 56px notehead thumbnail, title and meta, and a "Play" label ending in a small outlined circle. Rows are at least 84px tall over a 1px hairline. States:
- **Rest:** thumbnail greyscale.
- **Hover:** thumbnail in colour, title underlined, notehead ringed 4px in the movement's colour.
- **Playing:** ring stays on, the small circle fills with the movement's colour.
- **Played:** thumbnail stays in colour, the small circle fills ink.
- **No recording ("rest"):** an empty outlined notehead and no Play label.

Long lists fold after six rows behind a "Show N more" toggle with a hollow circle that fills when open.

### Commissions, awards and press lists
Year in a fixed 4.5ch column, then the name in bold and detail in meta, each row over a hairline. Press rows add the headline and an arrow that nudges up and right on hover.

### Docked player ("now playing")
Not a modal. A 480px paper panel with a 2px ink border docks bottom-right (full-width bottom on phones): a coloured dot, the piece's title (the "Now playing" words are visually hidden), a 44px close button, the 16:9 YouTube frame, and a 44px "Watch on YouTube" link. Esc or the close button stops the video and returns focus to the row that started it.

### Top bar
Paper bar with a 1px hairline: the BW mark (dot and name), the section nav, and the Book block. Each nav link has a small hollow circle that fills for the section you are reading (red on Violinist, blue on Composer, ink elsewhere).

### Motion
One opening sequence, only when the visitor allows motion: the strings are ruled from left to right (0.9s), the portrait lands from 36px above (0.7s, from 0.3s), the strings are strummed (0.85s), then the stem rises (0.6s, from 0.85s). The bio unfolds over 0.55s.  All use one curve, `cubic-bezier(0.16, 1, 0.3, 1)`. The player slides up 24px when it opens (0.45s). Hover changes are 0.2s colour fades.

With reduced motion on, nothing animates: the page appears already composed, anchor scrolling jumps instead of gliding, and the player appears without sliding. Without JavaScript the opening also shows fully composed.

## Do's and Don'ts

### Do:
- **Do** set section spacing, gutters and component gaps in multiples of the 12px staff space.
- **Do** use red only for Violinist and blue only for Composer (plus blue for focus outlines).
- **Do** crop photos as circles sitting on a staff, except in the Photos section (2:3 rectangles).
- **Do** add a recording by copying one existing row in `index.html` and changing the YouTube address in both places, the title and the meta line (the comment above the Violinist section explains it).
- **Do** keep every tap target at least 44px tall.
- **Do** list works by title plus instrumentation.
- **Do** recompute the `sha256` in the Content-Security-Policy whenever the inline script changes by even one character, or the script stops running.
- **Do** keep fonts self-hosted in `fonts/`; the policy allows fonts only from this site (`font-src 'self'`).

### Don't:
- **Don't** add eyebrows or kickers (small uppercase labels above a heading). Section titles stand on their own.
- **Don't** add credits, quotes, testimonials, dates or prizes that are not already hers and sourced.
- **Don't** change the bio text until Brooklyn signs off on the change.
- **Don't** load anything from outside the site except YouTube embeds and thumbnails: no web fonts, scripts, trackers, analytics or forms.
- **Don't** add a third signal colour, gradients, or shadows (the docked player is the only floating object).
- **Don't** round the corners of blocks, the bar or the player; only noteheads are round.
- **Don't** add new photos beyond the four in `images/` without a new decision.
