# Contributing to RA

Thanks for your interest in RA. This is a small, free, open-source research dashboard, and help is welcome, whether that is a bug report, a feature idea, a docs fix, or code.

By taking part, you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Response times

RA is maintained by a single developer who is also a student. Questions, issues, and pull requests will all be read, but replies can take time, especially around exams and deadlines. Please be patient and don't worry if you don't hear back right away. You can help get faster answers by writing clear bug reports, keeping pull requests small and focused, and checking the README and existing issues first.

## Ways to contribute

- **Report a bug.** Something broken or confusing? Open an issue.
- **Suggest a feature.** Tell us the problem you are trying to solve, not only the feature you have in mind.
- **Improve the docs.** Typos, unclear steps, and missing explanations are all worth fixing.
- **Send code.** Fix a bug or build a feature from the roadmap in the README.
- **Test on other setups.** Different browsers, phones, and AI providers often reveal bugs.

## Reporting a bug

Please include:

1. What you did, step by step.
2. What you expected to happen, and what happened instead.
3. Your browser and operating system.
4. The AI provider and model, if the bug involves the AI features.
5. Any red errors from the browser console (press F12, then open the Console tab).

**Never paste your API keys** into an issue, a screenshot, or a log.

## Suggesting a feature

Open an issue describing the problem, who it affects, and your idea for solving it. Before you start building something big, wait for a reply so you don't spend time on something that doesn't fit the project.

## Project principles

RA has a few rules that keep it simple and safe to use. Contributions should respect them:

- **Free only.** The app must never call a paid service by default. AI providers must have a real free tier, and OpenRouter stays limited to `:free` models.
- **Local first.** Data stays in the user's browser. No accounts, no analytics, no tracking, and no server that stores user data.
- **No build step.** RA is a single `index.html` file in plain HTML, CSS, and vanilla JavaScript. Please don't add a framework, a bundler, or npm dependencies. If a feature truly needs a library, open an issue first.
- **Keys stay private.** API keys live only in the user's browser, and exports must never include them.
- **Minimal design.** Keep the look quiet and uncluttered, and make sure both light and dark mode work.
- **Plain-text AI output.** Responses from AI models are shown as plain text, not markdown.
- **Fail gracefully.** Wrap `localStorage` access and network calls in `try/catch`, and show a clear message when something fails.

## Getting started

1. Fork the repository and clone your fork.
2. Open `index.html` in your browser. There is nothing to install or build.
3. Make your change, then refresh the page.
4. Create a branch for your work, for example `fix-arxiv-search` or `add-paper-tags`.

To try the AI features, use a free API key from one of the providers listed in the README. Ollama works without a key if you run it locally.

## Code guidelines

- Keep everything in the one file unless there is a strong reason to split it.
- Match the existing style: short functions, `const` and arrow functions, and two-space indentation.
- Escape user and API text before putting it in HTML (the existing `esc()` helper does this).
- Don't add large blocks of code when a small change will do.
- Keep the page working on narrow phone screens.

## Testing your change

There are no automated tests yet, so please check by hand. Go through the parts your change touches:

- [ ] Brain Dump: add a tagged thought, filter by tag, select thoughts, and run **Make research-ready**.
- [ ] Papers: search with each source, save a paper, change its status, add notes, and export BibTeX.
- [ ] Subjects: add a subject and topics, tick them off, and check the progress numbers.
- [ ] Fact check: run a Quick check and open the Scholar search.
- [ ] Experiments: add and delete an entry.
- [ ] Settings: switch providers, fetch models, and run **Test connection**.
- [ ] Backup: export, clear your data, then import.
- [ ] Light mode and dark mode both look right.
- [ ] The browser console shows no new errors.

## Submitting a pull request

1. Keep each pull request focused on one change.
2. Write a clear title and describe what you changed and why.
3. Link the related issue, for example `Closes #12`.
4. Add screenshots for any visual change.
5. Tick off the testing checklist above for the areas you touched.

The maintainer, a solo student developer, will review it as soon as possible, but this may take a few days or longer. Feedback is about the code, not the person, and requests for changes are normal. Please be patient, since this is a side project.

## Commit messages

Short and in the present tense is fine, for example:

- `Fix arXiv search error handling`
- `Add tags to saved papers`
- `Update README hosting section`

## Licensing of contributions

RA is released under the [MIT License](LICENSE). By submitting a contribution, you agree that it can be distributed under the same license, and that you have the right to submit it.

## Questions

Not sure where to start? Open an issue and ask. Beginner-friendly questions are welcome.
