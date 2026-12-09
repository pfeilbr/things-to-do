# Research brief: `colleges` (Colleges nearby) tab

The repeatable recipe for filling, or refreshing, a city's Colleges tab (`T_COLLEGE` in
index.html, key `colleges`). New Haven (`data-newhaven.json`) is the pilot: read its `colleges`
rows first, because they set the voice, length and level of detail. The tab carries `opt:1` and
sits in every layout, so a city shows it only once its data file has a `colleges` key;
`tests/data/schema.test.js` lists it in `OPTIONAL_TABS`. Roll it out city by city.

The question the tab answers: *which campuses are within reach, and what on them is worth
going to?* A campus is a public place with free museums, lectures, concerts, games, a good
library to work from, a quad to walk, and a student-district strip to eat and go out on. Write
each row for someone who isn't enrolled there.

## Output: one file per city

Write a JSON array to `<rows-dir>/<data-file-stem>.colleges.json` (`data-nyc.colleges.json`;
Philly's file is `data.json`, so `data.colleges.json`). Then import:

    python3 scripts/events.py import <rows-dir> --new-tab     # --dry-run first to preview
    python3 scripts/events.py coverage --tab colleges --min 8

Each row:

    {"n": "Yale University", "c": "Research university", "s": "Summary", "u": "https://source", "r": null, "rc": null, "ll": [lat, lon]}

- **`n`**: the institution's name ("Quinnipiac University"). Name a branch campus when the name
  alone is ambiguous ("UConn Waterbury"). Unique within the city's file across all tabs: a campus
  museum already in `spots` keeps its own row there, and the college row names the institution.
- **`c`**: use ONLY these spellings: `Research university`, `University`, `Liberal arts college`,
  `State university`, `Community college`, `Art & design school`, `Music conservatory`,
  `Service academy`, `Seminary`, `Specialty college`.
- **`s`**: 150–380 characters. Lead with size and type (undergrad + grad enrollment, public or
  private), then what's open to the public: free museums and galleries, the arena or stadium and
  its marquee team (Division I or not), concert halls and series, public lectures, the library
  (and whether a visitor can work there), the campus walk worth taking, the student strip nearby.
  No admissions-brochure language, no rankings, and no claim the source doesn't support. Every
  summary must be unique across the whole repo.
- **`u`**: the institution's own site (the visitor or about page beats the homepage).
- **`r`/`rc`**: `null` unless a source gives a Google rating and review count for the campus.
- **`ll`**: the main campus's coordinates, from OpenStreetMap Nominatim
  (`https://nominatim.openstreetmap.org/search?q=...&format=json&limit=1`, generic User-Agent,
  1 request per second). Use the central quad or main building, not an outlying lot. NEVER look
  up or write the city's origin point.
- Do NOT include `d`/`t`; `events.py` computes them.

## What to find

8–16 accredited, degree-granting institutions with a physical campus, sorted by the tab by
distance. Reach about a 60-minute drive from the city's `place` (a campus guide such as Ithaca
keeps to its own valley). Include every four-year college in that radius, then the community
colleges and specialty schools that have something a visitor would use (a planetarium, a
theater, a public gallery). Skip online-only schools, for-profit career schools, branch offices
with no campus life, and schools that are closed or announced closing.
