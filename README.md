# skill-finder

Find the best new agent skills on GitHub so they can be installed and used.

A scout skill for punani-powerd. It searches GitHub for repositories that ship
agent skills, validates each one has a `SKILL.md` frontmatter, ranks them by
recency, activity, and skill count, and lists them with install instructions.

It never installs anything without you asking, and it never claims a repo is
good without reading its README and `SKILL.md` first.

## Install

Clone this repo into your global skills directory:

```sh
git clone https://github.com/<your-username>/skill-finder.git ~/.agents/skills/skill-finder
```

Then load it:

```
/skill-finder
```

Or add a route so the router picks it up automatically:

```
when: the user wants to find new skills on GitHub -> skill-finder
```

Put that route in `~/.config/punani-powerd/routes.md` or `.punani/routes.md`
in your project.

## What it does

1. Searches GitHub for repositories that ship agent skills.
2. Checks each candidate for a `SKILL.md` with valid frontmatter.
3. Ranks candidates by recency, activity, and skill count.
4. Lists the best ones with name, author, description, repo URL, and install path.
5. Gives a one-line install command for each.

## Output

```
Skill Finder results

1. <name> — <author>
   Description: <description>
   Repo: <url>
   Skills: <count>
   Install: git clone <url> ~/.agents/skills/<name>

Next steps:
- Pick one and I will install it.
- Or tell me a specific skill name to load instead.
```

## License

MIT