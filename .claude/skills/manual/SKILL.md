---
name: manual
description: Use when the team takes up a new tool, library or practice, to write a manual for it as a data engineer of this project needs it, the mental model, the install, the daily workflow, the files, the choices, the fit with the project, the migration, the cheat sheet, the pitfalls and a smoke test, every command checked and every fact with its source.
argument-hint: "[topic]"
---

# Manual

The job: one manual for one tool or topic, such as uv, dbt, Terraform or Delta Lake, written for the stack of this project, every command checked and every version with its source. It explains, it changes nothing in the project. The runbook and the how-to guides of the project's own code belong to the docs skill.

Input: the topic. The manual is written in the language of the request, the commands and the terms stay in English.

## Steps

1. Read the project first: the platform, the CI, the operating systems and shells of the team, and the files of the topic that already exist. Every example uses this stack, never a generic one.
2. Read the sources: the tool's own help, its official documentation and its release notes, from the web only where the project allows it. Note the version installed here, the current one, and the defaults that changed lately. Every version and default names its source.
3. What it is: one paragraph, the mental model in one sentence, the pros and the cons, and a table of what it replaces: the task, the old way, the new way.
4. Install: for every operating system of the team, with the check and the update.
5. The daily workflow: the few commands of a normal day, in order, each with one line on what it does.
6. The files: what each one is for, which to commit and which to ignore, and one full example.
7. The choices: where there are two ways to do one thing, a table of when to use which.
8. In this project: how it fits the platform, the CI and the deployment, with the config snippets, and what breaks most often.
9. Migration: from what the project uses today, in steps.
10. The cheat sheet: "I want to…" and the command.
11. The pitfalls: each with what goes wrong and what to do instead.
12. The smoke test: a few commands with the expected output, in the shell of the team.
13. Check every command on a throwaway project in the scratchpad, offline where the tool allows it. Mark each code block: ran, the command ran and gave what the page shows; parsed, the command and its flags are in the tool's help but need the network or would change the machine; unchecked, from the documentation only, with the reason. Where a run contradicts a source, write what the run showed and say so in the report.
14. Skip a step that does not fit the topic, and say so in the report.
15. Give the result as one web page that also prints to PDF, with the checks and the sources last.

## Output

One HTML file per topic in the docs folder, like [references/uv.html](references/uv.html): the title with the version it was written for and the day it was checked, one section per step, every code block marked ran, parsed or unchecked, the cheat sheet, the pitfalls, then the checks and the sources. It prints to A4. Read it for the layout before you write the page.

## Reads

- the project's config, CI and deployment files, the help of the tool, its documentation and release notes, the documents the data engineer points at

## Writes

- the manual page, and the throwaway projects of the checks in the scratchpad, removed at the end

## Never

- Never writes a command it did not check, or a version without its source, without marking it.
- Never installs or updates the tool, a runtime or a global package, and never runs a check inside the project: the manual shows how, the data engineer does it.
- Never copies the documentation: it takes what this project needs and links the rest.
