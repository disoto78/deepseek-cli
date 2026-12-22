<h1 align="center">Deepseek Cli - Terminal AI Prompt Client for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-06b6d4?style=flat" alt="Version 2026"></p>

<p align="center"><i>Deepseek Cli - terminal client, DeepSeek API, command-line prompting, Windows 10/11</i></p>

<p align="center"><img src="./assets/cover.png" alt="Deepseek Cli on Windows, reference page banner" width="100%"></p>

<h2 align="center">Windows 10/11 Download</h2>

<p align="center">
  <a href="https://disoto78.github.io/deepseek-cli/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend developer who has used Deepseek Cli for about a year, mostly for quick code explanations, log triage, and drafting commit messages without leaving the terminal.

## Opening question

> Q: How does Deepseek Cli fit into a normal working day?

It sits in a second terminal window next to my editor. I pipe a failing test output straight into it with `deepseek -p "<error text>"` and read the reply in place. No browser tab, no context switch. The streaming output is what sells it: text appears as the API sends it, so I can start reading before the answer finishes.

## On the workflow
​
> Q: How do you start a session?

I keep a project profile per repo, set up with `deepseek config --profile work`. That stores the API key and a default model per folder, so running `deepseek` inside a project picks the right settings automatically. It takes two minutes once and saves typing flags every single prompt afterward.

> Q: What does the middle of a session look like?

Lots of piping. `git diff | deepseek -p "review this"` is my most-used command. When I want to keep going on one topic, `deepseek --continue` resumes the last conversation in that shell, so follow-up questions keep earlier context without me re-pasting anything.
​
> Q: How do you wrap up and get results out?

Two habits. `deepseek --save transcript.md` writes the whole session to a file I can drop into a ticket, and `deepseek -o patch.diff -p "..."` sends the final reply straight to a file instead of the screen. That second one turns a chat answer into something I can apply.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Streaming | overrated in 2024, essential now |
| Profiles | worth setting up on day one |
| Default model | best kept at defaults |
| History shortening | underrated, use the flag |
| Piping | beats interactive mode every time |

## Closing question

> Q: What would you tell someone starting with Deepseek Cli today?

Set up a project profile before your first real prompt, and add `--max-tokens 512` to your shell alias. Small limits keep replies fast and cheap, and you can always raise it for the one prompt that genuinely needs a long answer.

## Notes

Deepseek Cli is an independent command-line client and is not affiliated with or endorsed by DeepSeek. DeepSeek and related marks belong to their respective owners. Behavior of the client depends on the API and model versions you configure.

<!-- m:fbb81e8e4c -->
