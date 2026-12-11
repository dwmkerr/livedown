# RFC 0001 — Serve adjacent assets (images, files)

**Status:** Draft / parked — capturing thoughts, not building yet.

## Problem

livedown pushes only the markdown `content` string over the WebSocket. No file
bytes ever leave the sharer's machine. In the browser, `renderPreview` does
`marked.parse(content)` → `innerHTML`. A relative image reference like
`![](./diagram.png)` resolves against `livedown.dwmkerr.partykit.dev/...` and
404s. Images, and any adjacent file, don't render for viewers.

Goal: let referenced assets show up for viewers, **safely** — the "safely" is
the hard part, because livedown is collaborative and remote parties control the
content (and therefore the file paths) the CLI reads off the sharer's disk.

## Options considered

**A. Inline data URIs in the content string.** CLI scans markdown, base64s local
images, rewrites `./x.png` → `data:...` before push.
- Rides the existing gated channel (private rooms safe for free).
- **Breaks writeback.** Pushed content ≠ disk content. A remote editor pushes
  back, `watcher.ts` writes `newRaw` to disk → clobbers clean `./x.png` refs
  with giant base64. Browser-side edits also strip images. **Rejected.**

**B. Local static server + tunnel.** Viewer is remote, can't reach localhost.
Needs ngrok-style tunnel, leaks whole dir. **Rejected.**

**C. Relay stores uploaded asset bytes** (partykit storage / R2), rewrite to
relay URLs.
- Small WS messages, handles big/many assets, PDFs.
- Static asset route can't easily carry view-key auth → **private rooms leak
  images**. New storage, cleanup, more surface. Overkill for v1; possible
  future for large assets.

**D. Out-of-band asset map (recommended).** Keep `content` pristine; send a
separate map alongside.

```
push: { content, signature, meta,
        assets: { "./diagram.png": "data:image/png;base64,..." } }
```

- CLI scans content for image refs, resolves inside the allowed folder, encodes,
  attaches the map.
- Relay stores `latestAssets`, `broadcastGated` same as content → private-safe by
  construction.
- Browser `renderPreview`: after `marked.parse`, walk `img[src]`, swap any src
  matching an asset key to its data URI.
- `content` stays clean text → **disk writeback safe, browser-editor safe**
  (browser pushes carry an empty map; sharer's next push refills it).

## Scope control — `--folder` + glob

`--folder` is a **scope knob, not a transport.** Bytes still move via D.

```
livedown share README.md --folder ./assets --include '*.png,*.svg'
```

- `--folder <dir>` = allowed root. Refs resolving outside → rejected.
- Filter = **glob, not raw regex.** Regex on paths is footgun-prone (anchoring,
  `.` matches everything); `.*` as accidental allow-all is an exfil hole. Glob
  reads clearly. Raw regex only as a later power-user `--include-re` if needed.
- Extension allowlist as a floor.
- **Reference-driven**, not blanket: only files the markdown actually links to
  AND that pass scope + filter are sent. Never encode/send unreferenced folder
  contents.

**Open question — default with no `--folder`:** serve nothing (opt-in only,
safest) vs. auto-scope to the doc's dir (friendlier). Leaning opt-in-only: in a
tool where strangers can edit your doc, auto-dir means one edit turns your whole
doc directory readable. Explicit `--folder` = a consciously chosen boundary.

## Security assessment

The primitive being added: **an untrusted remote party controls the file paths
the CLI reads off the sharer's disk.** A collaborator (or anyone in a public
room) can write `![](../../../.ssh/id_rsa)` or `![](/etc/passwd)`. Unguarded,
that is a remote-triggered arbitrary-file-read exfil. Every guard below exists to
cage that.

| # | Risk | Severity unguarded | Guard |
|---|------|--------------------|-------|
| 1 | Path traversal (`../`, absolute paths) | Critical | `--folder` root + `fs.realpathSync`, reject anything not prefixed by realpath'd root |
| 2 | Symlink escape (`assets/x.png` → symlink → `/etc/passwd`) | Critical | realpath resolves the link *before* the scope check; `path.resolve` alone does NOT follow symlinks |
| 3 | Sensitive file inside folder sent to public room | High | tight folder, glob allowlist, opt-in only, log each asset served |
| 4 | DoS — huge / many files → CLI OOM, WS bloat | Medium | per-file cap, total-per-push cap, count cap; skip + warn over |
| 5 | SVG script execution | Low | serve as `data:image/svg+xml` in `<img src>` only (img context won't run script); never inject as markup |
| 6 | Silent exfil — bytes leave, sharer never notices | Medium | CLI logs `serving ./x.png (24KB)` each push |

### Verdict

- Without strict scope: arbitrary-file-read hole. Do not ship.
- With `--folder` + realpath scope + caps: blast radius shrinks to exactly the
  contents of the chosen folder — intentional and understandable. Same trust
  level as "I put these files in a shared folder."

Non-negotiables:
1. realpath every ref, reject outside realpath'd `--folder` (kills #1 + #2).
2. Size / count caps (#4).
3. Public room = folder is public; say so loudly in CLI output.
4. Log what's served (#6).

Residual risk accepted: anything genuinely inside the shared folder is pullable
by any room member. Keep the folder narrow — a dedicated `./assets`, never repo
root or `$HOME`.

## Recommendation

Option **D** (out-of-band map) + `--folder` scope + glob filter, reference-driven,
opt-in by default. Images only for v1 (extension allowlist). Fall back to C for
large assets / PDFs later if demand appears.

## Touch points (for when we build)

- `src/watcher.ts` — `push()`: scan content, resolve+scope+encode assets, attach map.
- `src/party/livedown.ts` — store `latestAssets`, include in init/update, `broadcastGated`.
- `public/index.html` — `renderPreview()`: swap `img[src]` from asset map.
- `src/cli.ts` — `--folder`, `--include` flags; startup log of shared folder.
