This page describes the project directory hierarchy, used to manage various files that build various sections of the website.

## Source code `/src`
All written source code is put into `/src` directory, which has a plethora of sub-directories.

### Assets `/assets`
The `/data` directory stores various `json` files for content creation. See each wiki page to find out more about the purpose and shape of each `json` file.

The `/images` directory is used to store images that get sent alongside the html package to web browsers, resulting in a smoother user experience compared to hosting images on the `website-assets` directory. However, due to the limitations of CodeSandBox project size, the overall directory size should not be larger than, say, `500kb`. Therefore, it should not be used to store any large static files; if need be, use the `website-assets` repository instead.

### Components `/components`
The `/generic` directory has various generic components that are highly reusable throughout the site. In particular, the `/app` sub-directory contains React components that are all callable in `mdx` files; see [here](https://github.com/sjyurbanlab/website-build/wiki/Mdx-API) for more information.

The `/footer`, and `/nav` directories implement the `Footer` and `NavBar` components present in the overall page `Layout`.

The `/others` directory contains even more sub-directories implementing content-agnostic components like a carousel, a pagination, a sidebar, etc. that can be used in various higher-level components.

The `/layout` directory contains a `PageContainer` (for implementing a viewport sensitive page container), and an `SEO` (for implementing site metadata configurable for each page using `react-helmet`).

The `/mdx` directory contains additional components (usable in `mdx` files) that are kept separate from the `/generic/app`.

The 

### Other files
`Layout.tsx` is the main `Layout` component used by every page. It provides the fixed navigation bar, and the footer. This component should be imported and used in every page-level component (in `/pages`) of the site.

`routes.ts` stores all of the routable url paths that are accessible by the navigation bar. Updating this file should come hand-in-hand with creating new / updating / deleting the page-level component files (file paths to be specific) in `/pages`. Changes here would be reflected directly in the navigation bar.

`tailwind.css` implements top-level CSS modules used by Tailwind to eventually generate the `tailwind.generated.css` file.

---
## Static files `/static`
Static files can be forcefully included in the `/public` directory built by Gatsby that ultimately gets served. This directory should not be used for static assets rendered within the site.

## Other Setup Files
### Gatsby
`gatsby-browser.js` implements various css module imports.

`gatsby-config.js` handles various Gatsby configurations like site metadata, and plugins.

### Typescript
`tsconfig.json` stores typescript configs.

### TailwindCSS
`tailwind.config.js` configures custom themes to set the `fontFamily`, `spacing`, `colors`, etc.

`postcss.config.js` tells the PostCSS plugin to remove unused tailwind utility classes present in the generated `tailwind.generated.css` file that is sent to web browsers. The removal reduces the packaged file's size, and avoids exceeding CodeSandBox's project size limit.

### Prettier
`prettierrc.js` configures project's prettier settings.

`.prettierignore` tells prettier to ignore some files.