The members page provides information about the members who are working, or had worked at the lab. There are 2 types of members
- key members (with a lot more detailed information and a dedicated section built using React components) written in `json`
- affiliated members (with minimal information) collectively written in `mdx`

> /src/assets/data/members/lab-lead.json // for Dr. Song
> /src/assets/data/members/member-groups.json // for key members separated into groups
> /src/components/members/OtherMembers.mdx // for affiliated members

Content that can be updated
- lab lead
- key member groups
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
  "email": <stirng>, //"jsong90@hku.hk"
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

### Key member groups
```
// member-groups.json file
{
  "Key Research Members: { // group name (this name will be rendered as a subtitle on the page)
    "1": { // unique id
      "avatar": <string>, // "https://sjyurbanlab.github.io/website-assets/members/dachuanshi/profile.jpg" (profile picture)
      "firstName": <string>, // "Dachuan",
      "lastName": <string>, //"Shi"
      "position": "PhD Student",
      "email": "shidc26@connect.hku.hk",
      "introduction": [
        "Dachuan became a Ph.D. student in the Department of Mechanical Engineering at the University of Hong Kong since July 2020. His current main research interests include micro-environment in facial masks and thermal comfort. Before this role, he received his Master's degree in Building and Civil Engineering in 2019, from Chongqing University, focusing on building energy efficiency and urban thermal environment, including monitoring, modelling, and simulation. From 2017 to 2018, he devised and carried out the exposure trails of 12 roofing products in Chengdu and Xiamen, studied the impact of natural aging on energy savings of high reflective flat roofs. In 2016, he joined the US/China joint research project ‘Experiment study of energy use comparison of the cool roof & green roof in office building’ facilitated by Chongqing University and Lawrence Berkeley National Laboratory. Additionally, he obtained his bachelor's degree in Building Environment and Facility Engineering in 2016, from Jiangsu University of Science and technology. In the past 7 years, he has published 8 SCI articles, got 5 patents, and numerous prizes, including 3 national-level prizes and the third prize of Jiangsu province, and he gained the China National Postgraduate Scholarship twice."
      ],
      "affiliationPeriodStart": "2020-06-30T16:00:00.000Z",
      "affiliationPeriodEnd": "2024-06-30T10:00:00.000Z",
      "cv": "https://sjyurbanlab.github.io/website-assets/members/dachuanshi/cv.pdf"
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

### Other members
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