# Personal Portfolio (Assignment 4) — Mohamed AlJawad Bukannan

A responsive personal portfolio website built for **SWE 363: Web Engineering and
Development** (Assignment 4: Personal Web Application, Term 261, KFUPM).

Assignment 4 is the final, polished version of the portfolio built across
Assignments 1–3. It adds a **guided tour** that walks first-time visitors
through the site, real **project photos**, a **site icon and link preview**,
and a **header that adapts properly** to tablets, phones and wide screens. It is
deployed on GitHub Pages and scores **100 in Lighthouse** on both mobile and
desktop.

It is a single static page written in plain HTML, CSS and JavaScript, with no
framework, no build step and no backend.

## Live site

<https://mjbukannan.github.io/202366970-MohamedBukannan-assignment4/>

## What's new in Assignment 4

| Area | What changed |
|---|---|
| Innovation: guided tour | A **Take the tour** button (top-left of the header) starts a 7-step walkthrough. Each step dims the page, outlines one part of it in the accent colour, scrolls to it, and explains it in a small card with **Back / Next / Skip**. First-time visitors get a small *"New here?"* prompt; once they start the tour or choose *No thanks*, it never shows again. The tour opens any section the visitor has hidden, works with the keyboard (←, →, Esc), keeps focus inside the card for keyboard and screen-reader users, and lays itself out for phones. |
| Professional quality | Each project card has a **real photo** (cropped, resized and compressed to about 40 KB WebP) with its own alt text, instead of a shared placeholder. The site has an **MJ icon** for browser tabs and phone home screens, and a **link preview card** (Open Graph) for when the link is shared. |
| Responsive design | The header becomes **two rows** below 860px (buttons on top, links underneath) instead of four stacked rows on phones, so it takes half the space; pill labels never wrap; the search box gets its own row on small phones; and on wide screens the header lines up with the page content. Checked from 320px to 1920px. |
| Deployment | Live on **GitHub Pages**. Lighthouse on the live site: **100** on mobile and desktop. |

## Features carried over from Assignments 1–3

- **Responsive layout** — three-column grids on desktop, two on tablet, one on
  mobile, built with CSS Grid and Flexbox.
- **Light and dark theme** — follows the operating system on the first visit,
  remembers an explicit choice, and is applied before the page paints.
- **Projects from data** — cards built from a JavaScript array, with category
  and level filters, live search, sorting and a "Showing X of Y" count, all
  remembered between visits.
- **Latest on GitHub** and **Right now at KFUPM** — my public repositories and
  the live weather in Dhahran, from the GitHub and Open-Meteo APIs. Both give up
  after 8 seconds instead of loading forever, cache their answers for the
  session, and show a friendly message with a **Retry** button if they fail.
- **Simulated login** — log in with any username and password, give a name,
  and the site greets you and fills in the contact form.
- **Hide / Show** on every section, remembered between visits.
- **Contact form validation** — inline, per-field messages. The form is
  front-end only and says so.
- **Visit timer**, **scroll spy**, **scroll reveal** and card animations, with
  all motion switched off for visitors who have turned on **Reduce motion**.

## Tech stack

| Layer | Technology |
|---|---|
| Markup | HTML5, semantic elements, native `<dialog>` for the login window |
| Styling | CSS3 — custom properties, Flexbox, Grid, keyframe animations, media queries |
| Behaviour | Vanilla JavaScript (`fetch`, `async`/`await`, `AbortController`), no libraries |
| Data | GitHub REST API and Open-Meteo API (both public, no key needed); `localStorage` and `sessionStorage` |
| Hosting and tooling | GitHub Pages, Git and GitHub, Lighthouse |

No dependencies, no package manager, no build step.

## Project structure

```
.
├── index.html                       Single page: About, Projects, GitHub, Weather, Contact
├── css/
│   └── styles.css                   All styling, including animations and the tour
├── js/
│   └── script.js                    All interactivity (see the technical documentation)
├── assets/
│   ├── icons/                       Tab icon (SVG + PNG) and home-screen icon
│   └── images/                      Project photos (WebP) and the link preview card
├── docs/
│   ├── user-guide.md                How to use the site, for visitors
│   ├── technical-documentation.md   How every feature works
│   └── ai-usage-report.md           How AI tools were used
├── presentation/
│   ├── slides.pdf                   Presentation slides
│   └── demo-video.mp4               Video presentation
├── README.md
└── .gitignore
```

## Running it locally

Clone the repository:

```bash
git clone https://github.com/MJBukannan/202366970-MohamedBukannan-assignment4.git
cd 202366970-MohamedBukannan-assignment4
```

**Option 1 — serve it locally (recommended).** Any static server works. With
Python, which is already installed on macOS and most Linux systems:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

In VS Code, the **Live Server** extension does the same thing: right-click
`index.html` and choose *Open with Live Server*.

**Option 2 — open the file directly.** Double-click `index.html`. Everything
works, with two small differences: some browsers block `localStorage` for pages
opened over `file://`, so saved choices may not be remembered between visits,
and Safari does not show the tab icon for local files.

There is nothing to install and nothing to build. The GitHub and weather
sections need an internet connection; without one they show an error message
with a **Retry** button.

## Using the site

Press **Take the tour** in the top-left corner for a guided walkthrough. The
full visitor guide (every feature, what the site remembers, and what to do if
something does not load) is in [`docs/user-guide.md`](docs/user-guide.md).

## Browser support

Tested by hand in **Safari** and **Chrome** on macOS, on the live site, and
with automated Playwright runs in Chromium at widths from 320px to 1920px in
both themes. Lighthouse was run on the live site.

The features used — `fetch`, `async`/`await`, `AbortController`, `<dialog>`,
`IntersectionObserver`, the Page Visibility API, CSS custom properties, WebP
images and Web Storage — are supported in current versions of Chrome, Edge,
Safari and Firefox.

Details are in the [technical documentation](docs/technical-documentation.md).

## AI usage

AI assistance (Claude) was used to plan the assignment against the guideline,
to help write the new features, to explain every change, to test in a headless
browser and on the live site, to prepare the images, and to draft the
documentation. I worked through it one step at a time: for each step I asked
for the plan first, decided what to build, checked the code and the result in
the browser myself, and only then had it committed.

My own decisions shaped the result. For example, I asked to slow down and go
step by step after the first plan, chose the guided tour as the innovation
feature, rewrote the tour text, found two bugs while testing in Safari (the
highlight was invisible in dark mode, and the tour pointed at the corner when
sections were hidden), moved the tour button to where my name was in the
header, and chose the project photos.

The full account is in [`docs/ai-usage-report.md`](docs/ai-usage-report.md).

## Credits

Project photos from [Unsplash](https://unsplash.com), used under the Unsplash
License:

- TermFS — terminal photo by
  [@disruptxn](https://unsplash.com/photos/laptop-compute-displaying-command-prompt-vII7qKAk-9A)
- Classroom Reservation System — calendar photo by
  [Gaining Visuals](https://unsplash.com/photos/person-using-computer-with-calendar-wKu5yvAT0bg)
- Digital Queue Management System — FPGA board photo by
  [Sourabh Belekar](https://unsplash.com/photos/black-and-blue-laptop-computer-iL9N_F2YJN0)

Live data from the [GitHub REST API](https://docs.github.com/en/rest) and
[Open-Meteo](https://open-meteo.com/).

## Presentation

- [Slides (PDF)](presentation/slides.pdf) — introduction, technical
  demonstration, deep dive (what was resolved, left out and planned; the
  guided tour; lessons learned) and conclusion
- [Video presentation](presentation/demo-video.mp4) — the slides and a live
  demo of the site

## Documentation

- [User guide](docs/user-guide.md) — how to use the site
- [Technical documentation](docs/technical-documentation.md) — file structure,
  how each feature works, accessibility, performance, testing and known
  limitations
- [AI usage report](docs/ai-usage-report.md)

## Author

**Mohamed AlJawad Bukannan** — Computer Science, King Fahd University of
Petroleum and Minerals
Student ID 202366970 · SWE 363, Section 01, Term 261
