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

An agent that reads skills, such as Claude Code. Nothing else needs installing. The reference the steps rely on ships inside the skill folder.

Connectors for your ticket tracker, chat and product analytics are optional, and so is a browser tool for UI screenshots. The skill works from whatever is connected and names what is missing.

## Install

With the skills installer, for any agent:

```bash
npx skills@latest add mowne67/ticket-to-pr
```

As a Claude Code plugin:

```bash
claude plugin marketplace add mowne67/ticket-to-pr
claude plugin install ticket-to-pr@ticket-to-pr
```

Or copy the whole `skills/ticket-to-pr/` folder into `~/.claude/skills/`.

## Use

```
/ticket-to-pr ABC-123
/ticket-to-pr ABC-123 <chat thread URL>
```

Installed as a plugin, the command is `/ticket-to-pr:ticket-to-pr`.

To stop early, name the endpoint. For example, `/ticket-to-pr ABC-123 plan only` stops after step 1.

## Credits

The structure follows Matt Pocock's skills, and most of the reference inside `skills/ticket-to-pr/vendor/` is his work.

- The bug diagnosis loop, the TDD rules, the module design vocabulary and the PR body template are copied from [mattpocock/skills](https://github.com/mattpocock/skills).
- The reviewer prompt, with its Critical / Important / Minor grading, is copied from [obra/superpowers](https://github.com/obra/superpowers).
- The PR body's menu of visuals comes from Dex Horthy's `show-me` skill at [humanlayer/skills](https://github.com/humanlayer/skills), by way of Matt Pocock's `pr` skill.

[NOTICE.md](skills/ticket-to-pr/vendor/NOTICE.md) lists every copied file, its source commit, what was changed and its license.

## License

MIT for this repository's own files. The copied files in `skills/ticket-to-pr/vendor/` keep their original MIT licenses, reproduced in the notice file.
