This is a compilation of the API of every available react component that can be used in writing `mdx` pages. Pay close attention to the data type, and `Required` column while using any of these components. Each component's documentation includes its API, and 1 to 2 examples.

# Table of Contents


# Special data types
There are some special data types that require additional attention, and research if they are to be used. In general, most of them are not required.
1. `CSSProperties`
This is supposed to be a special javascript `object` written according to the [css api](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Properties_Reference). CSS (Cascading style sheets) as the name suggests is a method for web developers to style html. It is important to study and understand what it is before writing any `CSSProperties`

# Title and SubTitle
There are 2 kinds of title-text available for use: the `Title` which should only be used once per page, at the very top; and the `SubTitle` which should be used whenever a new section of the page is written.

## `Title`
Name | Required | Type | Default | Description
--- | --- | --- | --- | ---
center | false | boolean | false | Horizontally center the title text
style | false | CSSProperties | null | Additional css properties applied to the html `<p>` tag.

Examples:
```jsx
<Title>Simple Title</Title>

<Title center={true}>A Centered Title</Title>

<Title center>Another Centered Title</Title>

<Title style={{color: 'red'}}>A Red-colored Title</Title>
```

## `SubTitle`
Name | Required | Type | Default | Description
--- | --- | --- | --- | ---
center | false | boolean | false | Horizontally center the title text
style | false | CSSProperties | null | Additional css properties applied to the html `<p>` tag.

Examples:
```jsx
<SubTitlee>Simple SubTitle</SubTitle>

<SubTitle center>A Centered SubTitle</SubTitle>

<SubTitle style={{backgroundColor: 'blue'}}>A Subtitle with a blue background</SubTitle>