---
name: create-html-textbook
license: MIT
description: Build or update offline HTML textbooks for subjects such as coding, economics, and languages, with sidebar navigation, full-text search, practice exercises, and follow-up subchapters. Use when a learner asks for an HTML study guide or needs a prerequisite or unclear concept added to an existing textbook.
---

# Create HTML Textbook

The link checker and search indexer require Python 3. Reading only needs a browser. AI providers require internet access.

## Create a textbook

1. Create `docs/index.html` for the curriculum and `docs/lessons/ch0-<slug>.html`, `ch1-<slug>.html`, and so on. Add `docs/architecture/` if a system contract or diagram needs its own page.
2. Copy [style.css](assets/style.css) and [app.js](assets/app.js) into `docs/assets/`. Load them with relative URLs and a deferred script. Keep reading and navigation usable from `file://` without network dependencies.
3. Use a sidebar with the same links on every page and mark the current link. Wrap each chapter in `<article class="content">` with an `<h1>` and meaningful `<h2>` headings. Use `[data-theme-toggle]` for the theme control, `[data-menu-toggle]` for mobile navigation, and `.pager` for previous and next links.
4. Follow these writing rules:
   - **Audience-calibrated:** Omit basics the learner already knows and bridge from their prior background.
   - **Chapter flow:** Concept → Architecture / Design Rationale → Hands-on Practice → Verification & Completion Checklist.
   - **Skeleton-first labs:** Never pre-write the core solution code the learner is supposed to practice. For coding, provide interfaces/starter code, `TODO(user)` markers, design questions, build commands, and executable tests (TDD red → green). For other subjects, use a task suited to the material, such as a valuation calculation or a dialogue, and provide a check or a collapsible sample answer.
   - **Offline-first:** No CDN, external JS/CSS, or MathJax. Use semantic HTML (`<code>`, `<table>`, `<pre class="diagram">`), `.code-block` for code, and `.code-block.cmd` for shell commands.
   - **Concise & factual:** Cite official documentation URLs for further reading; do not guess unknown facts.
5. Add search: copy [search.html](assets/search.html) to `docs/search.html`, replace `TEXTBOOK_TITLE` with the textbook name, and paste the index page's sidebar in place of the `SIDEBAR` comment without the active link. Optionally copy [scripts/build_search_index.py](scripts/build_search_index.py) to `docs/_tools/build_search_index.py` so the project can rebuild its index without this skill installed. Then generate `docs/assets/search-index.js` with `build_search_index.py` (see [Verify changes](#verify-changes)). Never write the index by hand.

The bundled helpers add chapter help on lesson pages and a prompt widget when the learner selects text in the article. Chapter help uses the title and section headings. Selection help includes the selection and nearby context. Learners can copy prompts or open ChatGPT, Claude, or Perplexity. Preserve these controls when rebuilding pages.

The helpers also add a search box below `.sidebar-controls` on every page, so keep that element in the sidebar. Pressing `/` focuses the box. Enter opens `search.html?q=…`, which lists the articles matching any keyword: most distinct keywords first, then the most hits, with up to three highlighted section snippets each. Opening a result passes `?hl=…`. The article then highlights every keyword, opens any collapsed `<details>` around the first match, and jumps to the first occurrence of the first keyword. A floating bar moves between matches (Enter, Shift+Enter) and clears them (Esc). Browsers cannot read other local files from `file://`, so the search reads a prebuilt `assets/search-index.js`. `app.js` finds that file relative to its own URL, so always load `app.js` from `assets/` with a relative path. If you edit the search jump logic, keep `behavior: "instant"` on the initial jump — `style.css` sets `html { scroll-behavior: smooth }`, which would otherwise animate the jump.

### Rich visuals and interactive widgets

Prefer rich HTML-based visuals and hands-on widgets over dense prose or plain ASCII diagrams whenever a visual makes a mechanism, comparison, or workflow easier to grasp:

- **HTML/SVG diagrams & structured components:** Use inline `<svg viewBox="...">` inside `<figure class="figure">` with a `<figcaption>` for architectures, flows, data/memory layouts, timelines, and charts. Style SVGs with the theme's CSS variables (`var(--text)`, `var(--text-muted)`, `var(--bg-alt)`, `var(--border)`, `var(--accent)`, `var(--ok-border)`, `var(--warn-border)`) so both light and dark modes stay readable. Actively use the bundled components where they fit: `.callout` (default, `.warn`, `.ok`, `.danger`), `.card-grid`/`.card`, comparison `<table>`, `.checklist`, and `<details>`.
- **Zero-dependency interactive widgets:** When stepping through a process or varying parameters builds intuition (e.g., algorithm step-through, state machine toggles, formula/valuation sliders, live comparisons, mini quizzes), embed a lightweight interactive widget in `<div class="widget">` using plain HTML, CSS, and vanilla JS that works offline from `file://`.
- **Walkthroughs (step-by-step tutorials):** For GUI, tool, or setup steps, include either a real screenshot saved locally in `docs/assets/` (`<figure class="figure"><img src="../assets/..." alt="..."><figcaption>...</figcaption></figure>`) or, when a real screenshot is unavailable or would quickly go stale, an **abstracted screenshot UI mockup** built in pure HTML/CSS/SVG (`.ui-mock` with `.ui-mock-bar`, `.ui-mock-body`, and `.ui-mock-focus` highlighting the exact button, menu, field, or panel the learner should interact with).

### Narrative transitions

Across the article, use short transitions that tell the learner what to do, why it matters, and what to check next. Avoid leading a section with a table and explaining it afterwards: first walk through the concept, comparison, or reasoning in friendly, clear prose so the learner grasps the idea naturally, then use a table to wrap up and summarize the key points (only place a table earlier when raw data itself—such as a financial statement—is the primary evidence being inspected). Before a data table or exercise, pose the question it will help answer or tell the learner what to look for; afterwards, interpret the result and connect it to the next step. Use these transitions where the reasoning changes, and vary the phrasing to fit the subject.

> “먼저 순이익과 영업활동 현금흐름을 비교해 봐요. 외상으로 판 물건은 이익에 반영돼도 대금이 아직 들어오지 않았을 수 있어요. 아래 표에서 두 숫자의 차이를 확인한 뒤, 매출채권이 얼마나 늘었는지 살펴봐요.”

### Production process

1. Draft or revise the textbook using the writing rules above and the learner's stated goal.
2. Review the draft against all three criteria:
   - **Goal coverage:** Does the textbook explain all the concepts and prerequisites the learner needs to reach the goal, given their starting knowledge? Check that exercises and verification cover the skills the learner is expected to demonstrate.
   - **Narrative continuity:** Read the chapters in order. Do the transitions explain what to do, why it matters, and what to check next? Check that concepts and comparisons are explained in friendly, sufficient prose *before* any summary table (replace any table-first-then-explain sections with prose-first + wrap-up table), and that tables and exercises connect smoothly to the next step.
   - **Visual & interactive clarity:** Are key mechanisms, comparisons, and step-by-step UI actions supported by clear HTML/SVG visuals, interactive widgets, or screenshots / abstracted UI mockups rather than walls of text?
3. If any check fails, return to step 1. Add missing explanations, rewrite table-first sections into prose-first with wrap-up tables, strengthen the transitions, or enrich the visuals, then repeat all checks. Once they pass, run the verification at the end of this skill.

## Add a follow-up subchapter

Answer quick questions directly. If the learner asks for an enduring explanation or a prerequisite lesson, add `docs/lessons/ch<X>-<N>-<slug>.html` using the next unused number under chapter X.

- Explain the specific gap using an example tied to the parent chapter. Summarize any topic covered later in 1–2 lines and link to the deeper lesson to avoid duplication.
- Add an indented `<a class="nav-sub" href="...">└ X.N Title</a>` entry under the parent on every page, including `index.html` and `search.html`. Update the neighboring `.pager` previous and next links to include the new page in reading order, then rebuild the search index.

## Verify changes

From the installed skill directory, run:

```sh
python3 scripts/build_search_index.py /path/to/project/docs   # or: python3 /path/to/project/docs/_tools/build_search_index.py
python3 scripts/verify_links.py /path/to/project/docs
```

Rebuild the index after every content change, or search will return stale results. Check that the page count it prints covers every article, and fix any broken local links.

When a browser is available, check the entry page, the sidebar order, the adjacent pager links, and one search query, from the results page through to the highlighted article. When `app.js` or the search code changes, you can also verify rendered DOM with headless Chrome:

```sh
chrome --headless=new --virtual-time-budget=3000 --dump-dom "file:///path/to/docs/search.html?q=<url-encoded query>"
chrome --headless=new --virtual-time-budget=3000 --dump-dom "file:///path/to/docs/lessons/<page>.html?hl=<url-encoded query>"
```

On the search page, `#search-summary` and `.search-result-title` links should match the query. On the article page, there should be `<mark class="search-hit">` elements and exactly one `.current`. Headless `--screenshot` often renders blank for a scrolled page, so do not use screenshots to judge scroll position; instead, load the page in an `<iframe>` of a probe page (with `--allow-file-access-from-files --disable-web-security`) and read `contentWindow.scrollY` and the `.current` mark's `getBoundingClientRect().top`.
