All of the research themes are written in `mdx`. Each theme has its own dedicated page that can be found under

> /src/pages/research-themes/[filename].mdx

Content that can be updated
- research themes

Please update these files according to the `mdx` [api](https://github.com/sjyurbanlab/website-build/wiki/Mdx-API) as documented.

## Important note to create / update the name of / delete a research theme
Do not create / update the filename of / delete any `mdx` pages in this directory. If this is absolutely necessary, please contact a web developer, or [Sean](mailto:seanchok@gmail.com), the original programmer who created this site.

### For web developers helping to manage a new research theme
There are 2 places to take note of.

1. An `mdx` file with a `[filename].mdx` signature under the `/src/pages/research-themes` directory.

2. An `/src/routes.ts` file with `Route` objects in the `Research Themes > childrenRoutes` array. Name the `path` with the `[filename]` of the `mdx` file previously created; name the `title` as a sensible string. The `path` will be used as part of the accessible url, and the `title` will be used as part of the navigation bar.