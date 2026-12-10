# Quality Assurance and Testing Log

**Project:** CCCS 101 E-Portfolio  
**Version:** v1.0  
**Student:** Angel Borromeo

## 1. Website Testing

| Test Item | Expected Result | Status |
|---|---|---|
| Homepage | Opens correctly | Passed |
| About Page | Displays personal information | Passed |
| Projects Page | Displays project information | Passed |
| Domains Page | Displays learning domains | Passed |
| Reflections Page | Displays personal reflections | Passed |
| Contact Page | Displays contact details | Passed |
| Navigation Links | Directs to correct pages | Passed |
| CSS Styling | Applies the website design | Passed |
| Lighthouse Accessibility | Accessibility score of 90 or higher | Passed – 100/100 |
| Desktop Responsiveness | Layout adjusts at 1280px | Passed |
| Mobile Responsiveness | No horizontal scrolling at 375px and 320px | Passed |

## 2. HTML and CSS Validation

The six HTML pages and the CSS stylesheet were checked using the W3C validators. Reported errors were reviewed and corrected. Validation screenshots were saved in the evidence folder after successful validation.

## 3. Bugs Found and Fixed

| No. | Bug Found | Where | Fix | Fix Commit |
|---|---|---|---|---|
| 1 | The active link in the navigation bar was almost invisible because its color was nearly the same as the header background. | css/style.css (`.nav-links a.active`) | Changed the active link color to a dark color and kept the underline so the current page is easy to see. | [commit hash] – [commit message] |
| 2 | The footer on some pages had no `site-footer` class, so it did not receive the footer design. | reflections.html, domains.html | Added `class="site-footer"` to the `<footer>` element. | [commit hash] – [commit message] |
| 3 | The footer on some pages still showed the placeholder "Student Name" instead of my name. | index.html, about.html, contact.html | Replaced the placeholder with my name. | [commit hash] – [commit message] |
| 4 | One row in the water level trace table showed a reading that did not match its peak, total, and rise rate. | projects.html (water level trace table, hour 3) | Corrected the reading to 4.2 m so all values in the row agree, and removed the note that explained the mismatch. | [commit hash] – [commit message] |
| 5 | Some pages did not have the skip link or the `main-content` id, so keyboard users could not jump past the navigation. | index.html, about.html, projects.html, contact.html | Added the skip link as the first element in `<body>` and `id="main-content"` to `<main>`. | [commit hash] – [commit message] |

## 4. Testing Summary

The E-Portfolio was tested using Visual Studio Code, Live Server, Google Chrome, and Lighthouse. The website was checked at desktop and mobile viewport sizes. It received a Lighthouse Accessibility score of 100/100 and passed the responsive layout checks at 1280px, 375px, and 320px.

## 5. Improvements

Possible future improvements include testing the website on additional browsers and devices, checking image display, and continuously improving the accessibility and responsiveness of the pages.

**Overall Status:** Quality Assurance Testing Completed.