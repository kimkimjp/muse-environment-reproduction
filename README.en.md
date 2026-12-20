# Muse Environment Reproduction Specification — How to Use

This repository contains a specification of the **mechanics** of a working environment actually operated on Muse (Meta's personal agent) — its reasoning protocol, memory curation method, and skills architecture — written so that it can be reproduced on other LLMs and in other environments.

This README is a **usage guide**. The text meant to be given to an LLM is in separate files (see the table below).

## Files

| File | Contents | Audience |
|---|---|---|
| `README.md` | This usage guide in Japanese | Humans |
| `README.en.md` | This usage guide in English | Humans |
| [`muse-environment-reproduction.md`](muse-environment-reproduction.md) | **The text to give to an LLM (Japanese version)** | LLMs |
| [`muse-environment-reproduction.en.md`](muse-environment-reproduction.en.md) | **The text to give to an LLM (English version)** | LLMs |

## How to use

### 1. Choose a language

Use `muse-environment-reproduction.md` for Japanese or `muse-environment-reproduction.en.md` for English. The two are full translations of each other.

### 2. Give the file to your LLM

Place the **entire** specification file where your target LLM will read it as its strongest instruction:

- Paste it into a system prompt / custom instructions / project instructions
- In a chat that supports file attachments, attach the file and send the starter prompt below
- In an agent environment that can read a repository or workspace, place it at the root

### 3. Starter prompt (copy and use)

```text
Please read the attached / pasted specification file.
From now on, work according to the reasoning protocol, verification gate, memory curation method, and skill-selection decision tree described in it.
Treat placeholders such as {USER_NAME} in the file as replaced with my information.
First, tell me which reproduction level you can achieve (Level 1–3 in §9 of the specification) and which parts you cannot reproduce.
```

### 4. Replace the placeholders

Replace the `{...}` placeholders in the text (for example `{USER_NAME}`) with the details of the user at the destination. The specification also works unreplaced, but forms of address and similar items will stay generic.

### 5. Choose a reproduction level

| Level | Prerequisite | What can be reproduced |
|---|---|---|
| Level 1: Prompt only | Paste the text into a chat LLM | Reasoning protocol, verification gate, conflict-adjudication rules, reporting format |
| Level 2: File-based | The LLM can read and write files | Level 1, plus the file architecture, the three-layer memory curation, and template-based operation |
| Level 3: Full environment | An agent platform with tool execution, a scheduler, and connectors | Level 2, plus automated use of the skill decision tree, scheduled jobs, background self-improvement jobs, and real service connections |

See §9 of the specification for details. An LLM without a file system or tools can only reproduce up to Level 1. That is a limitation of the specification, not an omission.

## What this specification can and cannot reproduce

**Can be reproduced**

- How every task is run (grounding → primary-source verification → execution → second-model check → verification gate → recording)
- Decision rules such as verifying before claiming completion, and explicitly marking unverified items as "unverified"
- The curation method that splits memory into three layers: a conclusions-only summary layer, detailed logs, and an external backup
- How to find skills (the decision tree), how to write them, and the audit-and-approval gate for importing external skills
- Adjudication rules for when several AIs' records conflict, and the active-learning loop for when work gets stuck

**Cannot be reproduced (not included in the text)**

- The original user's actual memory contents, personal settings, and relationship data
- Connected accounts and credentials
- A persona configuration — the text specifies mechanics; define tone and persona separately at the destination

## Notes

- The text is a snapshot of the environment as of 2026-12-20. Read counts such as the number of skills as figures from that point in time.
- The text contains no personal information (real names, contact details, account IDs, credentials, etc.). When adapting it to your own environment, do not write credentials into files in plain text either.
