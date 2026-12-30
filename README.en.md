[简体中文](README.md) · **English**

# 一片土豆田

A personal homepage and a small collection of hand-written HTML pages. Everything is static: no build step, no framework.

## Pages

| Path | Page | Notes |
| --- | --- | --- |
| `index.html` | 一片土豆田 | Homepage and entry point |
| `tudoumade/` | 土豆作品 | `index1.html` lists the pages; `fenshu.html`; `v6` / `v7` / `v8` and other sub-pages |
| `tudouziyuanku/` | 土豆资源分享 | Resource list page with `shuju.txt` |
| `happybrithdayhyh/` | Birthday page | HTML page with background music |
| `photos/` | Images | Photos used by the pages |
| `all-new_html.zip` | Old bundle | Archive of earlier pages |
| `app.py` | Local server | Static server that redirects `/` to `index.html` |

## Preview locally

```bash
python app.py
# open http://localhost:12345
```

You can also open `index.html` directly. `app.py` uses only the Python standard library (Python 3).

## Notes

- This is a personal project, not a general-purpose tool; there are no installers or releases.
- Photos, text and music on the pages are for personal display only and are not covered by an open-source licence. Please do not copy the content.

## Keywords

personal homepage, static site, HTML pages, Python static server

## License

No open-source licence is declared. Code is readable for reference; page content should not be reposted.
