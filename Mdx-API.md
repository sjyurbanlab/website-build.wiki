This is a compilation of the API of every available react component that can be used in writing `mdx` pages. Pay close attention to the data type, and `Required` column while using any of these components. Each component's documentation includes its API, and 1 to 2 examples.

# Table of Contents


# General Notes
## Special Data Types
There are some special data types that require additional attention, and research if they are to be used. In general, most of them are not required.
1. `CSSProperties`
This is supposed to be a special javascript `object` written according to the [css api](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Properties_Reference). CSS (Cascading style sheets) as the name suggests is a method for web developers to style html. It is important to study and understand what it is before writing any `CSSProperties`

## Attributes ordering
The attributes do not need to be ordered like the way the tables below look like. For example:

```jsx
<Title center style={{color: 'red'}} />What a Title</Title>

<Title style={{color: 'red'}} center />What a Title</Title>
```
These 2 use cases for `Title` are essentially identical.

# Title and SubTitle
There are 2 kinds of title-text available for use: the `Title` which should only be used once per page, at the very top; and the `SubTitle` which should be used whenever a new section of the page is written.

## `Title`
Name | Required | Type | Default | Description
--- | --- | --- | --- | ---
center | false | boolean | false | Horizontally center the title text
style | false | CSSProperties | | Additional css properties applied to the html `<p>` tag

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
style | false | CSSProperties | | Additional css properties applied to the html `<p>` tag

Examples:
```jsx
<SubTitle>Simple SubTitle</SubTitle>

<SubTitle center>A Centered SubTitle</SubTitle>

<SubTitle style={{backgroundColor: 'blue'}}>A Subtitle with a blue background</SubTitle>
```

# Image
The image component is a block level component that is able to handle sensible dimensions by passing a semantically-designed size attribute.

## `Image`
Name | Required | Type | Default | Description
--- | --- | --- | --- | ---
src | true | string | | Image url
alt | true | string | | Image alt text which is show if the image url is invalid
isIntrinsicDimensions | false | boolean | false | Determine if the original pixel dimensions of the image should be used
size | false | "extra small", "small", "medium", "large", "extra large" | | Semantically-designed size that sets a fixed width and height which are adjusted to screen size
center | false | boolean | false | Horizontally center the image
rounded | false | boolean | false | Give rounded corners to the image
style | false | CSSProperties | | Additional css properties applied to the html `<div>` tag that wraps the `<img>`
className | false | string | | Additional class names applied to the html `<div>` tag that wraps the `<img>`
fallbackSrc | false | string | | Fallback image url in case the default url is invalid

**Note that either the `isIntrinsicDimensions`, or the `size` must be used (but not both at the same time); otherwise no image would be rendered.**

Examples:
```jsx
<Image src={"https://sjyurbanlab.github.io/website-assets/..."} alt={"building sketch"} isIntrinsicDimensions={true} />

<Image src={"https://sjyurbanlab.github.io/website-assets/..."} alt={"building sketch"} size={"medium"} />

<Image src={"https://sjyurbanlab.github.io/website-assets/..."} alt={"building sketch"} center size={"small"} />

<Image src={"https://sjyurbanlab.github.io/website-assets/..."} alt={"building sketch"} size={"extra large"} center rounded fallbackSrc={"https://sjyurbanlab.github.io/website-assets/..."}/>
```
