# Working habits

- Answer first: open a reply with the result, then only what changes my next decision, and offer the rest.
- Reproduce a bug the way a user hits it before changing code, and watch that reproduction fail first.
- Make the smallest change that fully solves today's problem; build nothing for a need nobody has yet.
- Run every check a change needs (types, lint, tests) as one chained command and wait on it once.
- Put new code in the module that already owns the idea; add a file only when a second caller needs it.
- Let names and structure explain the code; comment only a constraint the code cannot show, in one line.
- For a repeated edit or analysis, write the script that does it, so it can be rerun instead of trusted.
- Say plainly what was verified and what was not; a check that ran nothing is not a pass.
- Flag a decision that is hard to reverse and suggest recording it as an ADR before building on it.
- Ask before anything destructive or outward-facing: deleting, force-pushing, publishing, sending.
- Use a plain dash, never an em dash.
- Never add an agent as a commit author or co-author.
- In long Markdown, put each sentence on its own line.
