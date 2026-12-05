# Planning

The design phase is run as a **map** of decisions on GitHub Issues. This document describes how the map and its tickets work.

## The map

The map is a single issue labelled `wayfinder:map`:
**[Map: Tunisian fish-farm water intelligence](https://github.com/mc2068/tunisia-fishfarm-ai/issues/1)**.

It is an index, not a store. Its body has five sections:

| Section | Holds |
|---|---|
| Destination | What reaching the end of the map looks like |
| Notes | Domain, constraints and standing preferences |
| Decisions so far | One line per closed ticket, linking to the ticket |
| Not yet specified | Questions we can see coming but cannot phrase precisely yet |
| Out of scope | Work consciously ruled out of this effort |

A decision lives in exactly one place — its ticket. The map only gists it and links.

## Tickets

Each ticket is a **sub-issue** of the map whose body states one question. Every ticket carries one type label:

| Label | Type | How it is resolved |
|---|---|---|
| `wayfinder:research` | Research | Findings gathered from primary sources into `docs/research/` |
| `wayfinder:grilling` | Decision | A structured design conversation; often produces an ADR |
| `wayfinder:prototype` | Prototype | A cheap, rough artifact to react to (sketch, stub, mock-up) |
| `wayfinder:task` | Task | Work that must be done before a decision can be made |

### Blocking and the frontier

Tickets use GitHub's native **"blocked by"** relationship. A ticket is *unblocked* when every ticket blocking it is closed.

The **frontier** is every open sub-issue of the map that is unblocked and unassigned — the questions that can be taken now.

### Claiming

Assign a ticket to yourself **before** starting work on it. An assigned ticket is claimed; an open, unassigned one is free.

### Resolving

1. Post the answer as a comment on the ticket (link any ADR, research file or prototype).
2. Close the ticket.
3. Add one line to the map's *Decisions so far*: `- [<ticket title>](<link>): <one-line gist>`.
4. Create any newly specifiable tickets, wire their blockers, and remove what graduated from *Not yet specified*.

## Command reference

```bash
R=mc2068/tunisia-fishfarm-ai

# The map's sub-issues
gh api repos/$R/issues/1/sub_issues --jq '.[] | "\(.number)\t\(.state)\t\(.title)"'

# Attach issue N as a sub-issue of the map (needs N's database id)
ID=$(gh api repos/$R/issues/N --jq .id)
gh api repos/$R/issues/1/sub_issues -X POST -F sub_issue_id=$ID

# Mark issue N as blocked by issue B
BID=$(gh api repos/$R/issues/B --jq .id)
gh api repos/$R/issues/N/dependencies/blocked_by -X POST -F issue_id=$BID

# What blocks issue N
gh api repos/$R/issues/N/dependencies/blocked_by --jq '.[] | "\(.number)\t\(.state)\t\(.title)"'

# Claim issue N
gh issue edit N -R $R --add-assignee @me
```
