# minit mine

A single-file WYSIWYG Markdown editor for fast meeting minutes. Notes stay in the browser; you can share a full document as a link. If you open a returned share of a minute you already have, TOPs that were added in that share are merged in before Save.

**Demo (GitHub Pages):** [https://kaykay-dv.github.io/minit.mine/](https://kaykay-dv.github.io/minit.mine/)

## What it does

Built for meetings that need clear outcomes without heavy workspace software. It replaces accounts, formatting toolbars, and databases with a single, zero-dependency HTML file, semantic markers (Todo, Decision, Important), `@` mentions for people, URL-compressed sharing, and clean PDF export—a calm space to capture what matters and move on.

## Run it

[Download the latest release](https://github.com/kaykay-dv/minit.mine/releases) and unzip into a working directory of your choice.  

No build step or server is required. Open `index.html` in a current browser, or serve this folder with any static file server, e.g. 

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## License

Apache License 2.0. See [LICENSE](LICENSE).
