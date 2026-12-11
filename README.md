# mogvision.github.io

Personal academic website of Morteza Ghahremani, served by GitHub Pages at <https://mogvision.github.io/>.

## Layout

| Path | Content |
| --- | --- |
| `index.html` | Home / about page (bio, news, students, recent publications) |
| `publications/` | Full publication list and thumbnails |
| `assets/css/main.css` | Shared styles for the two pages above |
| `ADL/`, `FFD/`, `RegBN/`, `PatternNet/`, … | Individual project pages |
| `logo/`, `css/`, `fonts/` | Assets used by the older project pages |

## Updating

Plain static HTML, no build step. Edit the HTML, commit and push to `main`;
GitHub Pages republishes within a minute or two. To preview locally:

```sh
python3 -m http.server 8000   # then open http://localhost:8000
```
