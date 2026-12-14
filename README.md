# Atlas redirect

This repository only redirects `atlas.hsma.co.uk` to the Atlas's new home:

- **Website:** <https://healthcare-atlas.github.io/directory/>
- **Code and issues:** <https://github.com/healthcare-atlas/directory>

`index.html` redirects the homepage. `404.html` catches every other address and forwards it to the same page on the new site, so old links keep working.

The site is plain HTML, served by GitHub Pages from the `main` branch. There is nothing to build.
