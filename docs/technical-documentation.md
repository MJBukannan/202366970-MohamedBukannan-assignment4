# Technical Documentation

Personal portfolio website built for SWE 363 (Web Engineering and Development),
Assignment 4: Personal Web Application. It is the final version of the site
built across Assignments 1–3, and is deployed on GitHub Pages:
<https://mjbukannan.github.io/202366970-MohamedBukannan-assignment4/>.

The site is a single static page with no build step, no dependencies and no
backend; the only outside services it talks to are the public GitHub API and
the Open-Meteo weather API. How to *use* the site is covered separately in the
[user guide](user-guide.md); this document explains how it works.

## Contents

1. [Requirement map](#requirement-map)
2. [File structure](#file-structure)
3. [HTML structure](#html-structure)
4. [CSS approach](#css-approach)
5. [Responsive design](#responsive-design)
6. [Theming](#theming)
7. [JavaScript features](#javascript-features)
   (including the new [guided tour](#11-guided-tour-createtour-inittourcontrols))
8. [Images, icons and link preview](#images-icons-and-link-preview)
9. [What the site remembers](#what-the-site-remembers)
10. [Animations and reduced motion](#animations-and-reduced-motion)
11. [Accessibility](#accessibility)
12. [Performance](#performance)
13. [Deployment](#deployment)
14. [Browser and device testing](#browser-and-device-testing)
15. [Known limitations](#known-limitations)

## Requirement map

Where each Assignment 4 requirement is met:

| Requirement | How it is met | Where |
|---|---|---|
| Complete application, deployed | All features from Assignments 1–3 plus the guided tour, live on GitHub Pages | [Deployment](#deployment) |
| Responsive and polished | Layout checked from 320px to 1920px; two-row header below 860px; search on its own row on small phones; header aligned with the content on wide screens | [Responsive design](#responsive-design) |
| Professional quality: errors handled gracefully | Both APIs time out after 8 seconds and show a friendly message with Retry; the form validates every field; storage failures never break the page | [Fetch helper](#0b-fetch-helper-fetchjson), [Contact form](#2-contact-form-validation-initcontactform), [Storage helper](#0-storage-helper-storage) |
| Professional quality: performance | Real photos compressed to about 40 KB WebP and lazy-loaded; Lighthouse 100 on the live site | [Performance](#performance) |
| Professional quality: cross-browser | Tested in Safari and Chrome, and automatically in Chromium at ten widths | [Browser and device testing](#browser-and-device-testing) |
| Innovation | Guided tour with spotlight, first-visit prompt, keyboard support and phone layout | [11. Guided tour](#11-guided-tour-createtour-inittourcontrols) |
| Code quality | One `init` function per feature, shared helpers, comments throughout; no unused CSS, functions or files | [JavaScript features](#javascript-features), [Performance](#performance) |
| Documentation | `README.md`, this file, [`user-guide.md`](user-guide.md) and [`ai-usage-report.md`](ai-usage-report.md) | `docs/` |
| Presentation | Slides and video | `presentation/` |

Features carried over from Assignments 1–3 (theme, contact form, scroll spy,
projects with filter, level, search and sort, GitHub and weather sections,
simulated login, Hide/Show, visit timer, animations, reduced motion) are
described below as well, with the parts that changed in Assignment 4 called
out.

## File structure

```
202366970-MohamedBukannan-assignment4/
├── index.html                       Single page: About, Projects, GitHub, Weather, Contact
├── css/
│   └── styles.css                   All styling, organised by component
├── js/
│   └── script.js                    All interactivity, one init function per feature
├── assets/
│   ├── icons/
│   │   ├── favicon.svg              Tab icon (MJ)
│   │   ├── favicon-32.png           Tab icon for browsers without SVG icons
│   │   └── apple-touch-icon.png     iPhone / iPad home-screen icon (180px)
│   └── images/
│       ├── termfs-terminal.webp     Project photos, 800x450
│       ├── classroom-reservation.webp
│       ├── queue-fpga.webp
│       └── og-preview.png           Link preview card, 1200x630
├── docs/
│   ├── user-guide.md                How to use the site
│   ├── technical-documentation.md   This file
│   └── ai-usage-report.md           How AI tools were used
├── presentation/
│   ├── slides.pdf
│   └── demo-video.mp4
├── README.md
└── .gitignore
```

The split is by role rather than by feature: markup, styling and behaviour each
live in one file, with comment headers dividing each file into sections.

## HTML structure

| Element | Purpose |
|---|---|
| `<header class="site-header">` | Sticky bar: the **Take the tour** button (`#tour-button`, where the site name used to be; the name is already the About heading), navigation, and the **Log in** and **Dark mode** buttons (in `.header-actions`) |
| `<nav class="nav">` | Anchor links to About, Projects, GitHub, Weather and Contact |
| `<dialog id="login-dialog">` | The simulated login window, with two forms: `#login-form` (step 1) and `#name-form` (step 2) |
| `<section id="about">` | Name, tagline, intro paragraph and the `#greeting` line shown after login |
| `<section id="projects">` | Two rows of filter buttons (category and level), search box, sort menu, level message, result count, the `#project-grid` filled by JavaScript, and the `#project-empty` box |
| `<section id="github">` | `#repo-status` for loading and error messages and the `#repo-list` filled by JavaScript |
| `<section id="weather">` | `#weather-status` for loading and error messages, the `#weather-card` filled by JavaScript, and the Open-Meteo credit |
| `<section id="contact">` | Contact form (front-end only) |
| `<footer class="site-footer">` | Copyright line and the `#visit-timer` line |
| `<div id="tour-prompt">` | The first-visit *"New here? Take a quick tour"* card, `hidden` until the script shows it |

**Every section has the same shape.** The heading and its Hide/Show button sit
together in a `.section-head`, and everything else in the section is wrapped in
one element with an id ending in `-body` (`about-body`, `projects-body`, and so
on). The button names its target with `data-toggle="projects-body"`, so one
function handles every section.

**The project cards are not written in the HTML.** They live as data in
`js/script.js` and are built at load time, so filtering, searching and sorting
only decide *which* items to show and in what order. A `<noscript>` message
covers visitors with JavaScript turned off.

**States are driven by attributes.** The filter and level buttons use
`aria-pressed`, the Hide/Show buttons use `aria-expanded`, hidden parts use the
`hidden` attribute, and the status areas use `role="status"`. The same attribute
that styles a state also announces it to assistive technology, so the two
cannot drift apart.

**The login window is a native `<dialog>`.** Opened with `showModal()`, the
browser dims the page behind it, keeps keyboard focus inside it, and closes it
when Escape is pressed, with no extra code for any of that.

Two scripts are loaded: a small inline script in `<head>` that applies the
colour theme before the first paint (see [Theming](#theming)), and
`js/script.js` with `defer`, so it runs after the HTML is parsed without
blocking rendering. `<head>` also has two `preconnect` hints for the API hosts
(see [Performance](#performance)), the icon links and the Open Graph tags (see
[Images, icons and link preview](#images-icons-and-link-preview)).

The guided tour's overlay, spotlight and card are **not** in the HTML: the
script builds them once and only adds them to the page while the tour runs.

## CSS approach

**Design tokens.** All colours, the font stack, the corner radius, the shadow
and the maximum content width are custom properties on `:root`. Every rule,
including all the Assignment 3 components (level message, sort menu, login
dialog, greeting, Hide/Show buttons, weather card), uses `var(--...)`, so the
dark theme works for the new parts with no extra CSS.

**Shared rules instead of copies.** In Assignment 3 the three pill-shaped
buttons (the header buttons, the filter and level buttons, and the Hide/Show
buttons) were defined by three nearly identical blocks. They now share one rule,
and each only adds what is different:

```css
.theme-toggle,
.filter-btn,
.toggle-btn {
  padding: 0.4rem 0.9rem;
  border: 1px solid var(--color-border);
  border-radius: 999px;
  /* ...shared look... */
}

.toggle-btn {            /* only what is different */
  flex-shrink: 0;
  margin-top: 0.5rem;
  padding: 0.35rem 0.85rem;
  font-size: 0.85rem;
}
```

In the same way, the login dialog's fields and buttons reuse the contact form's
rules (`.contact-form input, .dialog-form input { ... }`) instead of copying
them.

**One rule for `hidden`.** Several elements have a `display` value set by a
class (for example `display: flex`), which would beat the browser's default
styling for the `hidden` attribute. One global rule makes `hidden` always win:

```css
[hidden] {
  display: none !important;
}
```

**Tour styles.** The tour's dimming colour is a token too, `--tour-dim`, with
a different value per theme (see [Theming](#theming)), and the spotlight's
outline uses `--color-accent`, so the tour needed no theme-specific rules.

**Layout.** Flexbox for one-dimensional rows (header, filter rows, search and
sort, tag lists, dialog buttons, weather card); CSS Grid for the two card grids
(`.project-grid` and `.repo-list`).

## Responsive design

Desktop is the default and each `max-width` query narrows it:

| Width | Header | Project grid and repo list | Search and sort |
|---|---|---|---|
| Above 860px | One row: tour button, links, Log in / Dark mode | 3 columns | Right of the filter buttons |
| 860px and below | **Two rows**: buttons on top (tour on the left, Log in / Dark mode on the right), links centred underneath | 3 columns | Right of the filter buttons |
| 768px and below | Same, with the same side padding as the sections | 2 columns | Same, the search box narrower |
| 480px and below | Same two rows, with slimmer pills and slightly smaller links | 1 column | **Search box on its own full-width row**, sort menu underneath |

**The two-row header (new in Assignment 4).** In Assignment 3 the header
switched to a stacked column below 480px, and with the tour button added that
became four rows (192px of a phone screen). Between 480px and 860px the pills
also wrapped their labels onto two lines. Now, below 860px, the header uses
`flex-wrap: wrap` and moves the navigation to its own row with `order: 3` and
`flex-basis: 100%`:

```css
@media (max-width: 860px) {
  .site-header { flex-wrap: wrap; row-gap: 0.75rem; }
  .nav { order: 3; flex-basis: 100%; }
}
```

`order` only changes where the links are drawn; the HTML order, and so the Tab
order, stays the same. Header labels have `white-space: nowrap`, so a pill never
wraps its text. On a 375px phone the header is now 96px tall; at 320px the five
links need two lines and it is 129px.

**Wide screens.** On screens wider than the page, the header's side padding
grows so its contents line up with the 1100px content column instead of
sitting at the far edges:

```css
padding: 1rem max(2rem, calc((100% - var(--max-width)) / 2 + 2rem));
```

**Jumping to a section.** `scroll-padding-top` on `<html>` keeps a jumped-to
heading below the sticky header; its value follows the header height at each
breakpoint (80px, 120px, 140px).

The search box keeps `min-width: 0`; without it a flex item will not shrink
below its content width, and on a phone it pushed the sort menu past the screen
edge. Below 480px it now takes a full row, so its placeholder is never cut off.

The weather card is a flex row with a maximum width of 480px, so it stays
compact on desktop and fills the width on a phone.

The tour has its own small-screen behaviour, described in
[11. Guided tour](#11-guided-tour-createtour-inittourcontrols).

## Theming

**Mechanism.** The theme is a single attribute on the root element:
`<html data-theme="light">` or `data-theme="dark"`. The CSS defines the dark
values under `:root[data-theme="dark"]`, reusing the same token names.

**Choosing the starting theme.** On first visit the site follows the operating
system via `prefers-color-scheme`. Once the visitor clicks the toggle, their
explicit choice is stored in `localStorage` and takes priority from then on.

**Avoiding the flash.** The theme has to be set before the first paint, or a
visitor who chose dark mode sees the light theme flash while the page loads.
That is why a short script sits inline in `<head>` rather than in
`js/script.js`, which is deferred until after parsing:

```html
<script>
  (function () {
    var saved = null;
    try { saved = localStorage.getItem('theme'); } catch (error) {}
    var dark = saved
      ? saved === 'dark'
      : window.matchMedia('(prefers-color-scheme: dark)').matches;
    document.documentElement.setAttribute('data-theme', dark ? 'dark' : 'light');
  })();
</script>
```

The `try`/`catch` is deliberate: `localStorage` throws when storage is blocked,
for example in some private-browsing modes, and that must not stop the page
rendering.

**Contrast.** The light theme's teal (`#0f766e`) is too dark to read against a
dark background, so the dark theme lightens the accent to `#2dd4bf`. For the
same reason the submit button's text colour became a token
(`--color-on-accent`): white on light teal is unreadable, so the dark theme
switches that text to the dark background colour instead.

**Tour dimming.** The tour first dimmed the page with the light theme's navy
at 60%. In dark mode that is almost the same colour as the page background, so
nothing looked highlighted (found while testing in Safari). The dimming colour
is now a token: navy at 60% in light mode and near-black at 75% in dark mode,
with a 3px accent outline around the highlighted part in both.

`color-scheme: dark` is also set, which tells the browser to draw its own
elements — scrollbars, focus rings, form-control internals — in dark mode
rather than leaving them light.

## JavaScript features

`js/script.js` is organised into small sections, each with one `init`
function, all called at the bottom of the file. Each `init` function starts by
looking up its own elements and returns early if they are missing, so a change
to the markup cannot crash the rest of the page.

| # | Section | Status |
|---|---|---|
| 0 | `storage` helper | A3 |
| 0b | `fetchJSON`, `friendlyError`, `showStatusError` | A3 |
| 1 | Theme toggle | A1, now uses `storage` |
| 2 | Contact form | A1 |
| 3 | Scroll spy | A1 |
| 4 | Projects: filter, level, search, sort | A2, level and sort A3, photos A4 |
| 5 | Latest on GitHub | A2, now uses `fetchJSON` |
| 6 | Scroll reveal | A2 |
| 7 | Visit timer | A3 |
| 8 | Simulated login | A3 |
| 9 | Show / hide sections | A3, now also opened by the tour |
| 10 | Weather | A3 |
| 11 | Guided tour | **New in A4** |

All text that comes from data — project fields, the visitor's name and,
especially, API responses — is inserted with `textContent`, never `innerHTML`,
so it is always displayed as text and can never run as HTML.

### 0. Storage helper (`storage`)

Every feature that remembers something goes through one small object:

```js
const storage = {
  get: function (key) {
    try { return localStorage.getItem(key); }
    catch (error) { return null; }
  },
  set: function (key, value) {
    try { localStorage.setItem(key, value); }
    catch (error) { /* ignored */ }
  },
  remove: function (key) { /* same pattern */ }
};
```

`localStorage` throws an error when storage is blocked, for example in some
private-browsing modes. Before Assignment 3 every feature wrapped its own reads
and writes in `try`/`catch`; now that is written once. A blocked read behaves
like "nothing saved yet" and a blocked write is skipped, so every feature keeps
working for the current visit.

### 0b. Fetch helper (`fetchJSON`)

Both API sections load data the same way, so the shared steps live in one
`async` function:

```js
const data = await fetchJSON(url, { cacheKey: 'weather', maxAgeMs: 15 * 60 * 1000 });
```

1. **Cache.** If `cacheKey` is given and `sessionStorage` holds a copy saved
   less than `maxAgeMs` ago, that copy is returned and no request is made.
   Each copy is stored as `{ savedAt, data }`.
2. **Timeout.** An `AbortController` is created and `setTimeout` aborts the
   request after `timeoutMs` (8 seconds by default), so a server that never
   answers ends in an error instead of "Loading…" forever.
3. **Status check.** `fetch` only rejects when no answer arrives at all, so
   `response.ok` is checked by hand. 403 and 429 become `'rate-limit'`, any
   other failure `'http-<status>'`.
4. **Save.** The parsed JSON is saved to `sessionStorage` with the current time
   and returned.

Failures are thrown as short codes (`'timeout'`, `'rate-limit'`, `'network'`,
`'http-404'`). `friendlyError(error, service, what)` turns a code into a
sentence, for example *"GitHub is limiting requests right now. Wait a minute,
then try again."*, and `showStatusError(status, message, retry)` puts that
sentence and a **Retry** button into a section's status area. Both API sections
use the same two functions, so errors look and behave the same everywhere.

`sessionStorage` is used rather than `localStorage` because the cache should
not outlive the browser tab: a visitor who comes back tomorrow gets fresh data.

### 1. Theme toggle (`initThemeToggle`)

The button in the header flips `data-theme` on `<html>`, saves the new value
with `storage.set('theme', ...)`, and updates its own `aria-pressed` attribute.
The starting theme is not recalculated here — it is read from the attribute the
inline script already set, so the logic exists in only one place.

### 2. Contact form validation (`initContactForm`)

The form has no backend. Without JavaScript a `<form>` with no `action`
submits to the current URL, so the browser reloads the page and appends the
field values to the address bar. `event.preventDefault()` in the submit handler
is what stops that.

The form carries `novalidate`. This switches off the browser's own validation
pop-ups but **not** its validation: the browser still checks every field, and
the script reads that result through the Constraint Validation API:

```js
if (field.validity.valueMissing) return labelFor(field) + ' is required.';
if (field.validity.typeMismatch) return 'Enter a valid email address, ...';
```

Keeping the browser's own checks means the site does not carry a hand-written
email pattern, which is a common source of false rejections, while the wording
and styling of the message stay under the site's control. The one rule the
browser cannot express, a minimum message length of 10 characters, is checked
in the script.

Behaviour on submit:

1. every field is checked, and each message is written into its own
   `<span class="field-error">`;
2. invalid fields get `aria-invalid="true"`, which is both the styling hook and
   the signal to screen readers;
3. focus moves to the first invalid field;
4. if everything passes, the status line reports the result and the form
   resets.

Per-field checking on blur only switches on **after** the first submit attempt.
Validating from page load would tell a visitor a field is empty before they
have reached it. Once a message is showing, it clears as soon as typing makes
the field valid again.

Because nothing is sent anywhere, the success message says so rather than
claiming the message was delivered, and it animates in on every submit (see
[Animations](#animations-and-reduced-motion)). In Assignment 3 the Name field is
filled in automatically after a visitor logs in (see
[Simulated login](#8-simulated-login-initlogin)).

### 3. Scroll spy (`initScrollSpy`)

`IntersectionObserver` reports when a section enters or leaves the viewport,
and the matching navigation link is given an `active` class:

```js
const observer = new IntersectionObserver(function (entries) {
  entries.forEach(function (entry) {
    if (entry.isIntersecting) activate(linkFor.get(entry.target));
  });
}, { rootMargin: '-40% 0px -55% 0px' });
```

The `rootMargin` shrinks the region that counts as "on screen" to a band across
the middle of the viewport. Without it, a section would become active the
moment one pixel of it appeared at the bottom edge, and the highlight would
flicker between two links whenever both were partly visible.

The alternative approach — a `scroll` event listener that measures element
positions on every frame — runs hundreds of times a second on the main thread.
`IntersectionObserver` is handled by the browser and only calls back when a
threshold is actually crossed.

### 4. Projects: filter, level, search and sort (`initProjects`)

**Data.** Each project is an object in the `projects` array. Assignment 3 added
`level` and `date`:

```js
{
  title: 'TermFS',
  category: 'software',
  level: 'beginner',
  date: '2025-12',
  tags: ['Java', 'CLI', 'data structures', 'hash table', 'KMP'],
  image: 'assets/images/termfs-terminal.webp',
  imageAlt: 'A laptop screen showing commands running in a terminal window',
  description: 'A terminal-based file system simulator ...'
}
```

Assignment 4 replaced the shared placeholder with a photo per project and
added `imageAlt`, so each image has its own description for screen readers
(see [Images, icons and link preview](#images-icons-and-link-preview)).

The dates are the months each project was submitted (ICS 108 in May 2025,
ICS 202 in December 2025, COE 203 in May 2026). The levels follow my own
definitions:

| Level | Meaning | Project |
|---|---|---|
| Beginner | The basics of logic, without building a user interface | TermFS |
| Medium | A complete front end, with both logic and interface, but no back end | Classroom Reservation System |
| Hard | Low-level logic gates used to build complex logic | Digital Queue Management System |

**The four-step pipeline.** Every change goes through one function, which
builds the grid in the same order each time:

1. keep projects in the chosen **category** (All / Software / Hardware)
2. keep projects at the chosen **level** (Any / Beginner / Medium / Hard)
3. keep projects whose title or tags contain the **search** text
4. **sort** what is left (Newest / Oldest / Title A–Z)

```js
const visible = projects
  .filter(function (project) { return matches(project, query); })  // steps 1-3
  .sort(SORTERS[activeSort]);                                      // step 4
```

`matches()` returns `false` as soon as one test fails. `filter()` returns a new
array, so sorting it never changes the order of the original `projects` list.

**Sorting.** `SORTERS` maps each menu option to a compare function:

```js
const SORTERS = {
  newest: function (a, b) { return b.date.localeCompare(a.date); },
  oldest: function (a, b) { return a.date.localeCompare(b.date); },
  title:  function (a, b) { return a.title.localeCompare(b.title); }
};
```

Dates are stored as `'YYYY-MM'` text. Because the year comes first and the
month always has two digits, comparing them as text gives the same order as
comparing them as dates, so no date parsing is needed. Swapping `a` and `b`
reverses the order. The full month is kept (not just the year) because two
projects are from 2025; with the year alone, Newest first could not tell them
apart.

**Levels and messages.** `LEVELS` holds, for each level, the label shown on the
cards and the message shown above the grid:

```js
const LEVELS = {
  beginner: { label: 'Beginner', message: 'Beginner projects: where I learned the basics of logic, ...' },
  medium:   { label: 'Medium',   message: 'Medium projects: where I learned to build a complete front end, ...' },
  hard:     { label: 'Hard',     message: 'Hard projects: where I learned to work with low-level logic gates, ...' }
};
```

`render()` shows the message for the chosen level in `#level-message` and hides
it for Any level. Each card shows its level and month, for example
"Hard · May 2026", produced by `formatMonth()`.

**Two button rows.** The category and level buttons share the `.filter-btn`
style, so they are told apart by attribute: `[data-filter]` for category and
`[data-level]` for level. Without that, the category code would also pick up
the level buttons.

**Remembered choices.** Category, level and sort are saved under
`projectFilter`, `projectLevel` and `projectSort`. On load each saved value is
applied only if it is still a real option (a button with that value exists, or
the key exists in `LEVELS` / `SORTERS`), so an old or hand-edited value falls
back to the default instead of breaking the page.

**Empty state.** When nothing matches, `#project-empty` explains why: with
search text, `No projects match "…".` with a Clear search button; without it,
"No projects match this category and level yet.", for example Hard + Software.

**Building a card.** `createCard(project, index)` creates the `<article>`,
image, heading, level-and-date line, description and tag list, fills them with
`textContent`, and staggers the fade-in by `index`. The image gets
`alt` from `imageAlt`, `width="800" height="450"`, `loading="lazy"` and
`decoding="async"` (see [Performance](#performance)).

### 5. Latest on GitHub (`initGitHubRepos`)

**The request.**

```js
const url = 'https://api.github.com/users/MJBukannan/repos?sort=updated&per_page=100';
```

The public GitHub REST API needs no key. `sort=updated` returns the most
recently changed repositories first.

**`loadRepos()`.**

1. Shows "Loading repositories…" and empties the list.
2. Calls `fetchJSON(url, { cacheKey: 'githubRepos', maxAgeMs: 10 minutes })`.
   GitHub allows only 60 unauthenticated requests an hour per IP address, so a
   reload within 10 minutes reuses the saved answer.
3. Removes forks (other people's projects) and keeps the first six
   (`REPO_LIMIT`).
4. Shows "No public repositories yet." if nothing is left; otherwise replaces
   the list with repo cards (name linking to GitHub, description, language,
   last-updated date).
5. On any error, calls `showStatusError()` with the message from
   `friendlyError()`. Retry calls `loadRepos()` again.

In Assignment 2 this section had its own loading and error functions; they were
replaced by the shared helpers, which also added the cache and the timeout.

Links open in a new tab with `rel="noopener"`, which stops the new tab from
getting a reference back to this page.

### 6. Scroll reveal (`initScrollReveal`)

Each `.section` gets the class `reveal`, which in CSS means "transparent and
24px lower". An `IntersectionObserver` with `threshold: 0.15` watches every
section; when 15% of one is on screen it adds `is-visible`, and a 0.6s CSS
transition moves it into place. The section is then unobserved, so it animates
once and does not repeat when scrolling back up.

The hidden starting state is added by JavaScript, not written in the HTML. If
JavaScript is off, `IntersectionObserver` is unsupported, or the visitor prefers
reduced motion, the function returns before adding `reveal`, and every section
is simply visible.

### Smooth scrolling

Smooth scrolling is still one CSS declaration (`html { scroll-behavior: smooth; }`)
rather than JavaScript. It is turned off under reduced motion.

### 7. Visit timer (`initVisitTimer`)

The footer shows how long the visitor has had the page open, updated every
second:

| Time on page | Shown as |
|---|---|
| Under a minute | `42s` |
| Under an hour | `2m 13s` |
| An hour or more | `1h 2m 34s` |

The timer only counts while the tab is **visible**. It keeps two numbers:
`countedMs` (time from earlier visible stretches) and `startedAt` (when the
current stretch began). The Page Visibility API drives it:

```js
document.addEventListener('visibilitychange', function () {
  if (document.hidden && intervalId !== null) {
    pause();   // countedMs += performance.now() - startedAt; stop the interval
  } else if (!document.hidden && intervalId === null) {
    start();   // startedAt = performance.now(); start the interval
  }
});
```

Time is measured with `performance.now()`, not by counting interval ticks.
Browsers slow down `setInterval` in background tabs, so a tick counter would
drift; reading the clock each second is always accurate. If the page loads in a
background tab, counting only starts once it is first seen. The timer is not
saved: it measures the current visit.

### 8. Simulated login (`initLogin`)

The page has two states, logged out and logged in, saved under `loggedIn` and
`visitorName`.

**Logging in takes two steps inside the dialog:**

1. **Username and password.** Both must be filled in; each empty field gets its
   own message ("Username is required." / "Password is required.") and
   `aria-invalid`. Any non-empty values are accepted, because there is no
   server to check them against, and the dialog says so. On success,
   `loggedIn` is saved and the username is saved as the name for now.
2. **"What should I call you?"** The name box starts filled with the username.
   On Save the name is trimmed, repeated spaces are collapsed, it is cut to 40
   characters, and it is saved. An empty name shows "Please enter a name."

The username is saved as the name in step 1 on purpose: if the visitor presses
Escape or Cancel during step 2, they are still logged in and are greeted by
their username, instead of being stuck logged in with no name.

**Updating the page.** `render()` makes the page match the saved state:

- logged in: the header button reads **Log out**, the About section shows
  "Welcome back, *name*!", and the contact form's Name field is filled in if
  the visitor has not typed in it;
- logged out: the button reads **Log in** and the greeting is hidden.

`render()` runs on load and on the dialog's `close` event. That event fires
however the dialog closes (Save, Cancel or Escape), so there is one place that
updates the page instead of three.

**Logging out** removes both keys, clears the contact form's Name field if it
still holds the saved name, and calls `render()`.

### 9. Show / hide sections (`initSectionToggles`)

Every button with a `data-toggle` attribute hides or shows the element whose
id it names. The ids of hidden parts are kept as a list and saved as JSON:

```js
hiddenIds = hiddenIds.includes(id)
  ? hiddenIds.filter(function (item) { return item !== id; })  // was hidden: show it
  : hiddenIds.concat(id);                                       // was shown: hide it

storage.set('hiddenSections', JSON.stringify(hiddenIds));
```

`apply(button)` then sets the target's `hidden` attribute, changes the button
text to **Show** or **Hide**, and updates `aria-expanded`. On load the saved
list is read back with `JSON.parse` inside `try`/`catch`; a missing or broken
value simply means nothing is hidden. Because the function only reads
`data-toggle`, adding a Hide button to a new section needs no JavaScript.

The guided tour reuses these buttons: when a step points at something inside
a hidden section, it clicks that section's Show button (see
[11. Guided tour](#11-guided-tour-createtour-inittourcontrols)).

### 10. Weather (`initWeather`)

**The request.** Open-Meteo is free and needs no API key or account, so the
section also works for anyone grading the site.

```js
const WEATHER_URL = 'https://api.open-meteo.com/v1/forecast'
  + '?latitude=26.31&longitude=50.14'
  + '&current=temperature_2m,apparent_temperature,relative_humidity_2m,wind_speed_10m,weather_code'
  + '&timezone=Asia%2FRiyadh';
```

The coordinates are KFUPM in Dhahran; `current=` asks only for the five values
the card shows, which keeps the response small.

**`loadWeather()`.**

1. Hides the card and shows "Loading weather…".
2. Calls `fetchJSON` with a 15-minute cache (weather changes slowly).
3. Checks the answer actually contains a numeric `temperature_2m`, in case the
   API ever changes shape; if not, it is treated as an error.
4. Fills each `[data-weather="…"]` element: rounded temperature, conditions,
   feels-like, humidity, wind, and the update time (the `HH:MM` part of
   `current.time`).
5. On any error, shows the friendly message with Retry, the same way as the
   GitHub section.

**Turning the weather code into words.** Open-Meteo describes the sky with a
WMO code (0 = clear, 2 = partly cloudy, 61 = rain, …). The codes come in
ranges, so `WEATHER_CODES` lists the highest code of each range, and
`describeWeather()` returns the first entry the code fits under:

```js
const WEATHER_CODES = [[0, 'Clear sky'], [3, 'Partly cloudy'], [48, 'Foggy'], /* ... */ [99, 'Thunderstorm']];
```

The section credits Open-Meteo with a link, as its terms ask.

### 11. Guided tour (`createTour`, `initTourControls`)

**New in Assignment 4.** A 7-step walkthrough of the page. Each step dims the
page except for one part, outlines that part in the accent colour, scrolls to
it, and explains it in a small card with **Skip tour / Back / Next** (Finish on
the last step).

**The steps are data.** Like the projects, the tour is described by an array,
and the code that runs it does not know what the steps say:

```js
const TOUR_STEPS = [
  { target: null,            title: 'Welcome',        text: 'Hi, I\'m Mohamed. ...' },
  { target: '.site-header',  title: 'Getting around', text: 'Jump to any section ...' },
  { target: '.filter-rows',  title: 'Filter my projects', text: '...' },
  { target: '.search-sort',  title: 'Search and sort', text: '...' },
  { target: '#github-body',  title: 'Live from GitHub', text: '...' },
  { target: '#weather-body', title: 'Right now at KFUPM', text: '...' },
  { target: '#contact-form', title: 'Get in touch', text: '...' }
];
```

`target` is a CSS selector for the part to highlight; `null` means there is
nothing to point at (the welcome step), so the card sits in the middle of a
dimmed page.

**Three layers.** `createTour(steps)` builds three elements once and reuses
them for every step:

| Layer | What it does |
|---|---|
| Blocker (`.tour-blocker`, z-index 100) | Covers the whole page so it cannot be clicked during the tour |
| Spotlight (`.tour-spotlight`, z-index 101) | An empty box placed exactly over the highlighted part, with a 3px accent border and `box-shadow: 0 0 0 9999px var(--tour-dim)`. The huge shadow is what darkens everything else, so no "hole" has to be cut in an overlay. `pointer-events: none` lets clicks fall through to the blocker. |
| Card (`.tour-card`, z-index 102) | Step counter, title, text and the three buttons |

All three use `position: fixed` (measured from the window, not the page), so
`position()` measures the target again with `getBoundingClientRect()` on every
`scroll` and `resize` event while the tour is open. That keeps the spotlight on
the right spot while the page smooth-scrolls to it.

**Scrolling to a step.** `scrollToTarget()` scrolls so the part's top sits just
below the sticky header (its height is measured, so this works for the one-row
and two-row headers). A short part then leaves room for the card below it; a
part taller than the screen still shows where it starts.

**Placing the card.** `position()` tries four places in order and uses the
first that fits on screen: **below** the part, **above** it, to its **right**,
to its **left**. Only if none fit (a part taller and wider than the free space,
such as GitHub and Contact on a phone) is the card pinned to the bottom of the
screen, over the lower part of the section. Two named constants control the
spacing: `TOUR_PAD` (8px between the part and the spotlight's edge) and
`TOUR_GAP` (12px between the spotlight, the card and the screen edge).

**Hidden sections.** A part inside a section the visitor has hidden takes up
no space, so `getBoundingClientRect()` reports a 0×0 box at the top-left corner,
and the first version of the tour pointed there (found while testing in Safari
with every section hidden). Before each step, `openHiddenSection()` now checks
for a hidden ancestor and clicks that section's **Show** button:

```js
const hiddenParent = target.closest('[hidden]');
const showButton = document.querySelector('[data-toggle="' + hiddenParent.id + '"]');
if (showButton) showButton.click();
```

Clicking the real button means the section opens, and stays open, exactly as
if the visitor had clicked it, with no duplicated show/hide logic. As a safety
net, if a part still has no size for any other reason, the step behaves like
the welcome step instead of pointing at the corner.

**Keyboard and focus.** While the tour is open, one `keydown` listener handles:

| Key | Action |
|---|---|
| → | Next step (Finish on the last) |
| ← | Previous step |
| Esc | Close the tour |
| Tab / Shift+Tab | Cycle through Skip, Back and Next only (`keepFocusInCard()`), so focus cannot reach the dimmed page |

The card has `role="dialog"`, `aria-modal="true"`, `aria-labelledby` (the title)
and `aria-describedby` (the text), and `tabIndex = -1` so the script can focus
the card itself. Focus moves to the card on every step, so a screen reader reads
the new title and text; `preventScroll: true` stops that focus from moving the
page. When the tour closes, focus returns to the **Take the tour** button.

The Next and Back buttons and the arrow keys call the same two functions,
`goNext()` and `goBack()`, so they always behave the same.

**Starting the tour (`initTourControls`).**

- The **Take the tour** button in the header starts it at any time.
- On a first visit, the `#tour-prompt` card appears in the bottom-right corner
  after `TOUR_PROMPT_DELAY_MS` (1 second), with **Start tour** and
  **No thanks**. It does not dim or block the page, so it can be ignored.
- Starting the tour from either place, or choosing No thanks, saves
  `tourSeen` through the `storage` helper, so the prompt never shows again. The
  check is repeated when the delay ends, so using the header button during that
  second also stops the prompt.
- If storage is blocked, the prompt simply shows on each visit.

**Reduced motion.** Scrolling between steps uses `behavior: 'auto'` (instant)
when `prefersReducedMotion` is true, and the prompt's fade-in is removed by the
global reduced-motion rule.

## Images, icons and link preview

**Project photos.** Each project card shows a stock photo that represents the
project (there are no screenshots of the original projects): a terminal for
TermFS, a booking calendar for the Classroom Reservation System, and a Basys 3
FPGA board for the queue system. They are from Unsplash and credited in the
README. Each was cropped to the cards' 16:9 shape (the FPGA photo zoomed in on
the board), resized to 800×450 (twice the largest size a card is shown at, for
sharp high-density screens) and saved as WebP, which took them from 380–970 KB
to about 40 KB each.

**Icons.** `assets/icons/` holds the **MJ** icon in three forms, linked from
`<head>`:

```html
<link rel="icon" href="assets/icons/favicon.svg" type="image/svg+xml">
<link rel="icon" href="assets/icons/favicon-32.png" type="image/png" sizes="32x32">
<link rel="apple-touch-icon" href="assets/icons/apple-touch-icon.png">
```

The SVG stays sharp at any size; the PNG is for browsers that cannot use SVG
icons; the 180px `apple-touch-icon` is used when the site is saved to an iPhone
or iPad home screen.

**Link preview.** Open Graph tags (`og:title`, `og:description`, `og:url`,
`og:image` with its size and alt text) and `twitter:card` make shared links
show a card with `og-preview.png` (1200×630: the MJ icon, the name and
"Computer Science student at KFUPM" on the dark-theme navy). These tags must use
full addresses, because apps like WhatsApp fetch the preview from the internet,
so they point at the live GitHub Pages site.

## What the site remembers

| Key | Storage | Value | Set by |
|---|---|---|---|
| `theme` | localStorage | `light` / `dark` | Theme toggle |
| `projectFilter` | localStorage | `all` / `software` / `hardware` | Category buttons |
| `projectLevel` | localStorage | `all` / `beginner` / `medium` / `hard` | Level buttons |
| `projectSort` | localStorage | `newest` / `oldest` / `title` | Sort menu |
| `loggedIn` | localStorage | `true` (absent when logged out) | Login |
| `visitorName` | localStorage | the visitor's name | Login, step 2 |
| `hiddenSections` | localStorage | JSON list of hidden `*-body` ids | Hide / Show buttons (and the tour, when it opens a section) |
| `tourSeen` | localStorage | `true` once the tour was started or declined | Tour button, first-visit prompt |
| `githubRepos` | sessionStorage | `{ savedAt, data }`, reused for 10 minutes | `fetchJSON` |
| `weather` | sessionStorage | `{ savedAt, data }`, reused for 15 minutes | `fetchJSON` |

Nothing is sent to any server: the login, the name and every choice stay in the
visitor's own browser.

## Animations and reduced motion

All animations use only `opacity` and `transform`, which browsers can animate
without recalculating layout.

**One shared keyframe.**

```css
@keyframes fade-up {
  from { opacity: 0; transform: translateY(12px); }
  to   { opacity: 1; transform: none; }
}
```

**Cards.** `.project-card` and `.repo-card` play `fade-up` over 0.35s. Because
`render()` rebuilds the cards on every filter or search, the animation replays
each time. `createCard` sets `animationDelay` to `index × 60ms`, so cards appear
one after another.

The fill mode is `backwards`, not `both`. A running or filled animation
overrides normal styles, which would cancel the card's hover lift
(`transform: translateY(-4px)`). `backwards` only applies the starting frame
during the stagger delay, then releases the card when the animation ends, so
hover still works.

**Form message.** `.form-status.success` plays `fade-up`. A CSS animation only
starts when its class is added, so on a second successful submit the class
would already be present and nothing would move. `setStatus()` therefore
removes the class, reads `status.offsetWidth` (which forces the browser to apply
that change immediately), and then adds the class again, so the message animates
on every submit.

**Empty state, weather card and tour prompt.** The empty-search box, the
weather card and the first-visit tour prompt also fade up when they appear.

**Reduced motion.** Visitors who turn on *Reduce motion* (macOS: System Settings
→ Accessibility → Display; iOS: Settings → Accessibility → Motion) get every
change instantly:

- JavaScript: `prefersReducedMotion` uses
  `window.matchMedia('(prefers-reduced-motion: reduce)')`; the scroll reveal
  does not run at all, and the tour scrolls between steps instantly.
- CSS: inside `@media (prefers-reduced-motion: reduce)`, animation and
  transition durations are cut to effectively zero, delays are removed, and
  smooth scrolling is switched off. Content still updates; it just does not
  move.

This is not required by the assignment, but animation can cause discomfort for
some people, and supporting the system setting costs about ten lines.

## Accessibility

- Semantic landmarks: `header`, `nav`, `main`, `section`, `article`, `footer`.
- Filter and level buttons are real `<button>`s in `role="group"` containers
  with an `aria-label`, and announce their selected state through
  `aria-pressed`.
- Hide/Show buttons use `aria-expanded` and `aria-controls`, so a screen reader
  knows what they open and whether it is open.
- The search box and sort menu have `<label>`s that are hidden visually
  (`.visually-hidden`) but still read by screen readers.
- The login window is a native `<dialog>` opened with `showModal()`: focus
  moves into it, stays inside while it is open, Escape closes it, and focus
  returns to the Log in button afterwards. Its fields have labels, and errors
  are tied to them with `aria-describedby` and `aria-invalid`.
- The result count uses `aria-live="polite"`, and the GitHub and weather
  messages appear in `role="status"` regions, so changes are announced without
  interrupting.
- Retry and Clear search are focusable buttons; Clear search returns focus to
  the search box.
- **Guided tour:** the card is a labelled `role="dialog"` with
  `aria-modal="true"`; focus moves to it on each step so screen readers read the
  new step, Tab stays inside it, the arrow keys and Esc work, and focus returns
  to the Take the tour button afterwards.
- Each project photo has its own `alt` text describing the image.
- Reduced-motion support, described above.
- Carried over from Assignment 1: labelled contact form fields with errors tied
  by `aria-describedby`, an active nav link marked by more than colour, visible
  focus, and dark-theme colours adjusted for contrast.

Lighthouse Accessibility score: **100** (mobile and desktop).

## Performance

**Lighthouse on the live site** (GitHub Pages):

| | Performance | Accessibility | Best Practices | SEO |
|---|---|---|---|---|
| Mobile | 100 | 100 | 100 | 100 |
| Desktop | 100 | 100 | 100 | 100 |

During development, a local mobile run was also compared against the
Assignment 3 code under the same conditions: Assignment 4 scored 100 with a
Largest Contentful Paint of 1.3 s, against 97–98 and 2.4 s for Assignment 3. (A
single cold first run scored 93; repeated runs scored 100.)

**What was done for Assignment 4**

- **Compressed photos.** The project photos are WebP at 800×450, about 40 KB
  each instead of 380–970 KB, and still load lazily with their size reserved
  (`width="800" height="450"`), so nothing jumps (Cumulative Layout Shift: 0).
- **The tour costs nothing until it is used.** Its elements are built once but
  only added to the page when the tour starts, and its `scroll`, `resize` and
  `keydown` listeners are added on start and removed on close.
- **Unused code removed.** Every CSS class and id was checked against the HTML
  and JavaScript, and every function and constant in `script.js` against where
  it is used; none were unused. The placeholder SVG and the old `.logo` rule
  were removed once nothing used them.
- **Deployed with compression and caching.** GitHub Pages serves the files
  compressed and with cache headers, which a local test server does not.

**Carried over from Assignment 3:** `preconnect` to both API hosts,
`sessionStorage` caching of API answers (10 and 15 minutes), lazy images with
reserved size, the shared `storage` and `fetchJSON` helpers and merged CSS
rules, no dependencies, no build step and no web fonts, `defer` on the script,
only `opacity` and `transform` animated, and `IntersectionObserver` instead of
scroll listeners.

**Lighthouse suggestions left on purpose**

| Suggestion | Why it was left |
|---|---|
| Minify CSS and JavaScript | Minifying removes the comments and formatting that make the code readable and explain how it works, which matters more for this project than a few KiB. |
| Properly size images (about 12 KB per photo on phones) | Phones show the photos at about 340px wide, so a smaller copy for phones (`srcset`) would save about 12 KB each. With the score already at 100, it was not worth a second set of files. |
| Render-blocking requests | The stylesheet has to load before the page can be drawn; that is expected for any styled page, and it did not lower the score. |

## Deployment

The site is published with **GitHub Pages** from the `main` branch, root
folder (Settings → Pages → *Deploy from a branch*). Every push to `main`
updates the live site within a minute or two:

<https://mjbukannan.github.io/202366970-MohamedBukannan-assignment4/>

There is no build step, so the files in the repository are exactly the files
that are served. All paths in the page are relative (`css/styles.css`,
`assets/images/...`), so the same files work from the repository folder, a
local server and GitHub Pages; only the Open Graph tags use full addresses,
because they are read by other apps.

Checked on the live site: the page, photos, icons and styles load (all
status 200); the GitHub API returns the repositories and Open-Meteo the
weather; the first-visit prompt appears, all 7 tour steps highlight their part,
the tour closes and returns focus to the tour button; no console errors; and
the link preview card appears when the link is shared.

## Browser and device testing

**Automated (Chromium, Playwright).** The page was served locally and driven by
scripts, with both APIs mocked where a state had to be forced. The Assignment 3
checks (sort, filter, levels, empty state, remembered choices, visit timer,
login and logout, Hide/Show, weather and GitHub success and errors, cache,
timeout, dark mode) were kept. Assignment 4 added:

| Check | Result |
|---|---|
| Tour, all 7 steps | Each step shows the right title and text and highlights the right part, at 1280px, 1440px and 375px |
| Tour placement on desktop | Card below short parts; beside the contact form; never covering the highlighted part |
| Tour placement on a phone | Top of each part just under the header; card pinned to the bottom for the GitHub and Contact sections |
| Tour in dark mode | Page visibly dimmed, highlighted part outlined in the accent colour |
| Tour with every section hidden | Each section the tour visits is opened and highlighted; About (not part of the tour) stays hidden |
| Keyboard | Enter on the tour button opens it; → / ← move; Esc closes; seven → presses finish it |
| Focus | Tab and Shift+Tab cycle Skip, Back and Next only; focus returns to the tour button on close, also when started from the prompt |
| First-visit prompt | Hidden at first, appears after 1 second; No thanks hides it and it stays hidden after a reload; the header button during the delay stops it appearing |
| Reduced motion | Instant scrolling between steps; no prompt animation |
| Project photos | All three load at 800px in both themes, with their own alt text |
| Header and search | At 320, 375, 480, 600, 768, 860, 900, 1024, 1440 and 1920px: no horizontal scrolling, no wrapped pill labels, header aligned with the content, search box full width below 480px |
| Console | No errors |

**Manual.** Tested by hand in **Safari** and **Chrome** on macOS, locally and
on the live site, at desktop and narrow window widths, in both themes. Two bugs
were found this way and fixed: the tour's highlight was invisible in dark mode,
and with sections hidden the tour pointed at the top-left corner (both
described above). Lighthouse was run on the live site for mobile and desktop.

## Known limitations

- **The login is simulated.** Any username and password are accepted and
  nothing is checked or sent; it demonstrates state, not security. A real login
  would need a backend.
- **The contact form cannot deliver a message.** It validates every field and
  then says plainly that nothing was sent. A backend or a hosted form service
  would be the next step.
- **Both live sections depend on outside services.** If GitHub or Open-Meteo is
  down, the visitor sees the error message and Retry, but no data. GitHub's
  limit of 60 requests an hour per IP address is reduced, not removed, by the
  10-minute cache.
- **Saved choices belong to one browser.** Everything is in `localStorage`, so
  it does not follow the visitor to another browser or device, and clearing site
  data resets it.
- **The visit timer is not saved**; it restarts on every page load by design.
- **Only six repositories** are shown, and only the first 100 returned by the
  API are considered.
- **Project data lives in `script.js`.** Moving it to a separate JSON file would
  separate content from code, but would need a local server to load, since
  `fetch` of a local file is blocked over `file://`.
- **The project photos are stock images** that represent each project, not
  screenshots of it, because no screenshots of the original projects exist.
- **Safari does not show the tab icon for pages opened as local files**
  (`file://`). This is a WebKit limitation; the icon shows on the live site and
  in Chrome.
- **On a phone, the tour card covers the lower part of tall sections** (GitHub
  and Contact), because neither the section nor the card fits beside the other;
  the top of the section stays visible.
- **The tour text is written into `script.js`.** Changing the page layout (for
  example renaming a section's id) means updating the matching `target` in
  `TOUR_STEPS`.
