# recon-on-cyber-target

The project definition for a multi-agent reconnaissance system: a planner agent that decomposes a target and specialised agents that gather open-source intelligence on it, feeding a structured target profile.

This repository holds the definition only. There is no code yet: `docs/01-project-definition/` is the written design, and `.gitignore` is the only other file.

## The problem as written

Reconnaissance is manual, repetitive and error-prone. Analysts chain dozens of tools by hand (nmap, shodan, whois, theHarvester, amass), cross-reference the output and build a target profile over hours or days, while adversaries automate the same work. Existing tools are siloed, unorchestrated, need human synthesis, and do not adapt to what is found mid-recon.

## The proposed system

A central planner agent decomposes a recon task, delegates sub-tasks to specialised agents, and synthesises the findings into a target profile. It works passively by default (no active probing), with active modules gated behind explicit authorisation. The planner is a ReAct loop over tool calls, running on a configurable model.

## Data sources named

Shodan, Censys, crt.sh certificate transparency logs, VirusTotal, whois/ARIN/RIPE, DNS resolvers, the GitHub API for dorking, and Hunter.io for email enumeration, each with the rate limit the plan assumes.

## The documents

| File | Contents |
| --- | --- |
| `01-problem.md` | Problem statement, who is affected, why now |
| `02-goal.md` | Goal |
| `03-related-work.md` | Related work |
| `04-research-notes.md` | Research notes |
| `05-dataset.md` | Data sources and how they are consumed at runtime |
| `06-solution.md` | Agent roles and the proposed architecture |

---

Elsayed Elmandoh - NLP/LLM Engineer - [elsayedelmandoh.github.io](https://elsayedelmandoh.github.io/)
