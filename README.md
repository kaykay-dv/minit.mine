# minit mine

A single-file WYSIWYG Markdown editor for fast meeting minutes. Notes stay in the browser; you can share a full document as a link.

**Demo (GitHub Pages):** [https://kaykay-dv.github.io/minit.mine/](https://kaykay-dv.github.io/minit.mine/)

## What it does

Minutes are organized as a title, date, participants, and agenda items (**TOPs**). You type in a WYSIWYG view; the app serializes everything as Markdown under the hood. Select text to tag it **Important**, **Decision**, **Todo**, or **Link**. `@name` mentions are added to the participant list.

Notes are stored locally in IndexedDB. **Done** copies the agenda, creates a share link, or prints / saves a PDF (optional logo, font, footer, and **Keep note in local database.**). The print view collects decisions, important points, open todos, and links. **Keep note in local database.** is off by default; checking it keeps the note in the local database after printing. Cancel leaves the note in place. Share links pack the whole document into the URL fragment (`#z…` or `#u…`). Anyone with the link can read the text, so treat it like the document itself. Opening a share reads the link, then removes it from the address bar; the note stays in memory until you press **Save**.

The UI is English or German, based on the browser language. Themes: light, dark, and sunset.

## Run it

No build step or server is required. Open `index.html` in a current browser, or serve this folder with any static file server:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## Use it

1. Fill in the title, date, and participants.
2. Write TOPs. Start a line with `* `, `- `, or `+ ` for a bullet list. Add a TOP with the **+** button, **Ctrl+Enter** on Windows and Linux, or **Cmd+Enter** on Mac.
3. Mark text and choose Important, Decision, Todo, or Link. **Ctrl+K** on Windows and Linux, or **Cmd+K** on Mac, also adds a link.
4. Use the library on the left (or the menu on small screens) to search, open, or create minutes.
5. When you are finished, press **Done** for agenda, share link, or print. **Ctrl+S** on Windows and Linux, or **Cmd+S** on Mac, copies a share link. Undo with **Ctrl+Z** or **Cmd+Z**. Redo with **Ctrl+Shift+Z** or **Cmd+Shift+Z**, or with **Ctrl+Y** or **Cmd+Y**.

## License

Apache License 2.0. See [LICENSE](LICENSE).
