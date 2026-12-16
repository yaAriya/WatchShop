# Watch Page

## About the project
This is a small static web page project about luxury watches.  
The page shows one main product (Zenith Defy Skyline) and a "Popular models" section with more watches.  
The project is written in plain HTML and CSS, with no JavaScript and no backend.

The page contains:
- one main product block with title, description, price and image
- a "Popular models" section with two more watches
- a "Buy watch" button that leads to another page

## Design and patterns
- **Semantic HTML structure**: the page is split into `header` and `main` sections.
- **BEM naming**: classes like `main-product__title`, `main-product__img`, `product__container` follow the block-element style.
- **Block-based layout**: each product is a separate block with image, title and description.
- **Relative paths**: all images and styles are connected with relative links (`./index.css`, `./images/...`).
- **Separation of content and styles**: HTML is in `index.html`, styles are in `index.css`.
- **Spacer blocks**: `<div class="spacer">` is used as a simple vertical gap between sections.

## Technologies
1. HTML5
2. CSS3 (`index.css`)
3. Google Fonts (`League Spartan`)
4. Responsive `viewport` meta tag
5. Relative file paths for images and styles
6. Semantic tags (`header`, `main`)
7. BEM-like class naming
8. No build tools, no frameworks, no JavaScript

## How to run
1. Download or clone the project folder.
2. Open `index.html` in any modern browser (Chrome, Firefox, Edge).
3. No server or build step is needed.

## Configuration and notes
- Main page: `index.html`
- Styles: `index.css`
- Images: `images/` folder
- The "Buy watch" button leads to `futurePage.html`, but this page is not created yet.
- Image file names contain spaces — it is better to rename them with hyphens.
- The `<head>` tag is not closed properly in the current file — it should be fixed.
- The page is not fully responsive yet.
