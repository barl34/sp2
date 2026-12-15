# SP2 – Trivia quiz (4IZ268)

Single page app in plain JavaScript. Open Trivia DB API (GET, AJAX),
jQuery + Chart.js, state in localStorage, navigation via URL hash.

## Structure
- Project files: index.html, css/, js/, img/. The study/ folder is my
  personal notes and is not part of the submission.
## Hard rules (grading checklist)
- All code, variable names and comments in English.
- No inline CSS or JS. No $(document).ready.
- No alert(); show errors in the page.
- No globals: everything lives in one namespace object (const App = {}).
- Use async/await for async code, never leave callbacks nested.
- Show a spinner while loading data from the API.
- Validate all user input (form attributes, trim).
- Never update the DOM in a loop: build the HTML, then insert once.
- Select each DOM element once and reuse it.
- Semantic HTML tags, valid HTML, consistent formatting,
  consistent quotes, template literals instead of concatenation.
- Never use innerHTML with raw API data.

## How to work with me
- I am a student and must defend this code orally. Work in small steps.
- After each change, explain in plain language what the code does and why.
- Ask before adding any library or file not mentioned above.
- Do not run git commit or git push. I do that myself.

## Study notes (required after every code change)
After every change to a code file, update study/VYSVETLENI.md.
Write it in Czech, for a complete beginner.
- One section per file. For each function or block: one sentence about
  its purpose, then a line-by-line walkthrough (code line -> what it
  does and why). Group trivial lines such as closing tags or braces.
- Explain every keyword, method and syntax the first time it appears
  (const, async/await, fetch, arrow function, template literal,
  addEventListener, ...) and keep a glossary section with a tiny example.
- Section "Jak to funguje dohromady": step-by-step flow of the app,
  e.g. user clicks Start -> validation -> fetch -> render -> localStorage.
- Section "Otázky k obhajobě": likely teacher questions about the code,
  with short answers.
- Keep the file in sync: delete explanations of removed code.
  Never describe code that does not exist.
  
## Quiz mode
When I write "zkoušej", ask me 5 questions about the code we just
wrote, one at a time, in Czech. Do not reveal answers. Grade each
answer and explain what I missed.