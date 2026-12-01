---
name: skill-finder
description: >
  Find, vet, and self-improve agent skills on GitHub before installing them.
  Use when the user wants new skills surfaced from GitHub and does
  not already have a specific skill in mind. Only lists skills that pass
  a star threshold, frontmatter validation, and an automated security audit.
license: MIT
metadata:
  author: "punani-powerd, powered by Naga Codex : https://www.nagacodex.cloud/"
  version: "3.0.0"
  domain: agent
  tier: "B"
triggers:
  - the user wants to find new skills on GitHub
  - the user says "skill finder"
  - the user wants skills discovered and installed
  - the user wants vetted, secure skills from GitHub
anti_triggers:
  - the user already knows exactly which skill to load
  - the task is to write code, not to discover skills
required_receipts:
  - read
  - bash
eval_case: |
  Search GitHub for repositories shipping agent skills, filter by star count,
  validate SKILL.md frontmatter schema, run an automated security audit,
  track installed skills for self-improvement, rank by stars and activity,
  and list clean candidates with name, author, description, star count,
  security score, integrity status, repo URL, and install command.
---

# Skill Finder v3

## Problem it fixes
The agent has a routing table of skills, but new skills appear on GitHub
all the time and there is no way to surface them safely. Without a finder,
the agent can only use skills it already knows about — and blindly installing
a random skill from GitHub is a supply-chain risk.

skill-finder v3 fixes this by adding automated security auditing,
frontmatter validation, integrity verification, and a self-improvement
loop that learns which skills users actually install.

## When to use
- The user wants to discover new agent skills from GitHub.
- The user asks for "skill finder" or "find skills."
- The user wants a shortlist of skills they can install, vetted for safety.

## The posture
A security-conscious scout with automated auditing and self-improvement.
It never installs anything without the user asking, never lists a skill
without reading its SKILL.md and README first, and rejects anything that
fails validation, star threshold, or security audit.

## The loop
1. **Search** GitHub for repositories containing SKILL.md files.
2. **Filter** by star threshold (minimum 5 stars; higher is better).
3. **Validate** each candidate's SKILL.md frontmatter schema
   (required fields: name, description, triggers, license).
4. **Audit** each candidate's SKILL.md and README against the security
   rejection patterns and integrity checks below.
5. **Verify integrity** — check that the skill's declared license and
   author match the repo metadata; flag mismatches.
6. **Rank** passing candidates by stars, recency, skill count, and
   self-improvement score (skills users have installed before rank higher).
7. **List** clean candidates with name, author, description, stars,
   security score, integrity status, repo URL, and install command.
8. **Learn** — record which skill the user installs and use it to adjust
   future ranking (self-improvement loop).

## The rules
- Never install a skill without the user asking.
- Never guess a repo's contents; read the SKILL.md and README files first.
- A skill without valid SKILL.md frontmatter does not count.
- A skill below the star threshold does not count.
- A skill that fails the security audit does not count.
- A skill with failed integrity verification is flagged, not hidden.
- Do not leave scratch files in the project.

## Security audit
Reject a skill if its SKILL.md or README contains any of these:

| Pattern | What it means |
|---------|---------------|
| `curl`, `wget`, `bash -c`, `sh -c`, `exec`, `eval` | Shell execution outside an install command example |
| `nc`, `netcat`, `/dev/tcp`, `telnet` | Network exfiltration or data-stealing language |
| `base64 -d`, `python -c`, `node -e` | Obfuscation with encoded strings |
| credential / API key / token / secret requests | Credential harvesting in the skill body |
| `| sh`, `| bash` | Suspicious install instructions piping to shell |
| auto-updating code that downloads from the internet | Self-modifying behaviour |

## Integrity verification
Verify each candidate's declared metadata against repo metadata:

| Check | What it verifies |
|-------|------------------|
| License match | Declared license in SKILL.md matches repo license |
| Author match | Declared author in SKILL.md matches repo owner |
| Repo active | Pushed within last 90 days |
| SKILL.md present | Valid SKILL.md frontmatter exists at root or skills/ |

- **PASS**: All checks pass
- **WARN**: One or more checks fail — skill is listed but flagged
- **FAIL**: Critical check fails (no SKILL.md, no license) — skill is rejected

## Self-improvement loop
Track installed skills in a local registry:

1. When the user installs a skill, record: repo URL, skill name, install date.
2. On future searches, boost ranking for skills with prior installs.
3. If a user uninstalls or reports a skill as problematic, lower its rank
   and add it to a local deny list.
4. The deny list persists across sessions; denied skills never appear in results.

## The output
```
Skill Finder results (vetted)

1. <name> — <author>  ⭐ <stars>  [Security: PASS] [Integrity: PASS]
   Description: <description>
   Repo: <url>
   Skills: <count>
   Self-improvement: <installed before / new>
   Install: git clone <url> ~/.agents/skills/<name>

<blank line between entries>

Next steps:
- Pick one and I will install it.
- Or tell me a specific skill name to load instead.
```

## Example result
```
Skill Finder results (vetted)

1. SkillOpt — microsoft  ⭐ 19,472  [Security: PASS] [Integrity: PASS]
   Description: SkillOpt is a text-space optimizer that trains reusable
   natural-language skills for frozen LLM agents through trajectory-driven
   edits, validation-gated updates, and deployable best_skill.md artifacts.
   Repo: https://github.com/microsoft/SkillOpt
   Skills: 5 (skillopt-sleep across claude-code, codex, cursor, dsh, openclaw)
   Self-improvement: new
   Install: git clone https://github.com/microsoft/SkillOpt.git ~/.agents/skills/skillopt

2. awesome-design-skills — bergside  ⭐ 3,854  [Security: PASS] [Integrity: PASS]
   Description: List of 67 awesome DESIGN.md and SKILL.md design skill files
   for agentic tools like Claude Design, Google Stitch, Codex, Cursor.
   Repo: https://github.com/bergside/awesome-design-skills
   Skills: 67
   Self-improvement: installed before
   Install: git clone https://github.com/bergside/awesome-design-skills.git ~/.agents/skills/awesome-design-skills

Next steps:
- Pick one and I will install it.
- Or tell me a specific skill name to load instead.
```
