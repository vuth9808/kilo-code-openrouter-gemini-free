# Contributing to this repo
 
Thanks for your interest! This repo is a **living guide** — its value depends on staying accurate as reality changes (free models, rate limits, and configuration steps can all shift at any time). Any contribution that keeps the information correct is valuable, even small fixes.
 
## Kinds of contributions welcome
 
- 🔄 **Model updates**: a free model gets removed, renamed, has its rate limit changed, or a new free model shows up.
- 🐛 **Bug fixes**: a wrong step, a command that doesn't run, a broken link.
- 📖 **New troubleshooting entries**: you hit an error that isn't in the table — add it.
- 🖼️ **Updated screenshots**: when the Kilo Code / Google AI Studio / OpenRouter UI changes.
- ✍️ **Content improvements**: clearer wording, more examples, translations.
## Before you submit a PR
 
1. **Verify against the official source** before editing — don't rely on memory or guesswork. For model/rate-limit changes, link your source in the PR description.
2. If you edit the model table, **update the "Last verified" date** at the top to the date you checked.
3. Don't add claims like "free forever" — keep the free model / free tier / rate limit distinction clear, consistent with the "Limitations" section in the README.
4. Keep the README concise and on-topic — avoid duplicate content or anything unrelated to setup.
## How to submit a contribution
 
```bash
# 1. Fork the repo, then clone it locally
git clone https://github.com/<your-username>/kilo-code-free-ai-coding.git
cd kilo-code-free-ai-coding
 
# 2. Create a new branch with a descriptive name
git checkout -b update/gemini-rate-limit
 
# 3. Make your changes, then commit
git add README.md
git commit -m "docs: update Gemini free tier rate limit (verified 2026-09)"
 
# 4. Push and open a Pull Request
git push origin update/gemini-rate-limit
```
 
## Commit message convention
 
Use a short prefix to keep the history easy to scan:
 
- `docs:` — guide/content changes
- `fix:` — bug fixes (broken links, wrong steps, wrong commands)
- `models:` — model table / rate limit updates
- `chore:` — housekeeping (gitignore, license, etc.)
Example: `models: remove Gemini Flash-Lite, no longer free as of 2026-09`
 
## Code of conduct
 
Be respectful and constructive — no spam or unrelated promotion in issues/PRs. Technical disagreements are normal; work them out based on concrete sources.
