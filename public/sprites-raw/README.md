# Battle sprites

Battle sprites now live straight in `public/sprites/` as `<hero id>_front.webp` (or `.png`), transparent, with the
hero standing on the bottom edge. They're the same sprites as Rivals Showdown. Your own side uses the front view
mirrored, so no back views are needed (a `<hero id>_back.webp` is still used if you add one).

- Forms: Bruce Banner is `bruce-banner_front`, Cloak is `cloak-form_front` (Dagger, the base form, uses `cloak-and-dagger_front`).
- Lady Loki: `loki_female_front`.
- Ultimate Forms: `monster-hulk`, `darkchylde`, `the-hood-gun-demon-form`, `kumiho`, `endsong-inferno`,
  `feast-of-the-abyss`, `all-black-gorr` (each `_front`).
- Battle-only looks: `the-hood-half-demon-form_front` (Demonic Energy) and `emma-frost-diamond-form_front` (Diamond Form).
- `dracula_front` is ready for when Dracula joins the roster.
- A hero or form with no sprite uses its official art from `public/images/` in battle.

This folder is no longer used by the site; `npm run sprites` (tools/process_sprites.py) can still clean up
drawings on a white background if you put them here.
