# Problem and Fix Register

Locations refer to line numbers in `broken.html`.

| # | Location in broken.html | Problem | Fix in fixed.html | Why the fix matters |
|---|---|---|---|---|
| 1 | Line 2: `<html>` | Missing document language. | Add `lang="en"` to the html element. | Assistive technologies can use the declared language for pronunciation and language processing. |
| 2 | Lines 3–5: head | Missing document title. | Add `<title>BrightPath | About Us</title>`. | Identifies the page in browser tabs, history, bookmarks, and assistive-technology contexts. |
| 3 | Lines 7–8 | Heading jumps from h1 to h3. | Change the second heading to h2 and structure later sections with h2 headings. | A logical hierarchy helps screen-reader users navigate and understand the page outline. |
| 4 | Lines 10–12 | Missing closing p and strong tags; div closes while nested inline content remains open. | Close strong and p before closing the containing element; use separate complete paragraphs. | Correct nesting gives the parser a predictable document tree and avoids unintended containment. |
| 5 | Line 17 | Meaningful image has no alt attribute. | Add descriptive alt text that accurately describes the image. | Communicates relevant image information to people who cannot see it. |
| 6 | Line 22 | Relative link points to pages/services.html, which does not exist. | Replace it with a working in-page link to #services (or add the intended page). | A broken link prevents users reaching the promised destination. |
| 7 | Line 29 | Label for="email" does not match input id="user-email". | Make the input id="email". | Programmatic label association lets assistive technologies announce the field's purpose and makes the label clickable. |
| 8 | Line 31 | Name text is not an associated label. | Use a label with for="name" and input id="name". | Makes the field purpose available to assistive technologies and clicking the label focuses the input. |
| 9 | Lines 25 and 35 | Duplicate id="contact". | Keep one unique contact id; remove or rename the other. | IDs must be unique so fragment links, scripts, and relationships identify the intended element. |
| 10 | Lines 39–40 | First li lacks an explicit closing tag before the next item. | Close each li explicitly. | Clear list-item boundaries avoid unintended nesting and improve maintainability. |
| 11 | Document head | Missing viewport declaration (additional quality issue). | Add a viewport meta element. | Helps the page use the device viewport appropriately on mobile. |

## Validation notes

The Nu HTML Checker checks HTML conformance. It is not a complete accessibility auditor or a general link crawler. Broken relative URLs, the contextual accuracy of alt text, and the usefulness of heading and label wording also require manual review.

Required screenshots must be captured directly from the live W3C Nu HTML Checker:
https://validator.w3.org/nu/

Validate each file separately. Keep the initial error screenshot for broken.html and the final result screenshot for fixed.html. Do not fabricate validation evidence.
