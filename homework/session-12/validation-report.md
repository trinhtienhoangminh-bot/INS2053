# Homework 12 Validation Report

Date: 2026-12-14

## Files Checked

- `project/index.html`
- `project/about.html`
- `project/activities.html`
- `project/media.html`
- `project/contact.html`
- `project/css/style.css`
- Referenced local favicon, poster, image, video, audio, and stylesheet assets

## HTML Validation

The W3C Nu Validator was attempted by POSTing each HTML file to `https://validator.w3.org/nu/?out=json`. Every request returned HTTP 403 Forbidden before a validation result was returned. Therefore, the official W3C result for every page is **not verified**; no zero-error claim is made.

| File | Local structural checks | W3C Nu result |
|---|---|---|
| `project/index.html` | Pass: HTML5 doctype, `lang`, head/body, balanced tag nesting, no duplicate IDs, images have `alt`, local references resolve | Not verified: HTTP 403 |
| `project/about.html` | Pass: HTML5 doctype, `lang`, head/body, balanced tag nesting, no duplicate IDs, local references resolve | Not verified: HTTP 403 |
| `project/activities.html` | Pass: HTML5 doctype, `lang`, head/body, balanced tag nesting, no duplicate IDs, local references resolve | Not verified: HTTP 403 |
| `project/media.html` | Pass: HTML5 doctype, `lang`, head/body, balanced tag nesting, no duplicate IDs, image has `alt`, local references resolve | Not verified: HTTP 403 |
| `project/contact.html` | Pass: HTML5 doctype, `lang`, head/body, balanced tag nesting, no duplicate IDs, image has `alt`, local references resolve | Not verified: HTTP 403 |

Local checks also confirmed one navigation, one footer, and one active navigation link per page. All five pages contain the existing five-page navigation.

## CSS Validation

The W3C CSS Validator was attempted by POSTing `project/css/style.css` to `https://jigsaw.w3.org/css-validator/validator?output=json`. It returned HTTP 403 Forbidden before a validation result was returned. Therefore, the official CSS Validator result is **not verified**.

As a local browser check, Chromium loaded the project stylesheet, exposed 48 CSS rules through CSSOM, and applied the expected body font/color and navigation background color. This confirms the stylesheet parsed and its tested rules applied in that browser; it is not a substitute for the W3C validator.

## Findings and Fixes

- No mismatched or unclosed tags were found by the local tag-stack check.
- No duplicate `id` values were found.
- No `<img>` without an `alt` attribute was found.
- No broken relative `href`, `src`, or `poster` references were found.
- HTML indentation was already consistently two spaces. CSS declarations were already formatted one per line.
- HTML section comments were missing. Added comments for the header, navigation, main content, footer, and the Activities table / Media sections.
- CSS region comments were missing. Added comments to group base typography, text/links, header, navigation, layout, images, media, table, reduced-motion, footer, and responsive rules. Corrected the Footer comment placement so it labels the footer rules.
- No design, navigation, table, media, or responsive behavior was intentionally changed.

No HTML or CSS syntax error was confirmed by the available local checks. The W3C 403 responses are an environment/access limitation, not a document error.

## Remaining Warnings

- Official W3C HTML and CSS results remain unverified because both validator endpoints returned HTTP 403 for the validation requests.
- Google Fonts and three existing Unsplash images require an internet connection. Their use is unchanged; they are external assets rather than broken local references.
- A basic regex semicolon scan reported pseudo-class selector lines as possible missing semicolons. Inspection confirmed those are selectors, not declarations; this false positive was excluded from the findings.

## Regression Check

- All five pages retain their navigation, active-page state, and footer.
- All local links and referenced local assets resolve.
- The Activities table markup remains present.
- The Media page retains its MP4/WebM video sources and MP3 audio source with controls and fallback links.
- The favicon and project README are untouched.
- Browser checked all five pages at 1280px desktop and 375px mobile viewport settings. No page had horizontal overflow; each rendered five navigation links, one active link, and a footer.
- Home and Contact images loaded with alt text. The Media poster and favicon loaded. The local favicon returned HTTP 200 with `image/png`.
- Navigation click-through succeeded: Home → About → Activities → Media → Contact → Home.
- Activities still renders six data rows, five column headers, and its merged cell.
- Video (MP4) and audio (MP3) both played and paused in the browser; the video duration reported 5.055 seconds and audio duration 2.074 seconds.
- CSSOM exposed 48 rules from the project stylesheet, and the expected body font/color and navigation background were applied.
- Formatting audit: zero HTML indentation violations, four top-level section comments per HTML page, and 136 CSS declarations with no missing semicolons.

## User Follow-up

When the W3C validator endpoints are reachable, submit each of the five HTML files to Nu and the stylesheet to Jigsaw, then append the returned error/warning counts here. No commit or push was performed.
