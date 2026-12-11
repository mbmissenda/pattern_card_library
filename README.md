# pattern_card_library

An interactive library of assessment redesign ideas for the NDMU AI Faculty Learning Community, Module 3: *Assessment and Feedback: Formation over Detection*.

The page looks like a filing cabinet. Each drawer holds pattern cards for one course setting. Each card shows a familiar assessment, a redesigned version that makes student thinking visible, three steps to adapt it, and the rubric row to swap.

## What the cards are for

The cards are models, not templates to fill in. After faculty run the attempt test and their AI Displacement Scan flags an assessment, they open the drawer for their course setting, find a card close to their own assessment, and use it as a model for their redesign.

The examples are adapted from course topics that FLC participants are working on.

## Using the page

1. Open the drawer for your course setting: online asynchronous, online hybrid, or in person.
2. Browse the cards with the tabs, the Previous and Next buttons, the arrow keys, or by swiping. Check the "Look here if" tags for your scan result and assessment type.
3. Adapt the redesigned assessment to your course and swap the rubric row.

Each card has two buttons:

- **Print this card** prints only that card.
- **Copy rubric row** copies the new rubric row and its three performance levels.

Each drawer has its own link, so you can send faculty straight to their setting:

| Drawer | Link ending |
|---|---|
| Online asynchronous | `#async` |
| Online hybrid | `#hybrid` |
| In person | `#inperson` |

Example: `https://YOUR-USERNAME.github.io/YOUR-REPO/#hybrid`

## Cards in the library

**Online asynchronous**

| Card | Built from | Assessment type |
|---|---|---|
| Verify, then build | Materia Medica II | Monograph |
| Replay and rewrite | Patient counseling | Reflection journal |
| Flag, don't fix | Education and policy analysis | AI-permitted paper |
| Theory meets reality | Learning theory and practice | Reflection journal |
| Decision trail | Qualitative research proposal | Annotated bibliography |
| Show and explain | Anatomy and kinesiology for yoga therapy | Multimedia project |

**Online hybrid**

| Card | Built from | Assessment type |
|---|---|---|
| The case changes | Critical care pharmacotherapeutics | Flipped case discussion |
| Rehearse, then perform | Patient counseling simulation | Live counseling session |
| Interview prep loop | Residency preparation | Mock interview and CV |

**In person**

| Card | Built from | Assessment type |
|---|---|---|
| Show your search | Research literacy: PubMed | Search exercise |
| Spot the slip | Research literacy: critical appraisal | Article appraisal |
| Predict first | Undergraduate physics | Simulation lab |
| Checkpoint review | Undergraduate biology | Research review |
| Write the case | Introduction to health sciences | Case-based questions |

## Publishing on GitHub Pages

1. Create a repository, or open an existing one.
2. Upload `index.html` and this `README.md` to the root of the repository.
3. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
4. After a minute or two, the page is live at `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

Test **Print this card** and **Copy rubric row** on the live page before sharing it. Both are blocked in some embedded previews but should work on GitHub Pages.

## Adding or editing a card

All card content is in one list near the bottom of `index.html`, starting with `const cards=[`. To add a card, copy an existing entry, paste it after another one with a comma in between, and change the fields.

| Field | What it holds |
|---|---|
| `set` | The drawer: `'async'`, `'hybrid'`, or `'inperson'` |
| `from` | The course or topic the example comes from |
| `title` | The card's name, 2 to 4 words |
| `pat` | One sentence describing the pattern |
| `look` | Three "Look here if" tags: scan result, setting, assessment type |
| `before` | The original assessment, as students would see it |
| `after` | The redesigned assessment, as students would see it |
| `steps` | Three steps, each written as `['Bold start.','Rest of the sentence.']` |
| `rm` | The rubric row to remove: `['Row name.','Description.']` |
| `add` | The rubric row to add: `['Row name.','Description.']` |
| `lv` | Three performance levels, in order: full credit, partial, not yet |
| `fit` | One or two sentences on where AI fits |

Tips:

- Wrap text in single quotes. To use an apostrophe inside single-quoted text, write `’` (for example, `don’t`), or wrap that text in double quotes instead.
- The drawer labels and card counts update on their own.
- To check a change, open `index.html` in your browser before uploading it.

## Privacy

Examples use synthetic cases only. No card asks faculty or students to enter identifiable student work or real patient information into an AI tool.

## Credits

Created for the AI Faculty Learning Community at Notre Dame of Maryland University. Pattern examples are adapted from participants' course topics. Drafted with help from Claude.
