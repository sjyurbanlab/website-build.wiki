This is a compilation of the API of every available react component that can be used in writing `mdx` pages. Pay close attention to the data type, and `Required` column while using any of these components. Each component's documentation includes its API, and 1 to 2 examples.

# Table of Contents
- [General Notes](#general-notes)
  * [Special Data Types](#special-data-types)
  * [Attributes Formatting](#attributes-formatting)
- [Components](#components)
  * [Title and SubTitle](#title-and-subtitle)
  * [Image](#image)
  * [Spacers](#spacers)
  * [Interactive Components](#interactive-components)
- [Adding more Components](#adding-more-components)

# General Notes
## Special Data Types
There are some special data types that require additional attention, and research if they are to be used. In general, most of them are not required.
1. `CSSProperties`
This is supposed to be a special javascript `object` written according to the [css api](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Properties_Reference). CSS (Cascading style sheets) as the name suggests is a method for web developers to style html. It is important to study and understand what it is before writing any `CSSProperties`

## Attributes Formatting
The attributes do not need to be ordered like the way the tables below look like. For example:

```jsx
<Title center style={{color: 'red'}} />What a Title</Title>

<Title style={{color: 'red'}} center />What a Title</Title>
```
These 2 use cases for `Title` are essentially identical.

# Components
## Title and SubTitle
There are 2 kinds of title-text available for use: the `Title` which should only be used once per page, at the very top; and the `SubTitle` which should be used whenever a new section of the page is written.

### `Title`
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

### `SubTitle`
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

## Image
The image component is a block level component that is able to handle sensible dimensions by passing a semantically-designed size attribute.

### `Image`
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

<Image src={"https://sjyurbanlab.github.io/website-assets/..."} alt={"building sketch"} size={"extra large"} center rounded fallbackSrc={"https://sjyurbanlab.github.io/website-assets/..."} />
```

## Spacers
### `Section`
This applies some vertical spacing in the form of a top margin. It also applies a little bit of spacing for each block level child component inside.
Name | Required | Type | Default | Description
--- | --- | --- | --- | ---
className | false | string | | Additional class names applied to the html `<div>` tag
largerSpacing | false | boolean | false | Provide 50% more vertical spacing when set to `true`

**Note that this component cannot be used in the `OtherMembers.mdx` file.**

Examples:
```
<Section>
  Some other pieces of content can be written here.
</Section>

<Section largerSpacing>
  There is now more spacing on top of me.
</Section>
```

## Interactive Components
### `Button`
An emerald green button is rendered. This component should be rarely used as there is rarely a need for buttons in pages with static content only.

Name | Required | Type | Default | Description
--- | --- | --- | --- | ---
className | false | string | | Additional class names applied to the html `<button>` tag
shouldOverrideClassName | false | boolean | false | Determines if the provided `className` should completely override the underlying `className` (this action is a bit more dangerous in terms of css styling)

Examples:
```jsx
<Button>Click me, but I don't really do anything</Button>

<Button className={"block mx-auto"}>By using tailwindcss classes, I am now centered horizontally</Button>
```

### `Link`
A cobalt blue hyperlink to open a new tab in the browser (default behavior).

Name | Required | Type | Default | Description
--- | --- | --- | --- | ---
className | false | string | | Additional class names applied to the html `<a>` tag
shouldOverrideClassName | false | boolean | false | Determines if the provided `className` should completely override the underlying `className` (this action is a bit more dangerous in terms of css styling)
shouldOpenNewTab | false | boolean | true | Determines if a new tab should be opened for the link

### `VideoPlayer`
A video player that is compatible with most video providers like youtube and vimeo. The video aspect ratio has been set to a hard constraint of 16:9, and the width adjusts itself sensibly according to the screen size. The API is inherited from `ReactPlayerProps` in the powerful `react-player` library used for this component. For a full list of available attributes, please see their [official documentation](https://www.npmjs.com/package/react-player).

Some of the most important attributes are provided here.

Name | Required | Type | Default | Description
--- | --- | --- | --- | ---
url | true | string | | The url of a video or song to play
playing | false | boolean | false | Should pause or play the media
loop | false | boolean | false | Should loop the media
controls | false | boolean | true | Should display native player controls (based on video source)
volume | false | number, or `null` | `null` | Set the volume of the player, between `0` and `1` (`null` uses default volume on all players; that means its usually 100% volume)
muted | false | boolean | false | Mute the player (only works if `volume` is set)

**Note that the original `controls` attribute in the library defaults to `false`, but it has been set to `true` for ease of usability for this website.**

Examples:
```jsx
<VideoPlayer url={"https://www.youtube.com/watch?v=LXb3EKWsInQ&ab_channel=Jacob%2BKatieSchwarz"} />

<VideoPlayer url={"https://www.youtube.com/watch?v=LXb3EKWsInQ&ab_channel=Jacob%2BKatieSchwarz"} volume={0.5} muted loop />
```

# Adding more Components
For web developers familiar with react, it is possible to add more react components that can be used in writing `mdx` content. There are 2 directories that store these components.

> /src/components/generic/app

> /src/components/mdx

All of the react components stored here can be exported in their relevant directory `index.ts`. Then everything in `/src/components/mdx/index.ts` gets imported into an `MDXProvider` component provided by the `gatsby-plugin-mdx` library such that declarative component calls can be used in any `mdx` file.

**If mutations have been made to these components, please write the appropriate documentation in the [Components](#components) section above in this wiki page.**