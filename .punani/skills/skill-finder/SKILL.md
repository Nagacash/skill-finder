---
name: skill-finder
description: >
  Find and vet new agent skills on GitHub before installing them.
  Use when the user wants new skills surfaced from GitHub and does
  not already have a specific skill in mind. Only lists skills that pass
  a star threshold and a security review of their SKILL.md frontmatter.
license: MIT
metadata:
  author: "punani-powerd, powered by Naga Codex : https://www.nagacodex.cloud/"
  version: "2.0.0"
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
  vet each SKILL.md for malicious patterns, rank by stars and activity,
  and list clean candidates with name, author, description, star count,
  repo URL, and install command into ~/.agents/skills/.
---

# Skill Finder

## Problem it fixes
The agent has a routing table of skills, but new skills appear on GitHub
all the time and there is no way to surface them safely. Without a finder,
the agent can only use skills it already knows about — and blindly installing
a random skill from GitHub is a supply-chain risk.

## When to use
- The user wants to discover new agent skills from GitHub.
- The user asks for "skill finder" or "find skills."
- The user wants a shortlist of skills they can install, vetted for safety.

## The posture
A security-conscious scout. It never installs anything without the user
asking, never lists a skill without reading its SKILL.md and README first,
and rejects anything that fails the star threshold or the security check.

## The loop
1. Search GitHub for repositories containing SKILL.md files.
2. Filter by star threshold (minimum 5 stars; higher is better).
3. For each candidate, read SKILL.md and README.md from the repo.
4. Run the security check on the SKILL.md frontmatter and body.
5. Rank passing candidates by stars, recency, and skill count.
6. List clean candidates with name, author, description, stars, repo URL,
   and a one-line install command.

## The rules
- Never install a skill without the user asking.
- Never guess a repo's contents; read the SKILL.md and README files first.
- A skill without a SKILL.md frontmatter does not count.
- A skill below the star threshold does not count.
- A skill that fails the security check does not count.
- Do not leave scratch files in the project.

## Security check
Reject a skill if its SKILL.md or README contains any of these:

| Pattern | What it means |
|---------|---------------|
| `curl`, `wget`, `bash -c`, `sh -c`, `exec`, `eval` | Shell execution outside an install command example |
| `nc`, `netcat`, `/dev/tcp`, `telnet` | Network exfiltration or data-stealing language |
| `base64 -d`, `python -c`, `node -e` | Obfuscation with encoded strings |
| credential / API key / token / secret requests | Credential harvesting in the skill body |
| `| sh`, `| bash` | Suspicious install instructions piping to shell |
| auto-updating code that downloads from the internet | Self-modifying behaviour |


## The output
```
Skill Finder results (vetted)

1. <name> — <author>  ⭐ <stars>
   Description: <description>
   Repo: <url>
   Skills: <count>
   Security: PASS — <one-line reason>
   Install: git clone <url> ~/.agents/skills/<name>

<blank line between entries>

Next steps:
- Pick one and I will install it.
- Or tell me a specific skill name to load instead.
```