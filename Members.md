The members page provides information about the members who are working, or had worked at the lab. There are 2 types of members
- key members (with a lot more detailed information and a dedicated section built using React components) written in `json`
- affiliated members (with minimal information) collectively written in `mdx`

**Present Members**

> /src/assets/data/members/lab-lead.json

> /src/assets/data/members/member-groups.json

> /src/components/members/OtherMembers.mdx

**Alumni**

> /src/assets/data/members/alumnus-groups.json

> /src/components/members/OtherAlumni.mdx

Content that can be updated
- present members
  - lab lead (for Dr. Song)
  - key member groups (for key members)
  - other members (for other members)
- alumni
  - member groups
  - other members

### Lab lead
```
// lab-lead.json file
{
  "avatar": <string>, // "https://sjyurbanlab.github.io/website-assets/members/jiyunsong/profile.png" (profile picture)
  "firstName": <string>, // "Jiyun"
  "lastName": <string>, // "Song"
  "salutation": <string>, // "Prof./Dr."
  "position": <string>, // "Lab Lead"
  "email": <string>, //"jsong90@hku.hk"
  "cv": <optional-string>, // "https://sjyurbanlab.github.io/website-assets/..."
  "introduction": [
    array of <string>
    // "Dr. Song is ...", "She is also ..."
    // a list of comma-separated <string> such that each <string> is rendered as a stand-alone paragraph
  ],
  "researchInterests": [
    array of <string>
    // "Urban land-atmosphere interaction", "Urban hydro-climate"
  ],
  "academicMemberships": [
    array of <string>
    // "American Geophysical Union (AGU)", "American Meteorological Society (AMS)"
  ],
  "professionalMemberships": [
    array of <string>
    // "ISO expert observer ...", "Member of ..."
  ],
  "teachingList: [
    array of <string>
    // "MECH 3408 ...", "MECH 2414 ..."
  ]
}
```

### Key member groups / Key alumni
```
// member-groups.json or alumnus-groups.json file
{
  "Key Research Members: { // group name (this name will be rendered as a subtitle on the page)
    "1": { // unique id
      "avatar": <string>, // "https://sjyurbanlab.github.io/website-assets/members/dachuanshi/profile.jpg" (profile picture)
      "firstName": <string>, // "Dachuan"
      "lastName": <string>, //"Shi"
      "salutation": <optional-string>, // "Ir."
      "position": <string>, // "PhD Student"
      "email": <string>, // "shidc26@connect.hku.hk"
      "introduction": [
        array of <string>
        // "Dachuan became a Ph.D. student ..."
      ],
      "affiliationPeriodStart": <optional-date>, // "2020-06-30T16:00:00.000Z"
      "affiliationPeriodEnd": <optional-date>, // "2024-06-30T10:00:00.000Z",
      "cv": <optional-string> // "https://sjyurbanlab.github.io/website-assets/members/dachuanshi/cv.pdf"
    },
    "2": {
      // same as above
    },
    // as many as needed
  },
  "Research Assistants": { // group name
    "1": {
      // same as above
    },
    // as many as needed
  },
  // as many as needed
}
```

### Other members (Present and Alumni)
```mdx
// OtherMembers.mdx
<SubTitle>Other Affiliated Members</SubTitle>

**MSc dissertation supervision:**

[1] Cheng KH, Sustainable urban planning for cooler cities. (Ongoing)

[2] Lam MH, Green roof design for better building energy efficiency. (Ongoing)

[3] Lo CL, Green building design to enhance energy efficiency. (Ongoing)

[4] Lam CP, Green building operation to enhance energy efficiency (Ongoing).

[5] Lin HH, Impact of climate change on building cooling load in Hong Kong (Ongoing)

[6] Yang XY, Energy consumption of clothes dryers and dehumidifiers in Hong Kong (Ongoing)

**Capstone project supervision:**

[1] Au KY, Dung CH, Tse YY, Simulation of facial mask leakage using computational fluid dynamics models. (Ongoing)​
```