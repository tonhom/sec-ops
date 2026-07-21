---
name: create-html-slides
description: Create, extend, or polish self-contained HTML slide decks with a creative dark technical theme, responsive layouts, keyboard controls, URL-synchronized navigation, cards, status views, and Jira-style timelines. Use for HTML presentations, outline-to-slide conversion, adding slides, or preserving this project's presentation pattern. Do not use for PPTX files or ordinary web pages.
---

# Create HTML Slides

Build presentation-first HTML, not a scrolling page. Preserve this design language while adapting composition to the user's content. Never copy subject matter from an existing deck.

## Workflow

1. Convert the request into a concise slide outline; preserve meaning while correcting obvious language errors.
2. Choose one dominant composition per slide.
3. Implement semantic `section`, `header`, `article`, and `footer` elements.
4. Update slide counts, ARIA labels, progress, and URL navigation together.
5. Verify the first, middle, and last slides at presentation and narrow widths.

Choose a clear title when wording is uncertain. Do not stop for routine design decisions.

## Composition patterns

- Use component cards for 2–4 parallel concepts.
- Use status cards for work items and states.
- Split dense status content into `(1/2)` and `(2/2)` slides.
- Use a Jira-style schedule for dated work: work items left, calendar lanes and bars right.
- Use a deadline banner plus outcome cards for goals.
- Invent a fitting composition when needed, retaining the same tokens and hierarchy.

Keep 2–5 primary objects per slide. Add a slide instead of shrinking text.

## Theme

- Deep navy canvas with a subtle grid and restrained cyan/violet glows
- White primary text and cool-gray supporting text
- Cyan, violet, green, and amber accents used consistently
- Translucent panels, thin borders, rounded corners, and soft depth
- Large gradient titles, uppercase kickers, compact footers
- Inline SVG icons using `currentColor`; no external dependency by default

Decoration must improve comprehension.

## Navigation contract

Place Previous and Next controls at the top-right and reserve header space for them. Support Arrow keys, Page Up/Down, Space, Home, and End. Read and update `?slide=N`; support browser Back/Forward. Show a counter and progress bar. Respect `prefers-reduced-motion`.

Default to one self-contained HTML file. Separate CSS/JavaScript only when the project structure benefits.

## Timeline precision

Treat schedules as real calendar grids.

1. Determine the inclusive date range.
2. Give each day equal width: `100 / numberOfDays` percent.
3. Derive positions from elapsed days and widths from inclusive duration.
4. Align month dividers, weekends, unavailable periods, bars, and milestones to the same cells.
5. Render weekend and unavailable stripes below task bars.
6. If adding a gutter, subtract it from width so the endpoint remains in its correct cell.
7. Ensure Friday-ending bars do not bleed into Saturday through shadows or rounded corners.

Use diagonal stripes for weekends and unavailable periods. Do not label unavailable periods unless asked.

## Responsive behavior

- Keep desktop slides within the viewport.
- Collapse card grids on narrow screens.
- Let wide schedules scroll horizontally rather than crushing text.
- Use `clamp()` for fluid type and spacing.
- Keep controls reachable and titles unobstructed.

## Quality gate

Verify that slide count, counter, ARIA labels, and progress agree; `?slide=1` and the last slide work; controls disable at boundaries; graphics do not overlap borders or text; calendar geometry aligns at weekends and month changes; content fits 16:9; and no sample content or placeholders remain.

Use browser screenshots and navigation tests when available. Otherwise run structural checks and disclose that visual verification was unavailable.
