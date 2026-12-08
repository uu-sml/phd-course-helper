# AGENTS.md

Maintenance guide for the SysCon PhD Course Helper (`https://uu-sml.github.io/phd-course-helper/`), a static site helping PhD students at the Division of Systems and Control (Dept. of Information Technology, Uppsala University) find relevant PhD courses and research schools.

## Hard Rules

- **Never run `git commit` or `git push`.** Only the maintainer commits and pushes.
- **Do not modify `README.md`** unless explicitly asked.
- **Preserve the site's design and behavior.** Keep `index.html` (layout, fonts, colors, tabs, sorting) untouched unless a change is explicitly requested.
- **Always visit and carefully read all available links** (course pages, syllabi, linked docs, registration pages) before drafting or updating an entry. Do not guess or invent details that aren't verified.
- **Always validate JSON** after edits and update `metadata.lastUpdated` (e.g., `"December 2026"`) in any JSON file you modify.

---

## Core Editorial Philosophy

Every entry should work like a **lightweight, accurate signpost** for a browsing PhD student:

1. **Expand first, then distill.** Read all provided text (emails, notes) and all linked pages so you have the full picture. Then shave away everything the student does not need *before* clicking through (full syllabus breakdowns, lecture schedules, grading/exam mechanics, prerequisites boilerplate).
2. **Never leak essential information.** This is the most important rule. If a detail is essential to decide or act (e.g., registration deadline, who to email, max participants, online/hybrid option, credit value) and is *not* already obvious on the linked page—or if there is no link at all (e.g., info came only from an email)—it **must** be preserved in the entry. When there is no link, write a fuller description so the student still has what they need.
3. **Consistency with sensible flexibility.** The formatting rules below are strong defaults, not rigid straitjackets. Course and school announcements vary wildly; stay close to the conventions, but when the available info doesn't fit neatly, choose the clearest, most intuitive phrasing for a student rather than forcing something awkward.

---

## Repository Structure

- `index.html` — Single-file frontend; fetches JSON from `dbase/`, sorts Courses and Schools newest-first by `year` then `semester` (`Winter > Fall > Summer > Spring`), groups by `{semester} {year}`, and renders optional `guides` above the list.
- `dbase/courses.json` — PhD courses (`metadata`, `courses`, optional `guides`).
- `dbase/schools.json` — Summer/winter/spring schools (`metadata`, `guides`, `schools`).
- `dbase/links.json` — Curated directory of external course pages (`metadata`, `links`).

---

## Entry Schema & Conventions

### Fields (`courses.json` and `schools.json`)

Required fields:
- `year` *(number)* — Calendar year for grouping/sorting (see semester rules below).
- `semester` *(string, Title Case)* — One of `"Spring"`, `"Summer"`, `"Fall"`, `"Winter"`.
- `title` *(string)* — Course or school title. Append `[X credits]` when a fixed credit value is known (e.g., `"Information Theory [12 credits]"`, `"Learning Theory and High-Dimensional Statistics [7 + 3 credits]"`, `"NLDL Winter School 2027 [2.5 credits]"`). Use the same `[X credits]` format for both courses and schools; omit it if no credit info exists (or if credits are variable/per-module, note it briefly in `contact` instead).
- `description` *(string)* — Short primer summarizing what the course/school is about.

Optional fields (**omit the field if unknown or not applicable**—avoid empty `""` placeholders):
- `code` *(string)* — Official course code or short school acronym (e.g., `"FEO3210"`, `"MLSS2027"`).
- `url` *(string)* — Link to the main information page (course homepage, syllabus, Google Doc, school site). Do **not** put a registration-only form (like a KURT/medfarm form) here unless it is the sole link available; registration links belong in `contact`.
- `when` *(string)* — When it runs.
- `where` *(string)* — Institution / location (and modality if notable).
- `contact` *(string, rendered as HTML)* — Contact person(s) and sign-up instructions.

Do **not** include a separate `credits` JSON field (`index.html` does not render it; credits live in `title`).

### Semester & Year Mapping

`index.html` sorts semesters within a year as `Winter > Fall > Summer > Spring`. That puts `Winter YYYY` right between `Fall YYYY` and `Spring YYYY+1`:

- **`Spring YYYY`**: Starts Jan–May (Swedish VT semester; includes Jan/Feb schools even if named "Winter School", since they occur early in `YYYY`).
- **`Summer YYYY`**: Runs primarily Jun–Aug (typical for summer schools).
- **`Fall YYYY`**: Starts late Aug–Nov and finishes within `YYYY` (Swedish HT semester).
- **`Winter YYYY`**: Starts Nov–Dec of `YYYY` and spans across New Year into `YYYY+1` (e.g., Nov 2026–Jan 2027 → `year: 2026, semester: "Winter"`).

If a course or school straddles two periods, pick the bucket it starts in or runs mostly in—whichever feels most intuitive to a student browsing chronologically.

### Field-by-Field Formatting Guidelines

- **`description`**:
  - A crisp primer (typically 1–3 sentences) that tells the student *what it is about* and gives a representative sample of key topics—enough to spark interest, not an exhaustive syllabus.
  - Keep dates, locations, registration steps, and exam details out of `description` (unless there is no `url` and a detail matters).
  - Good example: *"Introduction to robust linear multivariable control, covering feedback limitations, stability/performance under uncertainty, H2/H∞ methods, μ-synthesis, loop shaping, and LMIs."*

- **`when`**:
  - Multi-month courses: `Month–Month YYYY` (e.g., `January–March 2027`, `November 2026–January 2027`), or `Spring 2027` / `Fall 2027` if months aren't announced yet.
  - Short courses & schools (≤ ~2 weeks): exact dates are helpful if known, using day-first European style matching `contact` deadlines (e.g., `1–12 March 2027`, `31 August–11 September 2026`), otherwise `Month YYYY`.
  - Add a short parenthetical only when genuinely helpful (e.g., `(period 4)`, `(tentative)`, `(accelerated)`).

- **`where`**:
  - Swedish universities: institution name (e.g., `Uppsala University`, `KTH`, `Stockholm University`, `Linköping University`).
  - International venues: `Institution, City, Country` (or `City, Country` if no single host institution).
  - Add a brief parenthetical when helpful for campus or format: `(Ångström)`, `(EBC)`, `(online)`, `(hybrid)`.

- **`contact`**:
  - Rendered as HTML, so **always use `<a href="..." target="_blank">here</a>`** rather than bare URLs.
  - Standard order (omit any missing part):
    `{Name} ({email}). Register <a href="..." target="_blank">here</a> by {D Month YYYY}. {Short note.}`
  - **Names & emails:** Names only—no role labels like "Course responsible" or "Examiner". Include email in parentheses whenever known. Multiple people: `A, B and C`. If only an email is known, write just the email.
  - **Registration:**
    - Separate registration link: `Register <a href="..." target="_blank">here</a> by {D Month YYYY}.` (or `Apply ...` for selective schools; drop `by ...` if no deadline).
    - Registration on the main `url` itself: `Register via the course link.` / `Register via the school link.`
    - Registration by email: `E-mail to register.` (or `E-mail to register by {D Month YYYY}.`).
  - **Note:** Only for important extra info that would otherwise be lost (e.g., `"Max. 15 participants."`, `"Places are limited."`, `"Applications open 10 December 2026."`), kept to one short sentence.

### `links.json` and `guides`

Each item in `dbase/links.json` (and `guides` in `courses.json`/`schools.json`) has:
- `group` *(string)* — Section heading (e.g., `"Uppsala University"`, `"KTH"`, `"School guides"`).
- `title` *(string)*
- `url` *(string)*
- `description` *(string, optional)* — One-line description of what the linked page lists.

---

## Workflows

### 1. Adding a Single Course or School

When the maintainer gives you a link, email, or snippet:
1. Visit and carefully read all links provided (plus any directly linked syllabus/registration pages).
2. Check `courses.json` / `schools.json` to make sure it isn't already listed (or if it's an update to an existing entry).
3. Draft the entry following the editorial philosophy and conventions above, making sure no essential info from the maintainer's message is lost.
4. Add it to the appropriate JSON file, bump `metadata.lastUpdated`, and validate JSON syntax.

### 2. Supervised Scan of Linked Pages

When the maintainer asks to scan the linked course pages (or a subset, e.g., only UU, only KTH, or school guides):

**Target audience & relevance (SysCon PhD students at UU IT):**
- **Primary focus:** PhD-level courses and research schools. (Master's courses are easy to find elsewhere, so don't hunt for them—but if a relevant Master's or Master's/PhD course appears on the linked PhD pages, include it as a candidate.)
- **Core topics:** Machine learning, artificial intelligence, statistics, probability & stochastic processes, control theory, dynamical systems, signal processing, information theory, optimization, scientific computing / numerical methods, robotics/autonomy, and foundational mathematics relevant to these areas.
- **Secondary topics (mainly UU / TekNat / local):** Broadly useful doctoral skills courses (research ethics, scientific writing/visualization, reproducibility, teaching/soft skills for PhDs).
- **Skip:** Past/archived offerings, and courses clearly outside scope (e.g., domain-specific wet-lab biology, chemistry, humanities, or unrelated engineering).

**Two-phase supervised process (never edit JSON before approval):**
1. **Phase 1 — Scan & Propose (read-only):**
   - Read `dbase/links.json` (and `guides` in `schools.json` if scanning schools) and read existing `courses.json` / `schools.json` to deduplicate by code, URL, or title + semester.
   - Visit each target page carefully. Follow promising course/school links as needed to verify dates, level, and relevance.
   - Present a concise numbered summary to the maintainer with:
     - **Proposed additions:** Numbered list with title, semester/year, where, credits (if known), one-line reason/topic, and URL.
     - **Proposed updates** to already-listed entries (e.g., newly posted dates, URL, or registration deadline).
     - **Borderline / skipped** (brief note on borderline ones in case the maintainer wants them) and **any pages that couldn't be accessed** (broken link, login wall, etc.).
   - Stop and wait for the maintainer's selection (e.g., *"add 1, 3, 5; update 2"*).
2. **Phase 2 — Apply Approved Changes:**
   - For each approved item, make sure you have visited and read its full course/school page (and registration page if separate).
   - Add/update the entries in `courses.json` / `schools.json` following all conventions above, bump `metadata.lastUpdated`, and validate JSON syntax.
   - Summarize what was added/updated so the maintainer can inspect and commit.
