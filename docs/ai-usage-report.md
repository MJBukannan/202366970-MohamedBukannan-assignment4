# AI Usage Report

SWE 363 — Assignment 4: Personal Web Application · Mohamed AlJawad Bukannan (202366970)

## Tools Used & Use Cases

I used one AI tool for this assignment: **Claude (Opus 5.5, Anthropic)**, in
one conversation over two days (November 27–28, 2026). Claude could read my
course folder and my repository, run commands in the repository, test the site
in a headless browser, open the live site in a browser, and search the web. I
used it for:

- **Planning.** Finding that Portfolio Assignment 4 was the new assignment,
  syncing my course notes with the course repository, listing the
  requirements, and proposing a step-by-step plan, which I changed before we
  started.
- **Code generation.** Writing the guided tour in four parts (engine, steps,
  button and first-visit prompt, keyboard and phone layout), the bug fixes I
  reported, the responsive header fixes, and the icon and link preview tags,
  each after I had approved its plan.
- **Explanation.** Explaining what each change does and how it works; for
  example, after the first part of the tour I asked for a full explanation of
  the code before moving on.
- **Ideas and research.** Suggesting ideas for the innovation feature, and
  finding free stock photos for my projects.
- **Images.** Cropping, resizing and compressing the project photos I chose,
  and generating the MJ icons and the link preview card.
- **Testing.** Running the site in a headless browser at ten screen widths and
  both themes, checking the tour's keyboard and focus behaviour, and checking
  the live site after I deployed it.
- **Documentation support.** Drafting the README, the technical
  documentation, the user guide and this report, which I then reviewed and
  edited.
- **Presentation.** Drafting the slide deck and its speaker notes from my
  outline, taking the screenshots used on the slides, making the PDF of the
  slides, and converting my screen recording to a smaller MP4.
- **Git.** Making the commits (each with an `Assisted-by` line) once I had
  checked the change and said so. I pushed them and turned on GitHub Pages
  myself.

## Benefits & Challenges

**Benefits**

- **Small, reviewable steps.** We worked one step at a time: for each one I
  saw the plan, changed it if needed, and only then let code be written. I then
  tested the change and asked for the commit, so the repository has one clear
  commit per change.
- **Ideas I could choose from.** For the innovation feature I got two rounds of
  ideas with the effort each needed, and chose the guided tour.
- **Testing at many sizes.** Automated runs checked the layout at ten widths
  from 320px to 1920px in both themes, which found the squashed header on
  tablets and the cut-off search box on small phones.

**Challenges**

- **It moved too fast at first.** Early on it talked about several steps at
  once and started on a step before I had agreed to it. I told it to slow down
  and go one step at a time, and to wait for my answer before changing or
  committing anything.
- **Its testing missed two real bugs, which I found in Safari.** The tour's
  highlight was invisible in dark mode, because the dimming colour was almost
  the same as the dark background; and when my sections were hidden, the tour
  pointed at the top-left corner instead of the section. The automated tests
  had only run in light mode with every section showing. Both were fixed after
  I reported them with a screenshot.

## Learning Outcomes

- **Building an overlay that highlights one element.** A box placed over the
  element with a very large `box-shadow` darkens everything around it, without
  cutting a hole in an overlay.
- **Positioning against the window.** `getBoundingClientRect()` gives an
  element's position on screen, and anything with `position: fixed` has to be
  measured again on every `scroll` and `resize` event.
- **Hidden elements have no size.** An element inside something with `hidden`
  reports a 0×0 box at the top-left, which is why the tour pointed at the
  corner; `element.closest('[hidden]')` finds the hidden ancestor.
- **Colour depends on the theme.** A colour that works in light mode can
  disappear in dark mode, so it should be a theme token, tested in both themes.
- **Focus management.** `tabIndex = -1` lets a script focus a non-button
  element, `aria-modal` tells screen readers to ignore the page behind a dialog,
  focus can be kept inside a card by handling Tab, and returning focus to the
  button that opened something matters for keyboard users.
- **Responsive layout with Flexbox.** `flex-wrap`, `order` and
  `flex-basis: 100%` turn a one-row header into two rows without changing the
  HTML, and `max()` with `calc()` lines the header up with the content on wide
  screens.
- **Images for the web.** Cropping to the shape they are shown in, resizing to
  about twice the displayed size, and saving as WebP took each photo from
  380–970 KB to about 40 KB.
- **Icons and link previews.** Why a site needs an SVG icon, a PNG fallback and
  an `apple-touch-icon`; that Safari does not show tab icons for local files;
  and that Open Graph tags need full addresses because other apps read them.
- **Deployment.** Publishing with GitHub Pages from the `main` branch, and
  running Lighthouse on the live site.

## Responsible Use & Modifications

I did not hand in AI output that wasn't either modified or verified by me. For every step I reviewed and
approved the plan, read the explanation of the change, tested it in my own
browser, added fixes in the plan and output and only then asked for the commit. The decisions were mine, and I
changed the AI's suggestions where they did not fit:

- **Set the pace.** I stopped the AI when it moved ahead, and had every step
  planned and agreed before any code, and every commit made only when I asked.
- **Chose the feature.** I asked for more ideas before choosing the guided tour.
- **Rewrote the tour text.** I rewrote six of the seven step texts in my own
  words.
- **Found and reported bugs.** I tested the tour in Safari and found the dark
  mode and hidden-section bugs, and decided that sections the tour opens should
  stay open.
- **Changed the design.** I moved the tour button to where my name was in the
  header (my name is already the About heading), chose MJ for the icon, and
  decided the project cards should have no links because the projects have no
  public repositories.
- **Chose the photos.** I found the calendar and FPGA photos on Unsplash myself
  and chose the terminal photo from the AI's suggestions.
- **Kept things simple where I preferred.** I kept the contact form front-end
  only, skipped smaller phone images, and left the third project card on its own
  row on tablets.
- **Deployed and verified it myself.** I pushed the commits, turned on GitHub
  Pages, ran Lighthouse on the live site (100 on mobile and desktop), and tested
  the link preview.

Every AI-assisted commit ends with `Assisted-by: Claude Opus 5.5 (Anthropic)`.
The project photos are not AI-generated; they are Unsplash photos credited in
the README. The full conversation and the AI's intermediate output are in the AI
Evidence ZIP submitted on Blackboard.

## AI use for the presentation

- **Slides:** Claude drafted the deck (layout, design and text) and the
  speaker notes. I changed the content: I gave my own motivation, outcomes,
  lessons learned and future plans, removed slides and items I did not want,
  merged the resolved, unresolved and planned work into one slide, reordered
  the slides and asked for the dark and light backgrounds to alternate.
- **Screenshots:** the two screenshots on the slides were taken by Claude from
  my site.
- **Voice and recording:** I recorded the presentation and the live demo
  myself, in my own voice. No AI voice-over was used.
- **Video editing:** none. Claude only converted my screen recording to a
  1080p MP4 so it fits in the repository; nothing was cut or changed.
- **PDF:** Claude made `slides.pdf` from the deck.

## Usage Log

| ID | Tool (model) | Date | Purpose | Files affected | What you changed and how you verified it |
|----|--------------|------|---------|----------------|------------------------------------------|
| C01 | Claude Opus 5.5 (Anthropic) | 2026-11-27 to 2026-11-28 | Found the new assignment and synced my course notes; planned the assignment step by step; suggested innovation ideas; wrote the guided tour in four parts and fixed the two bugs I reported; added the icons, project photos, link preview and responsive header fixes; tested in a headless browser and on the live site; drafted the documentation; drafted the presentation slides and made their PDF; converted my recording to MP4; made the commits | `index.html`, `js/script.js`, `css/styles.css`, `assets/icons/*`, `assets/images/*`, `README.md`, `docs/*.md`, `presentation/*`; removed `assets/images/project-placeholder.svg` | Changed the plan to go one step at a time with my approval before every change and commit; chose the guided tour; rewrote the tour text; moved the tour button to where my name was; chose MJ and the photos. Verified each step by reading the explanation and testing it in Safari before its commit; found the dark-mode and hidden-section bugs this way; pushed, deployed, and ran Lighthouse on the live site (100 on mobile and desktop) |
| A01 | Claude Opus 5.5 (Anthropic) | 2026-11-27 | Code: the guided tour (first version and final version), header and search layout fixes | `js/script.js`, `css/styles.css`, `index.html` | Rewrote the step texts; moved the tour button into the header in place of my name; reported the invisible dark-mode highlight and the corner bug with hidden sections, which were fixed; chose to keep opened sections open. Tested every part in Safari and Chrome before its commit |
| A02 | Claude Opus 5.5 (Anthropic) | 2026-11-27 | Images: the MJ icons and the link preview card (AI-generated), and the crops of the Unsplash photos I chose | `assets/icons/*`, `assets/images/*` | Chose the initials MJ; chose the photos; checked the icon on the live site and the preview card by sharing the link |
| A03 | Claude Opus 5.5 (Anthropic) | 2026-11-28 | README: the AI's draft and the final version | `README.md` | Improved the wording; fixed inacurate or missed info; made it simpler and easier to understand. |
| A04 | Claude Opus 5.5 (Anthropic) | 2026-11-28 | Technical documentation: the AI's draft and the final version | `docs/technical-documentation.md` | Reviewed it against the code and made sure I agree with what is written  |
| A05 | Claude Opus 5.5 (Anthropic) | 2026-11-28 | User guide: the AI's draft and the final version | `docs/user-guide.md` | Decided it should be a separate file; reviewed it against the code and made sure I agree with what is written |
| A06 | Claude Opus 5.5 (Anthropic) | 2026-11-28 | This report: the AI's draft and the final version | `docs/ai-usage-report.md` | Reviewed and added things that the AI was not aware of. |
| A07 | Claude Opus 5.5 (Anthropic) | 2026-11-28 | Presentation: the AI's draft of the slides and speaker notes, the final slides and their PDF, and the conversion of my recording to MP4 | `presentation/slides.pdf`, `presentation/demo-video.mp4` | Gave my own motivation, outcomes, lessons and future plans; removed and merged slides, reordered them and set the alternating backgrounds; recorded the presentation myself; checked the PDF and the video |

## Declaration

> I declare that this report and the attached evidence document all of my AI use in this assignment, with complete and unedited conversations, and that I understand and can explain all the code I submitted. I understand that undeclared AI use or a false declaration will be treated as plagiarism according to KFUPM regulations.

Name: Mohamed AlJawad Bukannan
Student ID: 202366970
Date: 28 Nov, 2026
