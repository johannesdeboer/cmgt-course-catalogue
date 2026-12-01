# CMGT course catalogue (open data)

The course catalogue of **Creative Media and Game Technologies (CMGT)** at Saxion University of Applied Sciences, academic year 2026-2027, as one JSON file.

- Data: [`course-catalogue.json`](course-catalogue.json)
- Used by: https://www.cmgtsaxion.nl/course-catalogue/ and https://www.cmgtsaxion.nl/exchange/ (these pages fetch this file in the browser)
- Official source for codes and credits: the [Saxion course catalogue](https://www.saxion.edu/course-catalogue/2026-2027/bachelor?program=12ce2a65-bfe0-11e7-8a09-005056bc19a8)

You're welcome to build your own interface on this data. Found a mistake? Open an issue.

## Loading it

```js
const url = "https://raw.githubusercontent.com/johannesdeboer/cmgt-course-catalogue/main/course-catalogue.json";
const data = await fetch(url).then(r => r.json());
console.log(Object.keys(data.courses).length, "courses");
```

## Structure

| Key | What it holds |
|---|---|
| `version`, `academicYear`, `updated` | Schema version, academic year, date of the last change |
| `links` | Saxion catalogue URL, and `saxionCourse`: a URL template where `{saxionId}` is replaced by a course's `saxionId` |
| `disciplines` | `eng` Engineering, `des` Design, `art` Art, `pro` projects and professional development, `all` all roles: label and colour |
| `roles` | Year 1 roles (`level: "general"`: engineer, designer, artist) and year 2 roles (`level: "specific"`, with `parent`) |
| `semesters` | `s1` to `s4` (years 1 and 2), `y3` (semesters 5 and 6), `y4` (semesters 7 and 8) |
| `variants` | `bachelor` (4 years), `extension` (2 years), `exchange`: which semesters each one includes |
| `exchange` | For exchange students: `rules`, semester dates (`terms`), `applyUrl` and what to select when enrolling (`enrolAs`) |
| `courses` | Every course, keyed by id |

### Semesters

```json
"s2": {
  "label": "Semester 2", "year": 1, "season": "spring", "roleLevel": "general",
  "everyone": ["core-skills-2", "pbp-2", "project-new-horizons"],
  "tracks": {
    "engineer": { "required": ["shader-programming", "algorithms"],
                  "chooseOne": ["game-design", "interactive-storytelling", "sculpting", "environmental-art"] }
  }
}
```

- `everyone`: courses every student in that semester takes.
- `tracks`: per role (`roleLevel` says whether year 1 or year 2 roles apply). The student takes all `required` courses plus one of `chooseOne`.
- `electives` (semester 4): free electives that can replace the `chooseOne` course, in variants with `electives: true`.

### Courses

| Field | Meaning |
|---|---|
| `name`, `code`, `testCode`, `saxionId`, `ec` | As in the Saxion course catalogue (`null` when not known yet) |
| `discipline` | Key in `disciplines` |
| `kind` | `module`, `bootcamp`, `project`, `professional`, `elective`, `internship`, `minor-slot`, `minor`, `minor-course`, `graduation` |
| `format` | For example `Bootcamp` |
| `summary` | Description; paragraphs are separated by a blank line |
| `tools` | Software and techniques used |
| `exchange` | `true` when open to exchange students |
| `details.learningGoals`, `details.assessment`, `details.studentWork` | From the module manuals |
| `url` | Link to more information, when it isn't the standard Saxion catalogue page |
| Minors only | `short`, `offered` (`fall`/`spring`), `openTo`, `courses`, `choice` (pick one from each list), `links`, `external` (not run by CMGT), `exchangeOnly` |
| Minor courses only | `minorOf`: the id of the minor |

Assessment rubrics are not included yet.
