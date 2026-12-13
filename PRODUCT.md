# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Primary: **presenters and orchestras** (concert series, festivals, orchestras) who are considering booking Brooklyn Wood as a violinist or soloist, and **commissioners** (ensembles, schools, consortiums) who are considering commissioning a new work or buying a score. They are professionals checking her credentials, hearing and watching her work, and then reaching out.

Secondary (not a design priority): students looking for lessons, fans, and press. The contact line still lists lessons.

## Product Purpose
This is the professional website of Brooklyn Wood, a violinist and composer from Fort Langley, British Columbia, now based in Montréal. It presents her as both a performer and a composer, with proof of each, and turns qualified visitors into enquiries. Success means a presenter or commissioner leaves convinced and sends an email about a performance or commission.

## Positioning
She works as a violinist and a composer at the same professional level. She has premieres and commissions (PEI Symphony, a North American trombone consortium, Music on Main, Langley Fine Arts School), published work (Cherry Classic Brass Publishing), and performances as a substitute with the Vancouver Symphony Orchestra and Orchestre de l'Agora. She also crosses genres (classical, jazz, fiddle, electric violin). In 2026 she performed her own violin concerto with the PEI Symphony, so she can be commissioned and booked for the same project.

## Operating Context
- Visitors judge her on recordings (YouTube videos played in a pop-up on the site), her bio and credits, and press coverage.
- Enquiries go by email to brooklynrosewood@icloud.com. There is no form.
- She also publishes on Instagram (@brooklyn_wood_violin), YouTube (@brooklynwoodviolin), and Cherry Classics (the score for *Sketches of Montréal*).
- Jack maintains the site on her behalf. Brooklyn does not edit it.

## Capabilities and Constraints
- Static site on GitHub Pages (repo `jackpatrick889/.github.io`), served at the custom domain brooklynwood.studio (`CNAME`).
- **Binding:** keep the strict Content-Security-Policy. Only the page's own hashed script may run, and only YouTube embeds and thumbnails may load from outside the site. There are no outside fonts, scripts, or trackers, and no forms. Any change to the inline script means updating its CSP hash.
- Currently the whole site is one `index.html`, with plain HTML/CSS/JS, no framework, and no build step. Whether to keep it that way is **undecided**. It is not a binding constraint.
- Sections: About (with Commissions and Awards), Composer (works, with video where available), Violinist (Classical; Jazz, Fiddle & Other), Press, Photos, Contact.
- Terminology: "Composer" and "Violinist" are the two sides of her work. Works are listed by title plus instrumentation.
- Undecided: a concerts/events listing, French-language content, and whether lessons stay in the contact line.

## Brand Commitments
- Name: **Brooklyn Wood**, Violinist & Composer. The monogram is "BW".
- Home: "Fort Langley, British Columbia / Montréal".
- Voice: factual, third-person bio, with credits stated plainly.

## Evidence on Hand
- Bio, commissions (2021–2026), and awards (CMC Pentland Award 2017, CBC Music "30 under 30" 2022, BC Arts Council 2025, Concert Artists International First Prize and Carnegie Hall 2025, Vivaldi International First Prize and Visionary Creativity Prize 2025), all in `index.html`.
- Works list: Sketches of Montréal, In the Meantime, Celadon Waves, Suite No. 1, JAM, Head on the Hill, Vesnianka, Kindred (film score).
- About 18 performance videos on YouTube, in classical and jazz/fiddle/other.
- Press: CBC Music, Langley Advance Times (×2), Vivaldi Competition / WOMCO, Stir.
- Photos: `images/hero.jpg`, `images/portrait.jpg`, `images/about.jpg`, `images/composer.jpg`.
- Absent: testimonials, quotes from presenters, audio-only recordings, an upcoming concerts list, a press kit / downloadable bio. Do not invent any of these.

## Product Principles
1. Serve the person doing the booking: credits, proof, and a clear way to make contact come first.
2. Give equal weight to the violinist and the composer. Neither is a side note to the other.
3. Let the work speak. Recordings and scores are the evidence, so they should be easy to reach and play.
4. Every claim must be real and sourced. Add nothing that isn't hers.
5. Keep the site secure and self-contained. Don't add outside dependencies or tracking.
