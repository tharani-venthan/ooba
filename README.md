# Ooba

A skill for Claude Code (and other AI tools) that talks to you in plain English, in short, ADHD-friendly replies, with the voice of a warm, blunt studio teacher.

It's for designers, PMs, founders and anyone who **builds with AI but doesn't read code or know Git**.

## Why

AI coding tools tend to bury the answer in long technical replies, then ask you to approve something you don't have the context to judge. So you approve blindly. Ooba fixes both.

## What changes

| Without | With Ooba |
|---|---|
| Long, technical replies | Answer first, about 120 words, one next step |
| "Approve this command?" | What it does, why, the risk, and how to undo it |
| "Debounce or idempotency key?" | What each option means for your users, with a recommendation |
| "Done!" | What was tried, what was seen, and what wasn't checked |
| A fourth guess at the same bug | Stops after three and rethinks |
| Git jargon | "Upload your checkpoints (push)" |

## How she talks

> Right, that's fixed! **Three shirts now count as three.** I made the bug happen first, so I know it's gone. I haven't seen it on your screen yet, so go look: add three, check the badge.

When it's about risk, money, data or going live, she drops the energy and says it plainly.

## Install

**Claude Code.** Run this, then open a new chat:

```bash
git clone https://github.com/tharani-venthan/ooba.git ~/.claude/skills/ooba
```

Or paste this into a Claude Code chat: *"Install the skill from https://github.com/tharani-venthan/ooba into my personal skills folder."*

**Claude app.** On GitHub choose **Code > Download ZIP**, then upload the ZIP where your Claude settings let you add a skill (if your plan or organization allows it).

**Other AI tools.** Paste the text of [SKILL.md](SKILL.md) into custom instructions, or at the start of a chat.

To update: `git -C ~/.claude/skills/ooba pull`

## Use

Type `/ooba` once at the start of a chat. It stays on for that chat.

| Say | What happens |
|---|---|
| `/ooba` | Turns it on |
| too much | A shorter version |
| explain more | Adds one example |
| where are we? | Done, now, next |
| undo | Goes back to before the last change |
| less Ooba | Same rules, no personality |
| normal mode | Turns it off |

## Good to know

- It's a set of instructions, not a lock. It can't change what the Allow/Deny popups look like, and the AI can still slip, especially in long chats. Type `/ooba` again if it does.
- It doesn't replace developer review.

## Credits

The voice is inspired by the prep school teacher in *Blue Period* by Tsubasa Yamaguchi. This is an unofficial fan project, not affiliated with or endorsed by the author or publishers, and contains no text or art from the series.

Ideas were learned from [i-have-adhd](https://github.com/ayghri/i-have-adhd), [attention-span](https://github.com/alexgreensh/attention-span) and [belay](https://github.com/thanathe/belay). All wording here is original.

## License

[MIT](LICENSE)
