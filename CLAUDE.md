# gram-post

The Gazette's Instagram/Facebook posting. **Metricool is no longer used (Liam, Oct 25 2026).** Since Nov 8 2026 (Liam: "connect it") posting runs through this repo's Meta API poster again: `queue.json` holds November (Nov 9–30), images in `images/<slug>/`. The Meta planner by hand is the fallback. November carousels are built by quackery-gazette's `./november`. METRICOOL.md is history. Common rules: ~/Projects/START.md.

- `images/<slug>/NN.jpg` are the slides Metricool pulls by raw.githubusercontent.com URL at publish time. **Never delete or rename them.**
- Metricool free plan: 20 posts a month.
- In Metricool's editor, find buttons by label, never by coordinates, and verify slides, caption, date and no past-date warning before Schedule. (A blind click published a half-built post once.)
- Dec 13 2026 [C]: from Dec 14 the slides are 1080x1350 (the 4:5 art-led posts; quackery-gazette `fresh.py`, picks in `gram/covers.json`). The "never delete" line above dates from Metricool. `./queue` replaces a slug's JPEGs when it is re-queued, and that is how the unposted Dec 14–31 slugs went to the new slides; posted slugs' images were not touched. Whether the line stays is Liam's. Bluesky drops any of the first four JPEGs over 950 KB (post.py); the new slides run 96–661 KB.
