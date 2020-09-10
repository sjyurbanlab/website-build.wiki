Welcome to the website wiki!

This website was build with the purpose of enabling content writers to easily update without the need to study web dev. The two core features that allow content to be written and managed are the use of `.json` and `.mdx` files.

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