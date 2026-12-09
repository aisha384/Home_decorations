# Room by Room: Home Design Website

A simple website with decorating ideas for dorms, rooms and first homes. Built with only HTML and CSS (no JavaScript, no frameworks).

## Folder structure

```
Home-decorations/
├── index.html      the page: all text, sections and photo links
├── style.css       colours, fonts and layout
├── README.md       this file
└── images/         all photos
```

Keep `index.html`, `style.css` and the `images` folder together. If they are separated, the photos will not show.

## How to open the site

**VS Code with Live Server (recommended)**
1. Open the `Home-decorations` folder in VS Code.
2. Click `index.html`.
3. Right-click in the code and choose **Open with Live Server** (or click **Go Live** at the bottom right).

**Without any extension**
```
python3 -m http.server 5500
```
Run this inside the project folder, then open `http://localhost:5500`.

## Sections on the page

| Section | Menu link | What it covers |
|---|---|---|
| Hero | top of page | title, intro and two buttons |
| How to decorate any room | `#basics` | four-step guide |
| Bed styles | `#beds` | platform, storage, loft, sofa bed |
| Shelves | `#shelves` | floating, bookcase, cube shelves |
| Desks | `#desks` | compact, folding, desk and vanity |
| Dorm living room | `#living` | rug, throws, brass details, artwork |
| Lighting | `#lighting` | table lamps, pendants, wall lights |
| Wall colours | `#colours` | palette board, 6 colour swatches, tips |
| More ideas | `#tips` | quick tips list |

Every section starts with a comment such as `<!-- ====== BEDS ====== -->`. Press `Ctrl+F` and search for the word to jump to it.

## Easy edits in `style.css`

All colours and fonts are at the top, inside the `:root { ... }` block.

| What to change | Variable | Example |
|---|---|---|
| Main accent (burgundy) | `--wine` | `#1f3a5f` |
| Buttons and links (gold) | `--brass` | `#e0b04a` |
| Page background | `--bg` and `--bg-soft` | `#14211a` and `#1d2e24` |
| Heading font | `--font-head` | `"Playfair Display"` |
| Body font | `--font-body` | `"Figtree"` |
| Corner roundness | `--radius` | `0px` (sharp) or `28px` (round) |

If you change a font, also change its name in the Google Fonts `<link>` near the top of `index.html`.

## Changing text

Open `index.html` and edit the words between the tags. For example:
```html
<h1>Make a small space feel like yours.</h1>
```

## Changing photos

Each photo is a `<figure class="photo">` with a link in `style`:
```html
<figure class="photo" style="--img:url(images/living-room.jpg); --pos:50% 60%"></figure>
```
- `--img:url(...)` is the photo file inside `images/`.
- `--pos:50% 60%` chooses which part of the photo is shown (left/right and top/bottom).
- `--zoom:150%` (optional) zooms in. Keep it at 150% or less so the photo stays sharp.

To use a new photo, save it in `images/` and change the file name. Use `.jpg` files, and avoid spaces in names.

### Photos in the project

| File | Used for |
|---|---|
| `hero.jpg` | top banner, side table card |
| `living-room.jpg` | dorm living room, floating shelves, lamps, cushions |
| `bedroom-pink.jpg` | platform bed |
| `bedroom-plum.jpg` | storage bed, pendant lights |
| `study-vanity.jpg` | desks, bookcase, wall lights |
| `palette-board.jpg` | wall colours mood board |
| `stained-glass.jpg` | "Colour from light" card |

### Photos you can still add

Four cards use a temporary photo until you add their own. Save these files in `images/` and they replace the temporary ones automatically:

| Save as | Card |
|---|---|
| `bed-loft.jpg` | Loft bed |
| `bed-sofa.jpg` | Sofa bed or daybed |
| `shelf-cube.jpg` | Cube shelves |
| `desk-folding.jpg` | Wall-mounted folding desk |

Free photo sites: Unsplash (unsplash.com) and Pexels (pexels.com). Choose a large size, at least 1000 pixels wide, and keep to the warm burgundy, olive and rose style.

## Adding a new section

1. Copy a whole section from `index.html`, from `<section ...>` to `</section>`.
2. Paste it between two other sections, never inside one.
3. Change its `id` (for example `id="bathroom"`), the title and the text.
4. Add a menu link at the top: `<li><a href="#bathroom">Bathroom</a></li>`.

Use `class="alt"` on a section for the lighter background, and leave it out for the dark one.

## Common problems

| Problem | Fix |
|---|---|
| Photos do not show | Check the file name, the extension (`.jpg`) and that the `images` folder is next to `index.html`. |
| Page has no styling | `style.css` must be in the same folder as `index.html`. |
| Menu link does nothing | The `href="#name"` must match the section's `id="name"`. |
| Layout breaks after pasting | A section was pasted inside another one. Move it between two `</section>` and `<section>` tags. |
| Fonts look different | You may be offline. The site then uses Georgia and the system font. |