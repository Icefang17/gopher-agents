---
name: gopher-agents
description: Install, update or inspect the user's personal agent setup (rules, skills, tools) with the gopher CLI. Use when setting up a new machine from the gopher-agents repo, when the user's rules or skills look missing or stale, when adding or changing a skill or rule of theirs, or when asked what gopher or gopher-agents is.
---

# gopher-agents

`gopher` brings one machine to what the repo's `config.json` describes.
Run it bare first: it prints the machine's mode, what is pending and what is wrong, each problem with its fix.
When `gopher` is not on PATH, run `./gopher` from a clone of the gopher-agents repo.

- `gopher install --check` lists what would change and changes nothing.
- `gopher install` makes the changes; it is safe to repeat.
- `gopher update` pulls the newest repo, installs, and runs each tool's update command.
- `gopher skills` lists every skill and draft with its state here.
- `gopher draft <name>` starts a skill in `drafts/`, which git ignores, and links it on this machine.
- `gopher ship <name>` reports whether a draft is ready; `--yes` moves it to `skills/`.
- `gopher <command> --help` has the flags.

## Modes

`"mode": "base"` is for a personal machine: gopher renders `agents/*.md` into the instruction file and links skills itself.
`"mode": "kit"` is for a machine that runs kit-core, such as an employer's: gopher registers as the last kit, so its rules are read after the others.

## What it will not do

- Replace an instruction file or link it did not write: it reports the file, and only `--force` replaces it, keeping the old one as `<file>.gopher-bak`.
  Ask the user before using `--force`.
- Take a skill name another owner holds: that skill shows as `yielded`.
  The user removes the other entry to take it over.

## Developing a skill

Write a new skill in `drafts/<name>/SKILL.md`, started with `gopher draft <name>`: it is linked here and never pushed.
When it is done, run `gopher ship <name>`, then ask the user whether it is ready for every workstation.
Pass `--yes` only after they say yes, then run the commit and push command `ship` prints.

## Changing the setup

Edit rules in `agents/*.md` and shipped skills in `skills/<name>/SKILL.md` in the repo, commit and push, then run `gopher update` on each machine.
Never edit the rendered instruction file or a linked skill in place.
`config.json` belongs to one machine and is not committed; `config.example.json` shows every key.
