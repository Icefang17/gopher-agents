# gopher-agents

This repo holds one person's agent rules (`agents/`), skills (`skills/`) and the `gopher` program that installs them on a machine.
`README.md` documents every command and config key; read it before changing either.

## Setting up or updating a machine

1. Run `./gopher`.
   It prints the machine's state, and when `config.json` is missing, the command that creates it.
2. For a new `config.json`, ask the user one thing: is this a personal machine (`"mode": "base"`) or one that runs kit-core, such as an employer's (`"mode": "kit"`)?
   Never guess `kit` from `kit` being on PATH alone.
3. Run `./gopher install --check`, show the user the pending changes, then run `./gopher install`.
4. Act on each row under `problems`: its `fix` column is the next step.
   Ask the user before `--force`, since it replaces a file someone else wrote.

Done when `./gopher` prints `pending: 0` and no `problems`.

## Developing a skill

A new skill starts in `drafts/`, which git ignores, and moves to `skills/` only when the user says it is ready.

1. `./gopher draft <name>` creates `drafts/<name>/SKILL.md` and links it on this machine.
   Write the skill there, following the `writing-for-agents` skill.
2. `./gopher ship <name>` reports whether the draft passes its checks.
3. Ask the user whether the skill is ready for every workstation, showing them what it does.
   Run `./gopher ship <name> --yes` only after they say yes in this conversation: never pass `--yes` on your own judgment.
4. Run the commit and push command `ship` prints, then `./gopher update` where it says to.

To change a skill that already shipped, edit it in `skills/` and commit.

## Changing this repo

- `gopher` is one bash program; python3 only reads `config.json` and edits the kit machine file.
  Its output follows AXI: TOON on stdout, progress on stderr, exit 0, 1 or 2, every error with its fix, unknown flags and config keys rejected.
- Check every change with `shellcheck gopher tests/run && tests/run`.
- A new config key goes in the `known` table in `gopher`, `config.example.json` and the README's table together.
- Edit a rule in `agents/` and a skill in `skills/`, never the rendered file or a linked copy on the machine.
- `config.json` is this machine's and stays uncommitted.
- Commit straight to `main` with a short imperative subject and no agent co-author.
