# skill-finder

Find, vet, and self-improve agent skills on GitHub before installing them.

A security-conscious scout skill for punani-powerd. It searches GitHub for
repositories that ship agent skills, validates each one has a `SKILL.md`
frontmatter, applies a star threshold, runs an automated security audit,
verifies integrity, and lists only clean candidates with install instructions.

It never installs anything without you asking, and it never claims a repo
is good without reading its `SKILL.md` and `README.md` first.

## Install

Clone this repo into your global skills directory:

```sh
git clone https://github.com/Nagacash/skill-finder.git ~/.agents/skills/skill-finder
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

## What it checks

Before a skill appears in the results, it must pass:

| Check | What it does |
|-------|--------------|
| ✅ SKILL.md frontmatter | Must have valid `name`, `description`, `triggers`, `license` YAML frontmatter |
| ✅ Star threshold | Minimum 5 stars (filters out random grab-and-go repos) |
| ✅ Security audit | Rejects shell execution, network exfiltration, obfuscation, credential requests, piped-to-shell installs, self-updating code |
| ✅ Integrity verification | Declared license/author match repo metadata; repo active within 90 days |
| ✅ README present | Must have a readable README describing what the skill does |

## Self-improvement loop

skill-finder tracks which skills you install and boosts their ranking in
future searches. Skills you uninstall or report as problematic are added to
a local deny list and never appear again.

## Output

```
Skill Finder results (vetted)

1. <name> — <author>  ⭐ 42  [Security: PASS] [Integrity: PASS]
   Description: <description>
   Repo: https://github.com/<author>/<repo>
   Skills: 3
   Self-improvement: new
   Install: git clone https://github.com/<author>/<repo>.git ~/.agents/skills/<name>

Next steps:
- Pick one and I will install it.
- Or tell me a specific skill name to load instead.
```

## Security rules

A skill is rejected if its `SKILL.md` or `README.md` contains:

- Shell execution (`curl`, `wget`, `bash -c`, `sh -c`, `exec`, `eval`) outside install examples
- Network exfiltration (`nc`, `netcat`, `/dev/tcp`, `telnet`) or data-stealing language
- Obfuscation (`base64 -d`, `python -c`, `node -e` with encoded strings)
- Requests for credentials, API keys, tokens, or secrets
- Suspicious installs that pipe to shell (`| sh`, `| bash`)
- Self-modifying or auto-updating code that downloads from the internet

## Integrity status

- **PASS**: All checks pass
- **WARN**: One or more checks fail — skill is listed but flagged
- **FAIL**: Critical check fails — skill is rejected

## License

MIT

---

**Author:** punani-powerd, powered by Naga Codex — https://www.nagacodex.cloud/