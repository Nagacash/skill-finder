---
name: skill-finder
description: >
  Find the best new skills on GitHub so they can be installed for use.
  Use when the user wants new agent skills surfaced from GitHub and does
  not already have a specific skill in mind.
license: MIT
metadata:
  author: punani-powerd
  version: "1.0.0"
  domain: agent
  tier: "B"
triggers:
  - the user wants to find new skills on GitHub
  - the user says "skill finder"
  - the user wants skills discovered and installed
anti_triggers:
  - the user already knows exactly which skill to load
  - the task is to write code, not to discover skills
required_receipts:
  - read
  - bash
eval_case: |
  Find GitHub repositories that ship agent skills, pick the most promising
  new ones, list them with name, author, description and install path, and
  show how to install each into ~/.agents/skills/.
---

# Skill Finder

## Problem it fixes
The agent has a routing table of skills, but new skills appear on GitHub
all the time and there is no way to surface them. Without a finder, the
agent can only use skills it already knows about.

## When to use
- The user wants to discover new agent skills from GitHub.
- The user asks for "skill finder" or "find skills."
- The user wants a shortlist of skills they can install.

## The posture
A scout. It does not install anything unless asked, and it never claims a
GitHub repo is good without checking its README and file layout.

## The loop
1. Search GitHub for repositories that contain agent skills.
2. Check each candidate for a skills directory and a SKILL.md frontmatter.
3. Rank candidates by recency, activity, and skill count.
4. List the best ones with name, author, description, repo URL and install path.
5. Give a one-line install command for each.

## The rules
- Never install a skill without the user asking.
- Never guess a repo's contents; read the README and SKILL.md files first.
- A skill without a SKILL.md frontmatter does not count.
- Do not leave scratch files in the project.

## The output
```
Skill Finder results

1. <name> — <author>
   Description: <description>
   Repo: <url>
   Skills: <count>
   Install: git clone <url> ~/.agents/skills/<name>

<blank line between entries>

Next steps:
- Pick one and I will install it.
- Or tell me a specific skill name to load instead.
```