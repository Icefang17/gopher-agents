# gopher-agents

My agent rules, skills and tools, version-controlled, with one program that puts them on a machine.

`gopher` reads `config.json` and brings the machine to it: it installs what is missing, updates what is stale and leaves alone what is already right.
It never replaces something another owner put there, so it can sit beside an employer's setup.

## Set up a machine

```sh
git clone git@github.com:<you>/gopher-agents.git && cd gopher-agents
cp config.example.json config.json   # then set "mode" and the paths
./gopher install --check             # what would change
./gopher install
```

It needs `bash`, `git` and `python3`.
An agent can do this for you: point it at this repo and it reads `AGENTS.md`.

## Commands

| Command | What it does |
| --- | --- |
| `gopher` | This machine's state against the config: what is pending, what is wrong and its fix. |
| `gopher install [--check] [--force]` | Makes the pending changes. `--check` only lists them. |
| `gopher update [--check] [--force]` | Pulls the newest repo, installs, then runs each tool's update command. |
| `gopher skills` | Every skill with its state here: `linked`, `yielded`, `skipped` or `missing`. |

Output is [TOON](https://toonformat.dev), written for agents and readable by people.
Exit 0 is success, 1 a problem that names its fix, 2 a usage error.

## Where the rules are read: `mode`

| `mode` | For | Rules | Skills |
| --- | --- | --- | --- |
| `base` | A personal machine | gopher renders `agents/*.md` into `rules.file` and links each harness file in `rules.links` to it, so these are the machine's fundamental instructions. | gopher links each skill into every dir in `skills.dirs`. |
| `kit` | A machine that runs kit-core, such as an employer's | gopher registers this repo as the last kit in `~/.config/kit/machine.toml`, so kit-core renders these rules after every other kit's. | kit-core links them, from gopher's clone at `$WORKSPACE/kits/<kit.name>`. |

In both modes a skill name that someone else already holds is **yielded**: gopher leaves that entry as it is.
In kit mode it does this by leaving the skill out of its clone's checkout, so kit-core never sees a second copy to shadow the first with.
Remove the other entry and run `gopher install` to take a skill over.

## config.json

`config.json` describes one machine and is not committed.
`config.example.json` holds every key:

| Key | Default | Meaning |
| --- | --- | --- |
| `mode` | required | `base` or `kit`, as above. |
| `rules.file` | `~/AGENTS.md` | Base mode: the instruction file gopher renders. |
| `rules.links` | none | Base mode: harness instruction files to link to `rules.file`. |
| `rules.skip` | none | File names in `agents/` to leave out on this machine, such as rules an employer's kit already carries. |
| `skills.dirs` | `~/.agents/skills` | Base mode: dirs each skill is linked into. |
| `skills.skip` | none | Skill names to leave out on this machine. |
| `kit.name` | `gopher` | Kit mode: the kit's name in the machine file. |
| `kit.url` | required in kit mode | Kit mode: the git url kit-core clones this repo from. |
| `bin` | none | Where to link `gopher` itself, such as `~/.local/bin/gopher`. |
| `tools` | none | Tools to keep installed: `name`, `check` (the command that must be on PATH), `install` and an optional `update` shell command. |

An unknown key is an error, so a typo never passes silently.

## What it will not overwrite

- An instruction file or link gopher did not write, or one edited since: it is reported, and `--force` replaces it and keeps the old one as `<file>.gopher-bak`.
- A skill entry that is not gopher's own.

## Layout

- `gopher`: the program.
- `agents/*.md`: the rules, rendered in name order.
- `skills/<name>/SKILL.md`: the skills.
- `tests/run`: runs both modes against a throwaway home.

`skills/` holds copies from [mattpocock/skills](https://github.com/mattpocock/skills) under `skills/LICENSE.mattpocock`.
