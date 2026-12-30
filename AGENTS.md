# minit mine

minit mine is a single-file WYSIWYG Markdown editor for fast meeting minutes. The whole app lives in `index.html` (no build step). Notes stay in the browser (IndexedDB). A document can be shared as a link, and print / PDF is built in.

Minutes are a title, date, participants, and agenda items (TOPs). Select text to tag it Important, Decision, Todo, or Link. The UI is English or German from the browser language. Themes: light, dark, and sunset.

Open `index.html` in a current browser, or serve this folder with any static file server. See `README.md` for usage.

Share links pack the whole note into the URL fragment (`#z…` gzip or `#u…` uncompressed). See `SHARE.md` for the Markdown shape, base64url encoding, size limits, and how the app opens a share.

## Minimalistic UI Principles & Mandatory Pre-Change Gate

All UI, UX, and feature changes must preserve clarity, restraint, and ease of use. Every addition should justify its visual and cognitive cost.

### Core Principles

1. **Content Over Chrome**
   - Give primary content the most visual weight and screen space.
   - Keep navigation, toolbars, and persistent controls quiet, minimal, and strictly limited to essential actions.
   - Avoid duplicating information or controls that are already provided by the operating system, browser, or surrounding context.

2. **Purposeful Restraint & Progressive Disclosure**
   - Every visible element must serve a clear, frequent user need; remove decorative or low-value UI.
   - Hide secondary, advanced, or infrequent options until explicitly requested (e.g., on hover, focus, or inside a menu).
   - Favor simple, direct interactions over complex multi-step workflows or unnecessary configuration.

3. **Clear Visual Hierarchy & Whitespace**
   - Use typography, spacing, and alignment—rather than borders, boxes, or heavy backgrounds—to establish structure.
   - Maintain generous whitespace to prevent cognitive overload and keep scanning effortless.
   - Keep layouts cohesive and aligned along clear visual axes; avoid fragmented or competing panels.

4. **Predictable & Honest Interactions**
   - Labels, icons, and visual cues must accurately reflect their actual behavior and resulting state.
   - Communicate limitations, errors, and empty states calmly and inline, explaining *why* something happened and what the user can do next.
   - Avoid intrusive interruptions (such as unnecessary modals, flashing elements, or aggressive alerts) when a subtle indicator suffices.

5. **Accessible & Legible Simplicity**
   - Minimalism must not come at the expense of readability or usability.
   - Ensure sufficient color contrast, clear hit targets, and scannable text for all interactive elements, labels, and placeholders.
   - Support natural, consistent patterns and keyboard/pointer ergonomics without adding visual clutter.

6. **Architectural Proportionality**
   - UI features should match the underlying simplicity and constraints of the product.
   - Resist adding heavy, complex components or dependencies when a lighter, native, or more focused alternative solves the core problem.

---

### Pre-Change Review Gate (STOP Rule)

Before applying **any** UI, layout, interaction, or feature change, you must evaluate the proposed change against the principles above.

- **If the change complies with all principles:** Proceed normally.
- **If the change violates, stretches, or risks compromising ANY principle above:**
  1. **STOP immediately.** Do not write or modify code yet.
  2. **State which principle(s) would be violated** and briefly explain why.
  3. **Offer a simpler, principle-aligned alternative** (if one exists).
  4. **Explicitly ask the user for permission to proceed** with the original request or the suggested alternative before making edits.

&nbsp;

## Versioning

The version should be changed following the rules of semantic versioning (https://semver.org/). The current version starts at `0.1.0`.

The version is the HTML meta tag in `index.html`:

```html
<meta name="version" content="0.1.0">
```

Keep that tag as the single source of the version number. Record each version in `CHANGES.md`.

Whenever `index.html` is changed, depending on what has changed, the version has to be changed as well. Only change the version if `index.html` has changed, not for other files in the repository.

`0.y.z` is initial development: anything may change. After `1.0.0`, increment MAJOR for incompatible changes, MINOR for backward-compatible features, and PATCH for backward-compatible fixes. Do not modify a released version in place.

## Project rules

- Keep the app a single file: HTML, CSS, and JavaScript stay in `index.html`.
- Notes stay in the browser. Do not add a server, account, or remote store for minutes.
- After any edit to inline `<script>` or `<style>` content, recompute the SHA-256 hashes in the Content-Security-Policy meta tag.
- Whenever `index.html` is modified, summarize the changes under the current version in `CHANGES.md`.
