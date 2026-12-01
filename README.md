<p align="center">
  <img src="logo.svg" width="160" alt="RA Research Assistant Logo" />
</p>

# RA – Research Assistant

A minimal, free, open-source research dashboard that runs entirely in your browser. Dump your raw thoughts, turn them into research-ready briefs with a free AI model, find papers, log experiments, and track your progress, all in one file with no backend, no account, and no cost.

![License: MIT](https://img.shields.io/badge/license-MIT-blue) ![FOSS](https://img.shields.io/badge/FOSS-yes-green) ![No backend](https://img.shields.io/badge/backend-none-lightgrey)

> Built as a personal tool for a final-year research project on small language models (SLMs), and shared in case it helps you too.

<!-- Add a screenshot here: ![RA screenshot](screenshot.png) -->

## Features

**Brain Dump**
- Capture quick thoughts and tag them by topic (for example `distillation` or `evaluation`).
- Select thoughts, or filter by tag, and click **Make research-ready** to get a plain-text brief: core idea, research questions, hypotheses, key concepts, search keywords, suggested methods, and next steps.
- A **research context** field in settings tells the AI what your project is about, so its output stays relevant.

**Papers**
- Search for popular papers ranked by citation count, or sort by newest. Powered by [OpenAlex](https://openalex.org) (free, no key). An arXiv option is included for the latest preprints.
- Every result links to Google Scholar.
- Save papers to a reading list with a status (to read, reading, done) and your own notes.
- Export your reading list as BibTeX.

**Subjects**
- Add subjects and topics, tick them off, and see progress per subject and overall.

**Fact check**
- Paste a claim and get a quick first-pass verdict from your own free model, or open a Google Scholar search for it.
- The model has no web access, so treat this as a first pass and verify anything important.

**Experiments**
- Log each experiment with its model, dataset, setup, result, and what to try next.

## Free AI providers

RA only talks to providers that offer a free tier, and the URLs are locked in the code so it can't call a paid service by accident.

| Provider | Notes |
|---|---|
| Groq | Free API key at console.groq.com |
| Google Gemini | Free key from Google AI Studio (don't link a billing account) |
| OpenRouter | Free models only (model names must end in `:free`) |
| Cerebras | Free tier at cloud.cerebras.ai |
| Mistral | Free tier at console.mistral.ai |
| Ollama | Runs locally, no key needed |

Free tier limits and terms change, so check each provider's pricing page. Never add a payment card to these accounts if you want to stay free.

## Quick start

1. Download `index.html` (or clone the repo).
2. Open it in your browser, or host it for free (see below).
3. Go to the **⚙** tab, choose a provider, paste your free API key, and press **Test connection**.
4. Fill in the **Research context** box and press **Save**.

That's it. There is nothing to install or build.

## Hosting for free

Because RA is a single static file, any static host works:

- **Cloudflare Pages:** unlimited bandwidth on the free plan, with Direct Upload.
- **GitHub Pages:** push the repo and enable Pages in the settings.
- **Netlify or Vercel:** drag in the folder, or connect the repo.

Your data is tied to the exact web address you open the app from. Export your data before moving to a new URL.

## Privacy and your data

- All your data (thoughts, notes, reading list, subjects, experiments) is stored in your browser's `localStorage`. There is no server and no account.
- Your API keys are stored the same way, in your browser only.
- AI requests go directly from your browser to the provider you picked. Paper searches go to OpenAlex or arXiv. Nothing goes through a server of mine.
- Use **Export data** and **Import data** in ⚙ to back up or move your data. Exports do not include your API keys.
- Clearing your browser data will erase everything, so export regularly.

## Tech stack

- HTML, CSS, and vanilla JavaScript in a single file. No framework, no build step.
- `localStorage` for persistence.
- OpenAI-compatible Chat Completions API for the AI features.
- OpenAlex API and arXiv API for paper search.

## Known limitations

- Data lives in one browser and does not sync across devices.
- Paper search finds papers but does not show abstracts or PDFs.
- Output quality depends on the free model you choose. Larger models give better research questions.
- If a provider or API blocks requests from web pages (CORS), that feature may fail in the browser.
- No PDF handling yet.

## Roadmap

- Optional Supabase sync across devices
- Mobile-friendly layout
- Abstracts in paper results
- Tagging papers and experiments

Contributions, issues, and ideas are welcome.

## A note from the maintainer

RA is built and maintained by one developer, who is also a student. I read every issue and pull request, but replies can take a while, sometimes days or longer during exams and project deadlines. Thank you for your patience, and please don't take a slow reply as a lack of interest. Clear bug reports and small, focused pull requests are the easiest to review and will get answered fastest.

## License

MIT. See the [LICENSE](LICENSE) file.

## Author

Built by Om Parhad.

## FAQ

**Is RA really free?**
Yes. The app is free and open source; it runs on a free hosting plan, and it only works with AI providers that have a free tier. Check each provider's pricing page, since free tiers can change, and never add a payment card to those accounts.

**Do I need to sign up for anything?**
Not for RA. You only need a free API key from one AI provider to use the AI features. Paper search and Google Scholar links need no account. Ollama needs no key at all if you run it on your own computer.

**Where is my data stored? Is it private?**
In your browser's `localStorage`, on your own device. There is no server and no account. AI requests go straight from your browser to the provider you chose, so the text you send to the AI is handled under that provider's terms.

**My thoughts and notes disappeared. What happened?**
Browser data is tied to the exact web address and browser you used. Clearing site data, switching browsers, using a private window, or moving to a new URL will start you with an empty app. Use **Export data** in the settings tab regularly, and **Import data** to restore.

**Which AI provider should I start with?**
Any of the listed providers works. Groq and Google Gemini are easy starting points with free keys. If you want everything local and offline-friendly, use Ollama. Larger models usually write better research questions than small ones.

**I get "Failed to fetch". What should I do?**
This message means the request never completed. Check that you opened the file from your computer or a hosted URL (not inside a preview that blocks outside requests), that the provider is selected and the key is correct, and that no ad blocker, VPN, or network filter is blocking the request. Press F12 and look at the Console tab for a more specific error, and try **Test connection** in settings.

**Can I add a different provider or a paid model?**
Not in the default build. The provider URLs are locked on purpose so the app can't call a paid service by accident. If you want something different, you are welcome to fork the project and change the list in the code.

**Does the Fact check tab search the internet?**
No. Quick check asks your chosen AI model, which has no web access, so it is only a first pass and can be wrong, especially for recent releases. Use the Google Scholar button or the original paper to confirm anything important.

**Can the AI make mistakes?**
Yes. The research brief is a starting point to help you think, not a source of truth. Small free models in particular can produce shallow or incorrect suggestions. Always check claims and citations yourself and talk to your supervisor.

**Does RA read or summarize PDFs?**
Not yet. It finds papers and keeps a reading list with notes, but you read the papers themselves elsewhere. A reference manager such as Zotero works well alongside it.

**Does it work offline?**
The page itself loads from a local file, and your saved data is available. AI features and paper search need an internet connection, except Ollama, which runs locally.

**Does it sync across my devices?**
Not yet. Each browser keeps its own data. Use export and import to move it, or watch the roadmap for optional sync.

**Is RA only for small language model research?**
No. It was built for an SLM project, but the research context field lets you describe any topic, and the tools work for any field.

**Can I host my own copy?**
Yes. It is a single static file, so any free static host works. See the "Hosting for free" section above.

**How can I contribute, and how quickly will I get a reply?**
Read [CONTRIBUTING.md](CONTRIBUTING.md). RA is maintained by a single student developer, so replies can take a few days or longer, but every issue and pull request is read.
