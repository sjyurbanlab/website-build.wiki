# Welcome to the website wiki!

This website was build with the purpose of enabling content writers to easily update without the need to study web dev. The two core features that allow content to be written and managed are the use of `.json` and `.mdx` files.

## Non-Developer Information
### File types
1. `.json` files

Content-based file with data extracted to be used by built React components for rendering.

2. `.mdx` files

Content-and-formatting-based file that allows content writers to create simple pages with a set of reusable React components for design consistency.

### Generic data types (for json)
If you are not familiar with programming concepts in general, please pay close attention to this section before moving on to the component-specific wiki pages. Computer programs generally come with several built-in data types; `json` has a few of those that you need to be familiar with.

1. `<string>`

text-based data like `"Dr. Song"`

2. `<number>`

numeric data like `2` and `3.4`

3. `<boolean>`

logical data like `true` or `false`

4. `<date>`

date data in the form of a string like `"2020-09-05T14:42:23.500Z"` in UTC time (equivalent to `GMT+8 5th September 2020 10:42:23.500pm`)

In the ensuing documentation for all of the components using `json` for data, `<string>` means that the value is a mandatory string type, and `<optional-string>` (prefixed by `optional`) means that the value is a string type, but the entire key in the `json` can be omitted as it is optional.

---
## Developer Information
This website is powered by Gatsby and React, styled with TailwindCSS, hosted using Github Pages, and managed at Github. It is integrated with a fundamental CI/CD setup that automatically deploys once a new commit is added to the `master` branch of this `website-build` repository. Website assets like images and pdf documents are hosted on the `website-assets` repository, which takes advantage of Github Pages as a rather powerful global cdn service providing static files to any web browser.

See this [site's project directory hierarchy](https://github.com/sjyurbanlab/website-build/wiki/Site-Project-Directory-Hierarchy).

### Gatsby and React
Gatsby has been chosen as the main engine for reading React components to generate static html files that can be served by Github Pages. Some advantages it provides include:
- out-of-the-box html file generation with a simple `gatsby build` command
  - these files are served with the url resembling the project's `pages` directory hierarchy
  - enables programmatically generating pages
  - makes generating pages a lot more intuitive
  - removes the need for router packages like `react-router`
- provides a powerful plugin for writing `mdx` pages, and converting these to html files
  - `mdx` is extremely useful for content creators, they can now focus more on content, and less on the intricacies of React (let alone web technologies)

Gatsby does come with several problems that may impact major upgrades in the future. Some problems include:
- a large dependency tree due to the need for various plugins
  - introduces maintainability and stability issues
  - a lot of security issues identifiable by Github / NPM may appear
- the `gatsby` core package can sometimes be unpredictable with its version updates
  - gatsby is designed to support a wide range of website creators, especially blog writers who obviously create static sites, rather than dynamic sites
  - updating the core package may lead to unintended consequences due to unintended bugs arising from inter-package operations

React is really powerful, and thankfully it is not too difficult to learn. There really isn't a reason not choosing it for our use cases.

### TailwindCSS
Tailwind is a utility-first CSS framework that allows developers to rapidly build custom designs for various viewport sizes. Its design language is highly intuitive, and encourages developers to truly understand how CSS works under the hood.

### Github Pages
Github Pages is a static file hosting service provided by Github, free-of-charge, accessible globally at the `.github.io` domain.

### Github
This needs no further description.