All of the projects are written in `mdx`. Each project has its own dedicated page that can be found under

> /src/pages/projects/ongoing-projects/[filename].mdx

> /src/pages/projects/past-projects/[filename].mdx

Content that can be updated
- ongoing projects
- past projects

Note that the `[filename]` is going to be part of the url of the site.

Please update these files according to the `mdx` [api](https://github.com/sjyurbanlab/website-build/wiki/Mdx-API) as documented.

It is possible to create as many project pages as necessary.

### mdx frontmatter

Each project `mdx` file has a frontmatter section containing the key details of the project.

```
---
title: <string> // Synergistic effects of facial masks and respirators on human thermal, dermal, and respiratory regulations
fundingBody: <optional-string> // HKU Faculty of Engineering COVID-19 Action Seed Funding
fundingAmount: <optional-string> // 120,000 HKD
investigators: <optional-string> // Dr. Jiyun Song (PI)
projectStart: <optional-string> // 2020-08-01
projectEnd: <optional-string> // 2021-07-31
---

// note that the <string>s have no double quotes here

begin writing mdx content here
```