# Codebook for variable S (public accessibility page)

Status: VERSION 1.0, LOCKED on 18 December 2026. Code with this version only. A change after the lock needs a row in `DEVIATIONS.md` before the coding that it affects.
Writing rules: ASD-STE100 writing rules (Issue 9, without the dictionary), then C7.
Protocol: `REMEASUREMENT_PROTOCOL.md`, section 8.2 (tag `protocol-v1`), and the row of 2026-12-18 in `DEVIATIONS.md`
("Variable S, addition before the coding of S", commit `d9603d5`).

Changes from 0.1: two codes for each row (`S_field` and `S_search`); search procedure (section 5B); new columns (section 8);
practice rows P11 and P12; expected codes for both procedures.
Changes from 0.2 (review before the lock, 18 December 2026; the author delegated the review and the lock):
(1) A1 needs a conformance status; a contact or a feedback form alone is A4 (sections 4 and 6). In 0.2, the A1 text listed a contact as enough
for A1, and the A4 text called a page with only a feedback form A4, so a page with only a contact had two codes.
(2) Part B searches also with the word for accessibility in the language of the site (section 5B), because many systems in the dataset are not
in English. (3) The search box of a Storybook counts as a site search. (4) The web search engine is fixed (Google). All 12 practice rows keep
their expected codes under version 1.0.

## 1. Purpose

This codebook tells two coders how to give two codes (A0 to A4) to each row of the Design Systems Documentation Dataset.
The codes show what kind of public accessibility page the design system has.

- `S_field`: the code from the field `accessibility` only. This is the primary definition of the protocol.
- `S_search`: the code after a fixed search of the documentation site. This is an added measure, recorded in `DEVIATIONS.md` before the coding.

## 2. Unit and source

1. Unit: one row of `data/design_systems.csv` of the Design Systems Documentation Dataset, at commit `7301238` (T1). There are 297 rows.
2. Source for `S_field`: the field `accessibility`. Also use `name` and `docs_url` to identify the design system.
3. Source for `S_search`: the field `accessibility` and the documentation site at `docs_url`.
4. Code all 297 rows. Do not skip a row.
5. Both codes describe the pages on the date of coding. Record that date.

## 3. Blinding

1. Do not open the Design System Artefacts Dataset.
2. Do not look at the repository of the design system (files, folders, tests, dependencies, CI, package.json).
3. If `docs_url` is a GitHub repository page, read only the README text on the front page of the repository. Do not open files, folders or other tabs.
4. Do not look at the codes of the other coder until both coders have finished.
5. Do not discuss rows with the other coder before both coders have finished.

## 4. Codes

| Code | Name | Definition |
|---|---|---|
| A1 | Formal statement | A page, specific to the design system, that states its accessibility conformance status. It gives at least one of these: the standard and level that the system meets, partly meets or does not meet (for example "meets WCAG 2.1 AA in part"); the result or date of an accessibility audit; a list of known accessibility problems. The page can also give a contact. The title does not have to use the word "statement". A target alone ("we aim for WCAG 2.1 AA") is not a status. |
| A2 | Guidance page | A page, specific to the design system, that tells designers or developers how to make accessible products with the system (principles, component guidance, testing, writing for accessibility). It is not a statement. |
| A3 | Organisation page | A page about accessibility that belongs to the organisation as a whole (company, university, government site, platform), not to the design system. |
| A4 | Claim without page | The design system claims accessibility in text (for example "WCAG AA compliant" or "built-in accessibility"), but it has no page of type A1, A2 or A3. A page that holds only a feedback form, only a contact for accessibility feedback, or only an accessibility widget, with no status and no guidance, is also A4. |
| A0 | Not stated | No accessibility page and no accessibility claim. |

"Specific to the design system" means: the page is on the site of the design system, or its title or text names the design system or its components.

A section of a component page (for example "Accessibility" under the Button component) is guidance (A2) only if the site has
at least one page or section whose main topic is accessibility. Accessibility notes that are spread over component pages,
with no such page or section, give A4.

## 5. Procedure for each row

Do part A, then part B, for the same row.

### 5A. Code `S_field`

1. Read the field `accessibility`.
2. If the field is `not stated`, give A0. Go to part B.
3. If the field has one or more URLs:
   1. Open each URL in a browser. Record the date.
   2. If the page does not load, open the Internet Archive (web.archive.org) snapshot that is nearest to 14 November 2026. Record that you used it.
   3. If no snapshot exists, code from the text of the field only. Record "page unavailable".
4. If the field has text and no URL, code from the text of the field only.
5. Use the decision steps in section 6.
6. Record the code and the evidence (section 8).

### 5B. Code `S_search`

Time limit: 5 minutes for each row. Start a timer.

1. Start with the pages of part A, if any.
2. Open `docs_url`. If `docs_url` is empty or does not load, search the web for the name of the design system and open its official documentation site. Record this in the note.
3. Look in the main navigation, the side menu and the footer for these words: Accessibility, A11y, Accessible, Inclusive, Inclusion.
   If the site is not in English, look also for the word for accessibility in the language of the site (use a browser translation to find it,
   for example toegankelijkheid, saavutettavuus, Barrierefreiheit, accessibilité, accesibilidad, tillgänglighet). Record the word in the note.
4. If the site has a search box, search for "accessibility", then for "a11y".
   If the site is not in English, search also for the word of step 3. The search box of a Storybook counts as a site search.
5. Do a web search with Google, limited to the domain of the documentation site: `site:<domain> accessibility` (and `site:<domain> <word of step 3>`
   if the site is not in English). Open at most the first 5 results on that domain. If you must use another search engine, record its name in the note.
6. Stop when you find an A1 page, or when the time limit ends.
7. Use the decision steps in section 6 on all pages that you found, the pages of part A included.
8. Record the code, the URL that decided it, the step that found it (section 8) and the minutes used.

`S_search` is never lower than `S_field` in the order A1, A2, A3, A4, A0, because part B starts with the pages of part A.

## 6. Decision steps

Use the first step that applies.

1. Is there a page that is specific to the design system and that states its conformance status (section 4, A1)? Give A1.
2. Is there a page that is specific to the design system and that gives accessibility guidance? Give A2.
3. Is there an accessibility page of the organisation as a whole? Give A3.
4. Is there a claim in text, or a page with only a feedback form, a contact or a widget? Give A4.
5. Otherwise, give A0.

## 7. Hard cases

1. A page is both a statement and guidance: give A1.
2. There is more than one page: code each page with the steps above. Give the highest code in the order A1, A2, A3, A4, A0.
3. A statement page of the organisation covers the design system site by name: give A1. If it does not name the design system site, give A3.
4. The page is general platform or product documentation (for example accessibility documentation of an operating system), not the design system: give A3.
5. The field text says "not a formal statement" but the page meets the A1 definition: code the page, not the field text. Record this in the note.
6. The page is in a language that you cannot read: use a browser translation. Record this in the note.
7. You are not sure between two codes: give the code that the decision steps give, and record "unsure" and the other code.
8. Part B finds a page on a site that is not the documentation site of this design system (for example a blog post or a third-party article): do not use it.

## 8. What to record

One line for each row, in the coding sheet:

| Column | Content |
|---|---|
| `id` | Row id from the dataset |
| `field_code` | `S_field`: A0, A1, A2, A3 or A4 |
| `field_url` | The URL that decided `field_code` (empty for A0) |
| `field_archive` | yes if you used an Internet Archive snapshot for part A, else no |
| `field_confidence` | sure or unsure |
| `field_alt_code` | The other code, if unsure |
| `search_code` | `S_search`: A0, A1, A2, A3 or A4 |
| `search_url` | The URL that decided `search_code` (empty for A0) |
| `search_step` | field, navigation, site_search, web_search or none |
| `search_minutes` | Minutes used in part B (whole number) |
| `search_confidence` | sure or unsure |
| `search_alt_code` | The other code, if unsure |
| `accessed` | Date you coded the row (YYYY-MM-DD) |
| `note` | Short reason, in one sentence |

## 9. Training, locking and agreement

1. Training: both coders read this codebook and code 12 practice rows that are not from the dataset (written by the author). They compare and discuss only the practice rows.
2. The codebook was locked before the training (version 1.0, 18 December 2026; SHA-256 and commit in the protocol repository). If the training shows
   a problem in the wording, the change goes into `DEVIATIONS.md` before any row of the dataset is coded, and the new version is locked in the same way.
3. Each coder codes all 297 rows alone.
4. Agreement (protocol 8.1 and 8.2): raw agreement, Cohen's kappa and Gwet's AC1, each with a 95% bootstrap interval, for all 297 rows and for the units of the analysis, separately for `S_field` and for `S_search`.
5. After agreement is calculated, the coders resolve each difference by discussion. The resolved codes go into the analysis. Record each resolution.

Time: part A takes about 1 minute for a `not stated` row and a few minutes for a row with a URL; part B takes at most 5 minutes.
For 297 rows, plan about 15 to 25 hours for each coder.

## 10. Practice rows (training only)

These rows are invented. They are not in the dataset. The pages do not exist: each row describes what the field and the site show.
Code each row with sections 5 to 7. The expected codes are in the last column (`S_field` / `S_search`); hide them before training.

| # | Design system | Field `accessibility` | What the pages show | Expected |
|---|---|---|---|---|
| P1 | Lumen DS | not stated | No accessibility page or claim on the site; the searches find nothing. | A0 / A0 |
| P2 | Harbor UI | https://harbor-ui.example/accessibility-statement | Title "Accessibility statement for Harbor UI". Says the site meets WCAG 2.2 AA in part, lists two known problems, gives an e-mail for feedback. | A1 / A1 |
| P3 | Orbit Kit | https://orbit-kit.example/foundations/accessibility | Principles for colour contrast, focus order and labels, with examples for each Orbit component. No conformance status. | A2 / A2 |
| P4 | Civic Blocks | https://city.example/accessibility | Accessibility statement of the city web portal. It does not name Civic Blocks or its site. The Civic Blocks site has no accessibility page. | A3 / A3 |
| P5 | Pine Components | Built-in accessibility claim (no formal statement) | No page; the README says "accessible by default". | A4 / A4 |
| P6 | Atlas Design | https://atlas.example/accessibility ; https://atlas.example/accessibility-statement | First page: guidance for developers. Second page: statement with WCAG 2.1 AA status and a contact. | A1 / A1 (hard case 2) |
| P7 | Nova Kit | https://nova.example/a11y (not a formal statement) | The page gives the conformance level, the date of the last audit and a contact. | A1 / A1 (hard case 5) |
| P8 | Quill DS | https://platform.example/docs/accessibility | Accessibility documentation of the operating platform that Quill runs on. It does not name Quill. The Quill site has no accessibility page. | A3 / A3 (hard case 4) |
| P9 | Ember UI | https://ember-ui.example/accessibility | Page with a feedback form only: "Report an accessibility problem". No statement, no guidance. | A4 / A4 |
| P10 | Granite DS | https://granite.example/accessibility | Page has guidance and also a short section "Our commitment: we aim for WCAG 2.1 AA" with no status, no known problems and no contact. | A2 / A2 (the short commitment does not meet A1) |
| P11 | Delta UI | not stated | The footer of the documentation site links to "Accessibility": principles and keyboard guidance for Delta UI components. | A0 / A2 |
| P12 | Fjord DS | not stated | The navigation has no accessibility item. The site search for "accessibility" finds "Accessibility statement for the Fjord DS website", with WCAG 2.1 AA status and a contact. | A0 / A1 |

## 11. Coding sheets

- `coding_sheet_S_coder1.csv` and `coding_sheet_S_coder2.csv` on the author's Mac, folder `~/design-systems-t2/coding-S/`.
- 297 rows from `data/design_systems.csv` at commit `7301238c24257be72bbfa224bf599ce13220e972`
  (file SHA-256 79591e1157ab203f4d47af0888cfe69b427feff535015ae01c80603502256263).
- Columns: `id`, `name`, `docs_url`, `accessibility`, then the empty columns of section 8. No field from the Artefacts Dataset.
- Sheets of version 0.1 (one code): SHA-256 f3dd0776bde5db34eed6649410ba1b500f94ab9a2074f26a40665be5e833eb56 (empty, both identical).
- Sheets of version 0.2 (two codes): `coding_sheet_S_coder1_v02.csv` and `coding_sheet_S_coder2_v02.csv`,
  SHA-256 dd43a48567bf4bb04725a7e136de6c84a732f2745178f8db5a23de830b8da93a (empty, both identical); note in `coding-S/README_sheets.txt`.

## 12. Open items for the author

1. Language of the codebook: English (decided by the author, 18 December 2026).
2. Lock: done on 18 December 2026 (version 1.0), file `CODEBOOK_S.md` in the protocol repository; see the commit for the SHA-256.
3. Second coder: the time estimate in section 9 is for each coder.
