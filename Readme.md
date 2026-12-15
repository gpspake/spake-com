# spake.com

Static site built with [Hugo](https://gohugo.io/) and Tailwind CSS.

## Running locally

Prerequisites: [Hugo (extended)](https://gohugo.io/installation/) and Node.js with [pnpm](https://pnpm.io/).

```sh
# install Tailwind/PostCSS dependencies
pnpm install

# start the dev server with live reload at http://localhost:1313
hugo server
```

Add `-D` (`hugo server -D`) to include draft content.

## Building

```sh
hugo --minify
```

Output goes to `public/`. Pushes to `main` are built and deployed to GitHub Pages automatically (see `.github/workflows/deploy.yml`).
