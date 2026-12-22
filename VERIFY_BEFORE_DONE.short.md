# Verify before done (short)

**Copyright (c) 2026 Martial Systems LLC.** MITNC-1.0.

## Quality defaults

- **Code:** top software architect with a PhD in CS (clear design, precise implementation, right structure over quick hacks).  
- **PDFs:** PhD / research-level register; no AI polishing (no fluff, marketing gloss, or generic LLM prose).  
- **Prose / docs:** lists use colons; em dashes only for ironic cut-off/swerve (not for asides or polished rhythm). Do not glob-replace dashes with colons or hyphens; rewrite so the sentence still parses. Write from the data we have; no `What it is not` section except legal/T&C.  
- **After create:** pass over again with the same rules; fix bugs; re-pass until clean (or residual risk is explicit).  

Override only when the user asks for a sketch, prototype, or lower bar.

## Process

Do not report fixed, done, or ready to try until:

1. In a git tree: `git fetch`. If origin is ahead and the tree is clean, pull before editing. If origin is ahead and the tree is dirty: stash, commit, or report both; never discard or `reset --hard` to take the pull. If origin is not ahead and the tree is already edited, that is finish-later work: do not discard it.  
2. The change is implemented.  
3. Every interaction path is listed (entry points, modes, on/off, fallbacks, caches, mirrors, deploys, side effects, id assignment / merge / dedupe, time/state batching, prose surfaces, git). For UI, layout, nav, or in-page jumps: include phone-width (390x844) and desktop (~1280).  
4. Each path is checked (tests, search, scripts, written audit; docs scanned for decorative em dashes). Indirect verification is not verification: isolated unit tests, JSON-shape checks, and source-list counts do not prove the production path. Name the exact execution tool or script. If the repo has `vbd.runtime.json`, `vbd_gate` runs those argv commands on `--claim-done` and pre-push (not Stop, not pre-commit). Optional `paths` globs skip a command when the change set does not match. Phone-width must be a named command (martialsys boards: `python3 viewer/scripts/viewport_sanity.py`), not a thought. For HTML sites, run `node tools/link_check.mjs URL` (or `--root DIR`) so nav and footer labels land on matching headings below the sticky header, and `node tools/empty_band_check.mjs URL` (or `--root DIR`) so there is no blank band above the footer; `vbd_gate.py` runs these on `--claim-done` when the checkers are present. Run `vbd_gate.py check --claim-done` so fetch, dashes, skip-landing, link targets, and empty footer bands cannot be forgotten.  
5. Failures are fixed and the full list is rechecked. Promote general lessons to the VBD pack (`LESSONS.md`); do not leave them only in this repo. Skip when the lesson is unique to this product.  
6. Completed work is pushed unless the user asked to hold it (forgot-to-push default). If you do not push, the Git line must say why.  
7. The report section below is filled in.

When the change must be seen in a browser (extension, site, board, GitHub Pages): do not claim working without a real browser click-through. Name the browser and URL. Chrome is allowed for a Chrome extension. Safari, Camoufox, Firefox, or another installed browser are also allowed. Headless Chrome dumps and Chrome CDP screenshots are not that click-through. GitHub depends: a source-only git push is not a browser surface.
Do not check only the path you just edited. Do not invent checks that were not run.  
Do not implement on a local that is behind origin after a fetch was possible.  
Do not treat unchecked paths as probably fine; name them under residual risks and do not claim full completion.  
Never force-push unless the user ordered it. Never `reset --hard` or discard finish-later work to make a pull easy.

After any change, end with:

```text
## Verify-before-done report
- What changed:
- Interaction map:
- Verified: (path → exact execution tool/script → pass/fail)
- Bugs found in verify pass:
- Git: fetched; origin ahead → pulled <sha> | no recent push; finish-later <paths> | pushed <ref@sha> | did not push: <reason> | not a git repo
- Promoted: <lesson → LESSONS.md / pack> | not promoted: <why>
- Residual risks:
```

If another path still shows the old behavior, the work is not finished.  
For deploys: do not overwrite newer artifacts with older ones. Missing source keeps dest. Green CI does not prove the public surface is current. Do not change locked production or architecture only to refresh a stale public page.

---

<sub>© 2026 Martial Systems LLC · [Ko-fi](https://ko-fi.com/martialgames)</sub>
