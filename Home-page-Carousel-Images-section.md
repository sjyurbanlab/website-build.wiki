The carousel images component is a carousel of images, each tagged with a title.

> /src/assets/data/home/carousel-images.json

Content that can be updated
- the carousel images

```
{
  "1": { // "1" is an id for the image, the id's would be used to sort the images to appear in sequence in the carousel
    "image": <string>, // "https://sjyurbanlab.github.io/website-assets/..."
    "title": <string> // "Awesome title"
  },
  "2": {
    ... // same shape as above
  },
  // add as many images as needed with unique id's
}
```