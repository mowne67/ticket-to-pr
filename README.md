# ticket-to-pr

An agent skill that takes a ticket from the ask to a verified, reviewed PR draft.

You type `/ticket-to-pr ABC-123`. The agent then works through five steps.

1. **Understand the ask.** It reads the ticket, the linked chat threads and the code. It shows you the current path beside the intended path, with numbered acceptance criteria, and waits for your approval.
2. **Build at the root.** It changes the module that owns the rule, so every caller gets the fix. Each criterion goes red, then green.
3. **Prove it.** It collects before and after evidence for every criterion.
4. **Review.** It runs a graded code review and fixes every Critical and Important issue, two rounds at most.
5. **Hand off.** It drafts the PR body and reports what is verified and what is still open.

It pushes, opens the PR or merges only when you ask for that.

## Requirements

- An agent that reads skills, such as Claude Code.
- [mattpocock/skills](https://github.com/mattpocock/skills) for `tdd`, `diagnosing-bugs`, `codebase-design` and `pr`.
- [obra/superpowers](https://github.com/obra/superpowers) for `requesting-code-review`.

Connectors for your ticket tracker, chat and product analytics are optional, and so is a browser tool for UI screenshots. The skill works from whatever is connected and names what is missing.

## Install

As a Claude Code plugin. This also installs the two required plugins.

```bash
claude plugin marketplace add mowne67/ticket-to-pr
claude plugin install ticket-to-pr@ticket-to-pr
```

If the install warns that a dependency was not installed, add the official marketplace and run the install again:

```bash
claude plugin marketplace add anthropics/claude-plugins-official
claude plugin install ticket-to-pr@ticket-to-pr
```

With the skills installer, for any agent. This route installs only this skill, so add the two required repos as well:

```bash
npx skills@latest add mowne67/ticket-to-pr
npx skills@latest add mattpocock/skills
npx skills@latest add obra/superpowers
```

## Use

```
/ticket-to-pr ABC-123
/ticket-to-pr ABC-123 <chat thread URL>
```

Installed as a plugin, the command is `/ticket-to-pr:ticket-to-pr`.

To stop early, name the endpoint. For example, `/ticket-to-pr ABC-123 plan only` stops after step 1.

## Credits

The structure follows Matt Pocock's skills. The build and PR steps call his skills, and the review step calls superpowers.

## License

MIT
