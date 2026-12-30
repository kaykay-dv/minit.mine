# minit mine

A single-file WYSIWYG Markdown editor for fast meeting minutes. Notes stay in the browser; you can share a full document as a link.

**Demo (GitHub Pages):** [https://kaykay-dv.github.io/minit.mine/](https://kaykay-dv.github.io/minit.mine/)

## What it does

Minutes are organized as a title, date, participants, and agenda items (**TOPs**). You type in a WYSIWYG view; the app serializes everything as Markdown under the hood. Select text to tag it **Important**, **Decision**, **Todo**, or **Link**. `@name` mentions are added to the participant list.

Notes are stored locally in IndexedDB. **Done** copies the agenda, creates a share link, or prints / saves a PDF (optional logo, font, and footer). The print view collects decisions, important points, open todos, and links. Share links pack the whole document into the URL fragment (`#z…` or `#u…`). Anyone with the link can read the text, so treat it like the document itself. Opening a share shows it in memory until you press **Save**.

The UI is English or German, based on the browser language. Themes: light, dark, and sunset.

## Run it

No build step or server is required. Open `index.html` in a current browser, or serve this folder with any static file server:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## Use it

1. Fill in the title, date, and participants.
2. Write TOPs. Start a line with `* `, `- `, or `+ ` for a bullet list. Add a TOP with the **+** button or **Ctrl/⌘ + Enter**.
3. Mark text and choose Important, Decision, Todo, or Link. **Ctrl/⌘ + K** also adds a link.
4. Use the library on the left (or the menu on small screens) to search, open, or create minutes.
5. When you are finished, press **Done** for agenda, share link, or print. **Ctrl/⌘ + S** copies a share link. **Ctrl/⌘ + Z** undoes; **Ctrl/⌘ + Shift + Z** or **Ctrl/⌘ + Y** redoes.

## License

Apache License 2.0. See [LICENSE](LICENSE).
