# AI Prompt & Development Notes

This file logs AI-assisted development prompts and a short reflection, as required by the assignment.

---

## Planning

- Purpose: Portfolio / resume combination site to showcase projects, experience, and provide contact options for IT Project Management roles.
- Content: Homepage intro, About Me biography, Resume (PDF embed), Projects (descriptions and screenshots), Contact (contact form + links). The resume PDF `Stedman_Collin_Resume.pdf` is included in the repo root and embedded on the resume page.
- Design: Color palette using teal/sea-blue accent (#0b6e7f), rounded cards, responsive two-column intro and bio sections, system font stack for fast loads, and SVG placeholders for images. Aim for good contrast and simple, professional layout.
- AI Setup: GitHub Copilot or Cursor enabled in the IDE; logged prompts and AI outputs below. I used AI to scaffold HTML/CSS and form validation but reviewed and modified all outputs.

## Prompt 1
Prompt:
"Generate a responsive, accessible HTML contact form with first name, last name, email, password and confirm password fields. Use semantic HTML, labels connected to inputs, HTML5 validation attributes (required, minlength, pattern), and include JavaScript to verify password match before redirecting to a thank-you page. Provide accessible error messages."

AI Output (summary):
- Provided a complete HTML form markup using labels and inputs.
- Added an email pattern, minlength for password, and a JS snippet to check password match and show messages, redirecting to a thank-you page.

Decision: Accepted with modifications.
Notes: I used the suggested structure but changed styling and adjusted the email pattern to a simple, robust regex; also used `novalidate` on the form and `reportValidity()` to ensure consistent messages across browsers.

---

## Prompt 2
Prompt:
"Create a simple, modern CSS stylesheet for a small personal site. Include a header with navigation, responsive grid for an intro section with an image and text, card styles for highlights, and accessible color contrast."

AI Output (summary):
- Returned a CSS file with variables for colors, layout rules for header/nav, grid layout for intro, card styles, and responsive breakpoints.

Decision: Modified.
Notes: I accepted the overall structure but tuned colors and spacing and simplified shadows to match my personal taste and ensure good contrast on test devices.

---

## Prompt 3
Prompt:
"Write a 150-word reflection about using AI tools (Copilot/Cursor) in a small web project: where AI helped, where it made mistakes, and how you balanced its suggestions with your own decisions."

AI Output (summary):
- A 150-word reflection draft describing time savings, common AI mistakes (overly verbose code, incorrect assumptions), and the importance of review and testing.

Decision: Accepted with small edits.
Notes: I edited a few sentences to include specific examples from this assignment (form validation, CSS tuning) and to ensure the reflection reads in the first person.

---

## Reflection (150 words)
Using AI tools saved time on repetitive scaffolding and suggested accessible patterns I might have otherwise omitted, such as label associations and ARIA live regions for error messages. Copilot/Cursor helped me quickly generate a working contact form and a CSS starting point, so I could focus on tailoring content and design. However, AI outputs required critical review — I encountered suggestions with overly complex regexes, minor accessibility oversights, and default styles that didn't match my visual goals. To balance assistance and ownership, I accepted useful snippets, modified styles and validation logic, and rejected parts that assumed server-side behavior (like posting to endpoints that don't exist). I tested and simplified the JS and CSS to ensure clarity and responsiveness. Overall, AI accelerated the prototype phase but the final quality relied on manual reviews, testing across viewports, and deliberate design decisions.
