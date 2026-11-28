# AuthOnce for WooCommerce — backup copy

This directory is a **backup mirror, not the source of truth.**

The real, actively-developed source for this plugin lives at:

**https://github.com/Vascodiogo/authonce-woocommerce**

## Why this copy exists

The plugin's working copy (on a local WordPress test site) lost its git
remote link at some point and was found with a broken `.git` (orphaned
objects only, no `HEAD`/`config`/`refs`) on 2026-11-22. This directory was
added as an immediate safety-net backup before the real GitHub remote was
rediscovered.

On 2026-11-28 the real remote (`Vascodiogo/authonce-woocommerce`, pushed to
originally on 2026-08-15) was found intact and current. The local working
copy was reconnected to it and the two fixes made since August (the stale
header comment in `class-authonce-gateway.php`, the Processing-vs-Completed
status fix in `class-authonce-order-sync.php`) were committed on top of its
real history, not a fresh/rewritten one.

This folder is kept here only as a secondary, point-in-time backup. **Do
not edit the plugin here** — changes won't propagate anywhere and will
silently drift from the real repo. Make changes in the plugin's actual
working copy and push to the GitHub repo above.

Last synced to match the real repo: 2026-11-28 (commit `ec9234b`).
