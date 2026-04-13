# Lexicon

**Typographic mood boards generated from a feeling.**

Type any word &mdash; a feeling, aesthetic, concept, or random noun &mdash; and Lexicon returns a curated set of font pairings that match its mood.

## How it works

Lexicon uses a two-stage semantic pipeline to map arbitrary English words to typographic moods:

1. **Local tag activation.** The query is first checked against a library of ~45 attribute tags (`hot`, `gothic`, `minimal`, `romantic`, etc.). Each tag has a set of signal words that indicate it.
2. **Dictionary + Datamuse enrichment.** If the query isn't an obvious mood word, the app fetches:
   - [`dictionaryapi.dev`](https://dictionaryapi.dev/) &mdash; full definitions across all parts of speech
   - [`api.datamuse.com`](https://www.datamuse.com/api/) &mdash; trigger words, common adjectives, synonyms, and antonyms
3. **Antonym stripping.** Explicit antonyms from both sources are removed from the scoring text so `hot` never scores against `cold`.
4. **Tag scoring.** The resulting text blob activates attribute tags, and each vibe config is ranked by how many of its tags were activated.
5. **Top matches render.** The highest-scoring 3&ndash;6 vibes are displayed as cards with live font samples, palettes, and copyable CSS.

## Features

- **18 hand-crafted vibe presets** &mdash; each with a bespoke color palette, type pairing, and sample layout
- **Tag-based scoring** &mdash; ~45 granular attribute tags and a ~600-word signal vocabulary
- **Universal word support** &mdash; works on any English word, not a hard-coded list
- **Filters and sort** &mdash; filter by category, sort by default / newest / contrast
- **Typefaces catalog** &mdash; dedicated view cataloging every font in the library with specimen previews and weight samples
- **Copy CSS** &mdash; one-click copy of any vibe's CSS as a ready-to-paste snippet
- **Keyboard accessible** &mdash; full keyboard navigation, focus rings, skip links, aria labels, aria-live status updates

## Stack

Single static HTML file. No build step. No backend.

- Tailwind CSS (CDN)
- Phosphor Icons (CDN)
- Google Fonts (Bricolage Grotesque, Newsreader, Playfair Display, Cormorant Garamond, DM Serif Display, Inter, Space Grotesk, Space Mono, JetBrains Mono, Inconsolata)
- Dictionary API (dictionaryapi.dev)
- Datamuse API (datamuse.com)

## Running locally

Open `index.html` in a browser, or serve it from any static host:

```bash
npx serve .
```

## License

MIT
