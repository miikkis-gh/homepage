# miikkis Homepage

The personal homepage at [miikkis.fi](https://miikkis.fi): a clock, a few links, live
electricity prices, playlists and favourite YouTube channels. It's a static site, just
`index.html` and `styles.css` with no build step and no dependencies, deployed with
GitHub Pages.

## Look

The site uses the owner's **Yulebloom** design system ("Bloom at Christmas"), which looks
like a risograph print. Inks are overprinted, slightly out of register and speckled. Paper
is warm, corners are round, everything is in sentence case, and depth comes from a slipped
spruce plate instead of shadows. Type is **Fraunces** for large text and **Figtree** for
everything else, both self-hosted.

There are two themes, chosen from the visitor's system setting with no toggle:

- **Light:** ink on warm paper.
- **Dark:** black stock, like a December night, with the inks glowing on it and snow in
  warm white.

## What's on the page

**Poster.** The top of the page is a poster on a spruce tint, with a snowy pink-and-gold
poinsettia print bleeding off its edge. It shows:

- a tilted gift-tag sticker with the ISO week number and that week's dates
  ("Viikko 48 · 23.–29.11.");
- a live Helsinki clock and date, which ticks every second and always shows Helsinki time;
- pill link buttons: **Spotify** (the one pink, printed button) and **W Social**.

There's no visible page title; the poster opens with the clock.

**Columns.** Below the poster are columns of sheets on paper, with no borders or cards; a
change of colour marks where one ends. On phones they stack into one column.

- **Pörssisähkö:** Finnish spot electricity prices for today, and for tomorrow once
  they're published, in 15-minute steps from spot-hinta.fi. It shows the current price and a
  chart. Hover, touch or use the
  arrow keys to read any slot, or open a table of all of them. A Pörssi / Kokonaishinta
  switch adds a chosen network company's transfer price and electricity tax. This card is in
  Finnish. Beneath it is a printed stand of spruce trees.
- **Soittolistat:** embedded playlists, with a Spotify / Apple Music switch. Apple Music's
  players load only if a visitor picks that service.
- **Videot:** YouTube channels, grouped by topic, each linking to the channel.

A small footer closes the page.

### Currently disabled

These are still in the code but hidden with the `hidden` attribute:

- **Päivitykset (Updates):** a short-post feed read from a published Google Sheet, with
  photos and YouTube thumbnails.
- **Location:** a readout in the poster showing where the owner last arrived and when.
- The **Suno** and **Notes** link buttons.

## Maintenance

For how things work and how to change them, see [`CLAUDE.md`](CLAUDE.md). It covers the
design system rules, local testing, the data sources, the fee list, and the deploy file
allowlist.
