# SecureShop (static build)

Static export of the SecureShop smart-security-camera storefront, served by GitHub Pages at
https://rosie-builds.github.io/secureshop/

- Next.js 16 App Router, Tailwind CSS v4, built with `output: "export"` and `basePath: "/secureshop"`.
- Routes: `/`, `/categories/`, `/product/h6c/`, `/product/tapo/`, `/product/dahua/`, `/product/imou/`, `/cart/`, `/wishlist/`, `/account/`, `/search/`, `/checkout/`.
- PWA: `manifest.webmanifest` + `sw.js` with relative paths and scope `/secureshop/`, so Add to Home Screen installs standalone from the subpath.
- `.nojekyll` is required: without it GitHub's Jekyll step drops `/_next` and the site loads unstyled.
- This repository holds the built output, not the source project.

Product photos are bundled under `images/`; all icons, the logo and the hero artwork are CSS/SVG.

## Deployment

- GitHub Pages is served from the `gh-pages` branch (root). `main` holds the same built output.
- The site is a static export built with `basePath: "/secureshop"`, so every asset URL starts with `/secureshop/`.
- To publish an update, replace the contents of `gh-pages` with a fresh export and push.
