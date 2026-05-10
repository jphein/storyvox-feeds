# storyvox-feeds

Curated RSS / Atom feed suggestions for [storyvox](https://github.com/jphein/storyvox), managed independently so new feeds land without an app rebuild.

When the user opens **Settings → Library & Sync → RSS / Atom feeds → Suggested feeds**, storyvox fetches `suggestions.json` from this repo and renders the categories with one-tap **Add** buttons. Tracked at [storyvox#246](https://github.com/jphein/storyvox/issues/246).

## Schema

`suggestions.json` is a single object:

```json
{
  "version": 1,
  "categories": [
    {
      "name": "Category name",
      "feeds": [
        {
          "title": "Display title",
          "description": "One-line description (renders below the title in the picker).",
          "url": "https://example.com/feed.xml",
          "kind": "Text" | "AudioPodcast"
        }
      ]
    }
  ]
}
```

### Field reference

- **`version`** — schema version. Bump on any breaking change. App falls back to a baked-in seed list if it sees an unknown version.
- **`categories[].name`** — section header in the picker (e.g. "Buddhist & dharma", "Tech blogs", "News without ads").
- **`categories[].feeds[].title`** — short title shown to the user.
- **`categories[].feeds[].description`** — one-sentence elevator pitch.
- **`categories[].feeds[].url`** — the actual RSS / Atom feed URL. Must be valid + currently-resolvable at submission time.
- **`categories[].feeds[].kind`** — `Text` for article feeds (full article body in `<content:encoded>` — narrate well via storyvox's TTS), `AudioPodcast` for podcast feeds (audio enclosures with show-notes text — storyvox narrates the show notes only). The picker shows a hint accordingly.

## Adding a feed

1. Fork this repo.
2. Append your feed to the appropriate category, or add a new category if no fit.
3. **Verify the feed:** `curl -s -o /dev/null -w "%{http_code}\n" <url>` should return 200, and the body should be valid RSS/Atom XML.
4. PR with a one-line description of who would read it.

## Categories so far

- **Buddhist & dharma** — Tricycle, Lion's Roar, Buddhistdoor, Dharma Seed, AudioDharma, Plum Village

More categories welcome. Suggested next sets:

- **Serial fiction** — RSS-publishing serial-fiction authors
- **Tech blogs** — engineering / SRE / programming blogs
- **News without ads** — public-funded / non-profit news
- **Hindu / Christian / Jewish / Sikh / etc. teaching feeds** — equivalent to the dharma category for other traditions
- **Science / philosophy / literary criticism**

## License

CC0 — public domain. Curate without attribution; fork without ceremony.
