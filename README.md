# SecureShop (static build)

Static export of the SecureShop smart-security-camera storefront, served by GitHub Pages at
https://rosie-builds.github.io/secureshop/

- Next.js 16 App Router, Tailwind CSS v4, built with `output: "export"` and `basePath: "/secureshop"`.
- Routes: `/`, `/categories/`, `/product/h6c/`, `/product/tapo/`, `/product/dahua/`, `/product/imou/`, `/cart/`, `/wishlist/`, `/account/`, `/search/`, `/checkout/`.
- PWA: `manifest.webmanifest` + `sw.js` with relative paths and scope `/secureshop/`, so Add to Home Screen installs standalone from the subpath.
- `.nojekyll` is required: without it GitHub's Jekyll step drops `/_next` and the site loads unstyled.
- This repository holds the built output, not the source project.

Product photos are bundled under `images/`; all icons, the logo and the hero artwork are CSS/SVG.
