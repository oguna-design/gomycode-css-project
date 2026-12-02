# Portfolio Redesign: GoMyCode CSS Checkpoint

My personal portfolio page from the [HTML checkpoint](https://github.com/oguna-design/HTML-Project-1), now styled with CSS. It was built for the GoMyCode Full-Stack Software Engineering program.

I'm a direct-response marketer in Nairobi, learning to build software. The HTML checkpoint gave the page its structure. This checkpoint gives it a look: a clean, minimal, light design with lots of white space, rounded corners, and pill-shaped buttons and tags.

---

## The Brief

1. Create a CSS file
2. Link it to the HTML project
3. Make the navbar display **inline**
4. Change the font to **Roboto**
5. Add **class** attributes to the HTML
6. Be creative

---

## How Each Requirement Was Met

| Requirement | How it's done |
|---|---|
| Create a CSS file | `css/portfolio-site.css` holds all the styles, organised into 11 commented stages |
| Link it to the HTML | `<link rel="stylesheet" href="css/portfolio-site.css" />` in the `<head>` |
| Inline navbar | `header nav li { display: inline-block; }` puts Home · About · Work · Resume · Contact on one line, with `list-style: none` removing the bullets |
| Roboto font | Imported from Google Fonts with `@import`, then applied to the headings, table labels, and form fields |
| Class attributes | `.btn` on the "Get in touch" link, the CV download, and the Send button; `.tag` on the skills list items |
| Be creative | A full visual redesign. See below |

---

## Design Choices

**Colour palette:** a calm, neutral grey scale so the content does the talking.

| Use | Colour |
|---|---|
| Page background | `#fafafa` (off-white) |
| Headings, buttons | `#09090b` (near-black) |
| Body text | `#52525b` (soft grey) |
| Borders and dividers | `#e4e4e7` (light grey) |
| Tag background | `#f4f4f5` |

**Layout:** the header, main content, and footer are capped at `900px` wide and centred with `margin-inline: auto`, so the page reads comfortably on big screens. Each section gets `64px` of breathing room top and bottom.

**Shapes:** buttons and skill tags use `border-radius: 9999px` for a full pill shape. The photo, video, and form fields get softer rounded corners.

---

## What Was Styled, Section by Section

The stylesheet is split into stages, one per part of the page:

| Stage | Part of the page | What the CSS does |
|---|---|---|
| 0 | Fonts + reset | Imports Roboto, removes default margins and padding, sets `box-sizing: border-box` |
| 1 | Page layout | Centres the content at a max width of 900px, spaces out sections |
| 2 | Typography | Heading sizes and colours, paragraph spacing, readable line length |
| 3 | Header + nav | Bottom border, inline nav links with no underline or bullets |
| 4 | Hero | Large `48px` name headline and a bigger intro paragraph |
| 5 | Buttons | Black pill buttons shared by three elements through one `.btn` class |
| 6 | About | Rounded portrait, skills list styled as pill tags |
| 7 | Work | Video frame with no border and rounded corners |
| 8 | Resume | Clean table: collapsed borders, uppercase column headers, row dividers |
| 9 | Contact | Full-width form fields with rounded borders and labels above them |
| 10 | Footer | Top divider, contact details, links without underlines |

---

## Project Structure

```
gomycode-css-project/
├── css/
│   └── portfolio-site.css   ← all the styles
├── images/
│   ├── enoch.png            ← profile photo
│   └── html5.png            ← favicon
├── CV (1).pdf               ← downloadable resume
├── portfolio-site.html      ← the page
└── README.md
```

---

## How to View It

1. Clone the repo:
   ```bash
   git clone https://github.com/oguna-design/gomycode-css-project.git
   ```
2. Open `portfolio-site.html` in your browser.

No installs or build step. You need an internet connection for the Roboto font to load from Google Fonts.

---

## What I Practised

- **Linking a stylesheet** and keeping CSS in its own folder
- **Selectors:** element (`h2`), ID (`#about`), class (`.btn`), descendant (`header nav a`), and grouped (`h1, h2, h3`)
- **The box model:** `margin`, `padding`, `border`, and `box-sizing: border-box`
- **Display:** turning block-level list items into `inline-block` to build a horizontal nav and pill tags
- **Web fonts:** loading Roboto from Google Fonts with `@import`
- **Reusable classes:** one `.btn` class styling three different elements (a link, a download link, and a button)
- **Tables:** `border-collapse`, caption styling, and cell padding
- **Forms:** making inputs, a dropdown, and a textarea look consistent

---

## Built With

- HTML5
- CSS3
- Google Fonts (Roboto)
- VS Code
- Git & GitHub

---

**Author:** Enoch Oguna · [GitHub](https://github.com/oguna-design)
