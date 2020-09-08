The news component is scrollable section of short news articles with a title, content, author, etc.

> /src/assets/data/home/news.json

Content that can be updated
- the news

```
{
  "1": { // unique id
    "title": <string>, // "Research Seminar ..."
    "content": <string>, // "Dr. Song will ..."
    "author": <string>, // "Dr. Song"
    "date": <string>, // "2020-09-05T14:40:00.000Z"
    "link": <optional-string>, // "https://google.com",
    "image": <optional-string> // "https://sjyurbanlab.github.io/website-assets/..." (this image is rendered as a small square)
  }
}
```

Only the latest 10 pieces of news, regardless of ordering sequence would be shown on the website.