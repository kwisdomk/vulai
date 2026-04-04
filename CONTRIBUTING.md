# Contributing to Vulai

Mambo ni vulai — it's happening live, and you're invited.

Vulai is an open-source prompt framework. Contributions don't require code — if you've run the prompt and it worked (or didn't), that's already valuable signal.

## Ways to Contribute

### 1. Add a Before/After Example
The most useful contribution. Run the Vulai prompt on your own profile, document the before and after, and submit it as a new file in the `examples/` folder.

Format: `examples/your-role-your-country.md`
Example: `examples/data-analyst-nigeria.md`

### 2. Improve the Prompt
Found a phase that produces weak output? Open an issue describing:
- Which phase failed
- What LLM you used (ChatGPT, Claude, Gemini)
- What the output looked like vs. what you expected

### 3. Add a Role-Specific Variant
The core prompt is generalist. If you've adapted it for a specific role (e.g., fresh graduate, designer, sales), submit it as a new file in `prompts/`.

Format: `prompts/variant-name.md`
Example: `prompts/fresh-graduate-edition.md`

### 4. Fix the README
Typos, unclear phrasing, broken links — PRs welcome, no issue needed.

## Ground Rules

- No fluff in contributions either. Keep it honest and specific.
- If submitting an example, anonymize any personal data you're not comfortable sharing publicly.
- One PR per contribution type — don't bundle a prompt fix with an example.

## First Time on GitHub?

No problem. You can contribute by opening an **Issue** and pasting your before/after directly into the text box. We'll format and add it for you.

---

Built by [@kwisdomk](https://github.com/kwisdomk). PRs reviewed within 72 hours.
