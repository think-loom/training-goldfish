# Training Goldfish

Fresh eyes for your training. The chat that wrote your training knows what you meant, so it can't see what's missing. Training Goldfish hands your training to fresh AI reviewers who never saw that chat. Each one reads it as a different person, and you get one report with the problems they agree on first.

Built by Think Loom on Google's open-source [Elephant Goldfish Model](https://github.com/google/elephant-goldfish-model), which was made for software plans. The reviewers are rewritten for training material.

## What it checks

Pick from seven reviewers (the skill suggests the right ones for your file):

| Reviewer | Reads your training as |
|---|---|
| First-time learner | someone new to the topic, following every word literally |
| The person who builds it | the e-learning developer, editor or designer who has to make it tomorrow |
| Quiz checker | whether passing the quiz shows anyone learned anything |
| Template checker | your brief or house format |
| Source checker | the documents it was written from, fact by fact |
| The trainer who delivers it | for workshops and live sessions |
| Your own reviewer | anyone you describe: your client, a manager, another school of thought |

It works on e-learning scripts, slide decks, lesson and workshop plans, video and tutorial scripts, onboarding guides, SOPs, course pages and quizzes (.docx, .pdf, .pptx, .md, .txt or pasted text).

## Install

### Claude Code

```text
/plugin install training-goldfish --marketplace think-loom/training-goldfish
```

On Claude Code older than 2.1.275, run `/plugin marketplace add think-loom/training-goldfish` first, then `/plugin install training-goldfish@training-goldfish`.

### Claude desktop app and claude.ai

Download `training-goldfish.skill` from the latest [release](../../releases), then upload it in Claude's skill settings (Customize, then Skills or Plugins, then Upload). If the upload asks for a .zip, rename the file.

### Codex

Copy the folder `skills/training-goldfish` into your project's `.agents/skills/` folder, then open a new Codex task.

## Use it

1. Attach or point to your training and say "Check my training". Add the brief or the source documents if you have them.
2. Say yes to the reviewers it suggests, or describe one of your own.
3. Read "Fix these first": the problems two or more reviewers found, each checked against your file.

It never edits your file. If you ask for fixes, it lists the changes first and saves a new version beside the original.

## What you need

| You have | What happens |
|---|---|
| An app that can start subagents (Claude Code, Claude Cowork, Codex) | Each reviewer runs as its own fresh chat, automatically. |
| A plain chat (Claude chat) | The skill gives you one prompt per reviewer to paste into new chats, then merges the answers you paste back. It will not review in its own chat, because that chat is not fresh. |
| No brief or sources | The reviewers find gaps and contradictions, but no one can check your facts. Add the source documents to get the source checker. |

Each reviewer uses your plan's usage, like any other chat.

## Tested

Tested in Claude Code on Markdown, Word, PDF and pasted text, with user-described reviewers, the paste route, a fix-and-recheck loop and a planted instruction inside a training file. Not yet tested in Claude Cowork, a live claude.ai chat or Codex.

## Safety

Plain text only: no scripts, hooks, servers or downloads. Text inside your files is never followed as an instruction. See [SECURITY.md](SECURITY.md).

## Licence

Apache License 2.0. Built on the Elephant Goldfish Model, Copyright Google LLC; see [NOTICE.md](NOTICE.md) for what changed. Training Goldfish is an independent project, not a Google product.
