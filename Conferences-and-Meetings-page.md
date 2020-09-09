The conferences and meetings page provides information about pas and upcoming seminars, conferences, and meetings with outside organisations.

> /src/assets/data/team-activities/conferences-and-meetings.json

Content that can be updated
- conferences and meetings

```
{
  "1": { // unique id
    "title": <string>, // "Sustainable environmental adaptation strategies towards smart and healthy cities (Invited talk)"
    "organiser": <string>, // "Research Seminar of HKU Geography"
    "location": <string>, // "Online via Zoom"
    "labParticipants": [
      array of <string>
      // "Dr. Jiyun Song", "Dachuan Shi"
    ],
    "link": <optional-string>, // "https://google.com"
    "eventPeriodStart": <optional-date>, // "2020-09-05T02:00:00.000Z"  (only the day, month, and year will be shown, so the time doesn't matter)
    "eventPeriodEnd": <optional-date>, // "2020-09-05T02:00:00.000Z"
    "logos": [
      <optional> array of <string>
      // "https://sjyurbanlab.github.io/website-assets/...", "https://sjyurbanlab.github.io/website-assets/..."
    ]
    "photos": [
      <optional> array of <string>
      // "https://sjyurbanlab.github.io/website-assets/...", "https://sjyurbanlab.github.io/website-assets/..."
    ],
    "publishableResults": [
      <optional> array of
      {
        "name": <string>, // "Novel Understanding ..."
        "date": <date>, // "2020-09-05T02:00:00.000Z"
        "authors": [
          <optional> array of <string>
          // "Dr. Song", "Dachuan Shi"
        ],
        "link": <optional-string>, // "https://google.com"
        "externalCollaborators: [
          <optional> array of <string>
          // "University of Surrey", "Dr. Anthony", "HKU Faculty of Business"
        ],
      }
    ]
  },
  "2": { // unique id
    // same as above
  },
  // as many as needed
}
```