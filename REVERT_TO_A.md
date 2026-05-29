# Reverting viz1 dossiers to Option A (per-file)

The deployed `viz1_flagship/` uses **Option B**: the 11,806 per-file dossiers were
bundled into a single `dossiers_bundle.json` (keyed by canonical id) and the
click handler was rewritten to lazily load that bundle once on the first dossier
interaction.

To revert to **Option A** (one JSON file per dossier, fetched on demand):

1. Restore the original viz1 HTML from its backup:
   `cp viz1_flagship/index.html.A-orig.bak viz1_flagship/index.html`
2. Copy the authoritative per-file dossiers back in:
   `cp -R "/Users/jea17/Downloads/comp_lit_field_project/visualizations/viz1_flagship/dossiers" viz1_flagship/dossiers`
3. Delete the bundle: `rm viz1_flagship/dossiers_bundle.json`
4. Re-run the Phase D local test, then re-push.

The **authoritative Option-A master is the untouched umbrella source**:
`/Users/jea17/Downloads/comp_lit_field_project/visualizations/viz1_flagship/`
(HTML + `dossiers/`) was read-only throughout this deploy and is always rebuildable.

Note: `*.A-orig.bak` files are gitignored and stay local — they are never pushed.
