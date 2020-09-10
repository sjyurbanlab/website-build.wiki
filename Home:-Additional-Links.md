The additional links component is group of links that supplement more information to the website. Links to research profiles on other sites should be put here.

> /src/assets/data/home/additional-links.json

Content that can be updated
- publications
- other links

### publications
```
"publications": {
  "1": { // unique id
    "link": <string>, // "https://www.researchgate.net/profile/Jiyun_Song"
    "title": <string>, // "Prof. Song's profile on Research Gate" (text that appears on top of the link)
  },
  "2": {
    // same as above
  },
  // as many as needed
}
```

### other links
```
"otherLinks": {
  "1": { // unique id
    "link": <string>, // "https://www.mech.hku.hk/academic-staff/Song-J."
    "title": <string>, // "Prof. Song's from HKU Mechanical Engineering Department" (text that appears on top of the link)
  },
  "2": {
    // same as above
  },
  // as many as needed
}
```