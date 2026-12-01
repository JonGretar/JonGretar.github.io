# jongretar.com

Open `index.html` directly to preview the site. GitHub Pages deploys the checked-in HTML, CSS, custom domain, and WebFinger endpoint on pushes to `main`.

After changing Tailwind classes in `index.html`, regenerate the stylesheet from the repository root:

```sh
npx --yes tailwindcss@3.4.19 --content ./index.html --output styles.css --minify
```
