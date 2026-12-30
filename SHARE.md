# Share URL fragments

minit mine stores a whole minute note inside the URL **fragment** (the part after `#`). Anyone with the link can reconstruct the note. The fragment never leaves the browser as a request; the app reads it on load.

This page is the contract for developers and other agents. The implementation lives in `index.html` (`serializeDocument`, `parseDocument`, `encodeShare`, `decodeShare`, `buildShareUrl`, and the boot `init` path). Prefer that source if this document and the code ever diverge.

## URL shape

A share URL looks like:

```text
https://example.test/index.html?s=<cache-stamp>#<kind><base64url>
```

| Part | Role |
| --- | --- |
| Path | The same `index.html` the app already uses. |
| Query `s` | Optional cache buster. The app sets `s` to `Date.now().toString(36)` so browsers and messengers do not reuse a cached copy of an earlier share of the same note. Opening a share **does not read** `s`. Manual links may omit it. |
| Fragment | The entire encoded note. It starts with the encoding kind `z` or `u`, then base64url. There is **no** extra separator: the fragment is `#z…` or `#u…`, not `#z.…`. |

The app copies this string to the clipboard. It does **not** write the share URL into the address bar of the sharing tab.

## What the fragment carries

The decoded payload is UTF-8 Markdown, not JSON. `serializeDocument()` is the encoder the editor uses.

### Canonical Markdown (what the app writes)

```markdown
<!--minitmine id="<uuid>" updated="<epoch-ms>"-->
# <title>

<meta line>

## People

- [@JSm] John Smith <john.smith@example.org>
- [@Ale] Alex

## <TOP title>

<TOP body Markdown>

## <next TOP title>

<TOP body Markdown>
```

Rules the writer follows:

- First line is an HTML comment: `<!--minitmine id="…" updated="…"-->`.
- `id` is the note UUID (`crypto.randomUUID()` form). Sharing persists the library first so that UUID stays stable.
- `updated` is `currentEntry().updatedAt`, or `Date.now()` if that timestamp is missing. The value is milliseconds since epoch, as decimal digits.
- The document title is the next `# ` heading. An empty title is written as the localized fallback `Untitled meeting` / `Besprechung ohne Titel`.
- Meta, if present, is a single line after a blank line. `composeMeta()` joins the date and participants with ` · `. Participants are written as `Participants: …` or `Teilnehmende: …` according to the UI language.
- Each agenda item (TOP) is a `## ` heading. An empty TOP title is written as `Untitled TOP` / `TOP ohne Titel`.
- TOP bodies are Markdown. The writer ends the document with a trailing newline.
- Document-level `links` are **not** written as a separate section. Links live inside TOP bodies as Markdown links / citations.
- Optional `doc.people` is written as a `## People` section, or `## Personen` when the UI language is German. It sits after the meta line and before the first TOP heading. The section is omitted when the note has no people.
- Each person is one list line: `- [@JSm] John Smith <john.smith@example.org>`. The email in angle brackets is optional: `- [@JSm] John Smith`. Initials are unique within the note.

### What the parser also accepts

`parseDocument()` is more lenient than the writer:

- The identity comment is optional. If it is missing, `id` is `null`. The writer uses `minitmine`. The parser also accepts the older names `zenminits`, `zenminutes`, and `zenedit` so existing share links and stored notes still open. Whitespace around the comment is allowed. `updated` is optional. The `id` is kept only when it matches  
  `^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$` (case-insensitive).
- CRLF is normalized to LF.
- The first `# ` heading is the title. Later `# ` lines are not treated as extra documents.
- Non-empty lines before the first `## ` heading become the meta string, joined with ` · `.
- Each `## ` heading starts a TOP. A prefix like `TOP 1:` / `TOP 1.` is stripped from the title.
- If a `## Links` / `## Materials` / `## Materialien` / `## Unterlagen` heading appears **before any TOP**, and every following non-empty line until the next `##` is a link line, those items become `doc.links`. Link lines may be `[label](href)`, a bare `https://…` / `www.…` URL, or those forms with a list marker. Other text in that section makes it a normal TOP instead.
- If a `## People` / `## Personen` heading appears **before any TOP**, and every following non-empty line until the next `##` matches `- [@Initials] Full Name` or `- [@Initials] Full Name <email>` (list marker optional), those items become `doc.people`. Initials are whitespace-normalized, a leading `@` is stripped, and duplicates are disambiguated (`JSm2`). Any other text in that section makes it a normal TOP instead. Share links without a People section parse as before, with an empty people list.
- Unrecognized `@tokens` inside TOP bodies stay plain text and never throw. A token becomes a semantic mention only when it matches a person in `doc.people`.
- If there is no TOP heading at all, the remaining body becomes one TOP titled `Minutes` / `Notizen`.
- Title values equal to `Meeting Minutes` or `Besprechungsnotizen` are treated as unset and stored as an empty title.
- TOP ids are **not** in the Markdown. Each parse assigns a fresh short `uid()`. Matching added TOPs on open therefore uses TOP titles, not those short ids.
- Minute identity for merge uses the UUID in the first-line comment. That id is already written by `serializeDocument()`. Older links that omit a valid UUID cannot be matched to a local minute and still open as a new unsaved share.

### TOP body Markdown

Bodies use the app’s own Markdown subset (`parseMarkdown` / `blocksMD`), not CommonMark.

- Paragraphs: consecutive non-empty lines are joined with a space.
- Headings inside a TOP: `#` becomes `h3`; `##`–`######` become `h4`. The writer emits `## ` for `h3` and `### ` for `h4`–`h6`.
- Lists: `-`, `*`, or `+` bullets; `1.` / `1)` ordered lists (one to three digits). Nesting is two spaces (or a tab counted as two spaces) per level.
- Todos: `- [ ] ` unchecked, `- [x] ` or `- [X] ` checked.
- Block quotes: lines starting with `>`.
- Horizontal rules: `---`, `***`, or `___`.
- Inline: `` `code` ``, `**bold**` / `__bold__`, `*italic*`, `~~strike~~`.
- Decision marks: `⟦text⟧`. Important marks: `⟪text⟫`.
- Links: `[label](href)`, or `[label][id]` with a `[id]: href` definition line. Bare `http(s)://` and `mailto:` URLs become links. Images `![alt](url)` are rendered as links.
- Literal Markdown characters are backslash-escaped in typed text (`escapeMdText` / `escapeLineStart`).
- Citations whose href is longer than 96 characters are written as reference links (`LONG_HREF_REF`).
- Embedded images, video, and other binaries cannot travel in the fragment. `https?` image sources become ordinary links; other media is dropped or reduced to alt text.

## Encoding pipeline

```text
Markdown (UTF-8)
    → optional gzip          kind "z" when CompressionStream exists
      or raw UTF-8 bytes     kind "u" otherwise
    → base64url (no padding)
    → fragment "#"+kind+payload
```

### Compression vs uncompressed

`encodeShare(md)`:

1. Encodes the Markdown with `TextEncoder` (UTF-8).
2. Rejects the share if the UTF-8 byte length is greater than `SHARE_DECODE_MAX` (2,000,000).
3. If `window.CompressionStream` is available, pipes the bytes through `CompressionStream("gzip")` and returns `"z" + base64url(gzipBytes)`.
4. Otherwise returns `"u" + base64url(utf8Bytes)` — the uncompressed fallback.

Current browsers used to open the app almost always produce `#z…`. `#u…` is for environments without `CompressionStream`, and the decoder still accepts it.

`#z` payloads require `DecompressionStream` on the opening browser. Missing gzip support is treated as a damaged link.

Gzip timestamps and other header bytes may differ between encoders. Any valid gzip stream of the same UTF-8 Markdown is accepted.

### base64url

Encoding (`b64urlEncode`):

- Standard Base64 of the raw bytes (`btoa` of a binary string).
- `+` → `-`, `/` → `_`.
- Trailing `=` padding is stripped.

Decoding (`b64urlDecode`):

- `-` → `+`, `_` → `/`.
- Pad with `=` until the length is a multiple of 4.
- `atob`, then bytes.

The payload after the kind letter must be this alphabet. The app does not URL-decode the fragment beyond `location.hash`.

### Decoding a fragment

`decodeShare(payload)` receives `location.hash.slice(1)` (the `#` is removed):

1. Reject empty payloads and payloads shorter than 2 characters.
2. Reject if `payload.length > SHARE_HASH_MAX` (1,500,000).
3. Kind is the first character: `z` or `u`. Any other kind is rejected.
4. Decode the remainder as base64url.
5. Reject if those bytes are larger than `SHARE_COMPRESSED_MAX` (1,000,000). For `#z` that cap applies to the gzip bytes; for `#u` it applies to the raw UTF-8 bytes.
6. `#z`: inflate with `DecompressionStream("gzip")`, stopping if inflated size would exceed `SHARE_DECODE_MAX`.
7. `#u`: the decoded bytes are the Markdown; they must also be ≤ `SHARE_DECODE_MAX`.
8. Decode UTF-8 with `TextDecoder` and return the Markdown string.

## Size limits

These constants exist so a crafted fragment cannot zip-bomb the tab:

| Constant | Value | Meaning |
| --- | --- | --- |
| `SHARE_HASH_MAX` | 1,500,000 | Maximum payload length after the `#`. Boot rejects the hash when `location.hash.length > SHARE_HASH_MAX + 1`. |
| `SHARE_COMPRESSED_MAX` | 1,000,000 | Gzip bytes (`z`) or raw bytes (`u`) after base64url decode, before inflate. |
| `SHARE_DECODE_MAX` | 2,000,000 | UTF-8 Markdown bytes. Enforced on share (plaintext too large) and on open (after inflate, or for uncompressed payloads). |

The encoder currently checks only the plaintext cap. A very large uncompressed `#u` payload can still be produced and then rejected on open if it exceeds `SHARE_HASH_MAX` or `SHARE_COMPRESSED_MAX`. Stay well under the plaintext cap.

On boot, a hash with `location.hash.length <= 3` is ignored (too short to be a real payload). That is why a bare `#z` or `#u` does not open a share.

## How the app opens a share

The fragment is read **once**, during `init()`. There is no `hashchange` listener. Changing the hash in an already-open tab does not load a new share until reload.

After that read, boot strips the fragment: `history.replaceState` to `location.pathname`, which also drops `?s=`. A damaged payload is stripped the same way so it does not stay in the address bar.

Boot order: shared link (hash, then same-tab session storage), then IndexedDB library, then first-run starter note.

1. If `location.hash.length > 3`, decode `location.hash.slice(1)` and `parseDocument` the Markdown.
2. On success, the note is held in memory as `pendingShare`. The decoded Markdown is stored in `sessionStorage` for this tab so a reload before **Save** can restore it after the hash is gone. It is **not** written to IndexedDB until the user presses **Save**. The toast says the shared note is open and Save keeps it in this browser.
3. If the shared UUID already exists in the local library, boot keeps the local title, date, participants, links, and existing TOPs, then appends incoming TOPs whose titles are not already on that local minute. Title matching trims space, ignores a leading `TOP 1:` style prefix, and treats empty titles and the localized untitled-TOP labels as the same. Each appended TOP is shown with a superscript `new` / `neu` on its title. That pending merge is still unsaved.
4. If there is no hash, boot restores that `sessionStorage` Markdown when present and opens it the same way, including the same local-UUID merge when it applies.
5. On decode or parse failure (damaged, unknown kind, oversized, gzip unsupported), the error is swallowed, the address bar is cleaned, and boot continues with the local library or the starter note.
6. **Save** or discard clears the session copy. **Save** on a pending share calls `upsertSharedNote`: same UUID updates the local copy with the on-screen minute (local TOPs plus any merged additions, including edits made before Save); a new UUID is appended. If the shared note had no valid UUID, a new one is generated. After Save, the superscript labels are removed and the added TOPs remain.

Share links contain the full minutes in the clear (after inflate). Treat the URL like the document. Decoded Markdown, including names and emails in `## People`, is untrusted input: the app escapes those values in HTML and emits a `mailto:` link only when the email passes validation.

Sharing itself copies the constructed URL to the clipboard. `finishShare()` does not call `history.replaceState` with the `?s=…#z…` link.

## How to construct a fragment by hand

1. Write Markdown in the canonical shape above. Include a UUID if the opener should be able to match and merge into an existing local note of the same id.
2. UTF-8 encode the Markdown. Abort if that is more than 2,000,000 bytes.
3. Prefer gzip (`zlib` / `CompressionStream("gzip")`) and prefix `z`. Use uncompressed UTF-8 and prefix `u` only when gzip is unavailable to the intended opener’s encoder; openers still need to support the chosen kind.
4. base64url-encode the bytes and strip `=` padding.
5. Set the fragment to `#` + kind + base64url, for example `#zH4sI…` or `#uPCEt…`.
6. Optionally add `?s=<cache-stamp>`. It is unused on open.

### Worked example

Source Markdown (UTF-8, trailing newline as in the writer):

```markdown
<!--minitmine id="11111111-1111-4111-8111-111111111111" updated="1735550000000"-->
# Sprint planning

Wednesday, 30 December 2026 · Participants: Alex, Sam

## Goals

- Agree the sprint goal
- ⟦Ship the share docs⟧

## Next steps

- [ ] @Alex draft notes
```

Uncompressed fragment (`#u` + base64url of those UTF-8 bytes):

```text
#uPCEtLW1pbml0bWluZSBpZD0iMTExMTExMTEtMTExMS00MTExLTgxMTEtMTExMTExMTExMTExIiB1cGRhdGVkPSIxNzM1NTUwMDAwMDAwIi0tPgojIFNwcmludCBwbGFubmluZwoKV2VkbmVzZGF5LCAzMCBEZWNlbWJlciAyMDI2IMK3IFBhcnRpY2lwYW50czogQWxleCwgU2FtCgojIyBHb2FscwoKLSBBZ3JlZSB0aGUgc3ByaW50IGdvYWwKLSDin6ZTaGlwIHRoZSBzaGFyZSBkb2Nz4p-nCgojIyBOZXh0IHN0ZXBzCgotIFsgXSBAQWxleCBkcmFmdCBub3Rlcwo
```

One valid gzip encoding of the same Markdown (`#z` + base64url). Other gzip implementations may produce different bytes that still inflate to the same note:

```text
#zH4sIAAAAAAAAAzWMwUrDQBRF9_MV12TbgbQ1KkWLBcGdCFm4EBfPzGvyIJkMM0-oX9OdfoJ7P6VfIknsWVy4vHfP7YW1vXjRXjxD3F22_MdOcTnGzbmeyfARHCmP79frsiyLmczarclRhSheETryXnxjzAs7z8nR5wLrAg9cc__OEatidYXfHzxTVKklkNe0wa7jwwIV9cbkOR4H6pIxFrsmMkNbRpr1zUCdsTgdv6pWwnxpKTLcUKfT8XuaP_FBkZTD5HjFG-5HP1ykvcIPysn8AbIfqQUEAQAA
```

Open either fragment on `index.html` in a current browser. The note should appear in memory with Save available.

## Implementation map

| Step | Function |
| --- | --- |
| Editor → Markdown | `serializeDocument()` |
| Markdown → note object | `parseDocument()` |
| Markdown → fragment payload | `encodeShare()` |
| Fragment payload → Markdown | `decodeShare()` |
| Payload → URL | `buildShareUrl()` |
| Copy link (address bar unchanged) | `finishShare()` |
| Load shared note | `init()` boot path |
| Merge added TOPs into a local minute | `mergeIncomingShareTops()` |
| Keep unsaved share across reload | `sessionStorage` (`minitmine.pendingShare`) |
| Persist after open | `savePendingShare()` → `upsertSharedNote()` |
