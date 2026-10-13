# Building a multi-agent application system with an AI agent

Eric Gladstone · Claude Code walkthrough · independent work · October 2026.

A recorded Claude Code session, presented with the console on the left and my commentary on the right. The session builds a multi-agent system for job applications around a fictional candidate, Jordan Hale, and fictional employers. Scouts screen a board of postings, Claude ranks them and writes an editorial brief for the selected role, an author agent drafts a cover letter and résumé, and three reviewers with different questions and different source files examine the drafts. After a first revision, three more reviewers (role, evidence selection, visual) examine it, and a second revision ends in a handoff to the candidate. No application is submitted. A Materials page holds the prompts, reviews, triage tables, every document version, and the handoff.

- **Live:** https://multiagentapply.eric-c-gladstone.workers.dev (not yet deployed)
- **Also at:** https://graystoneindustries.co/talks/ (embedded, not yet deployed)

## What is verbatim and what is editorial

The typed prompts are mine. Claude's replies and tool output are verbatim, from one continuous session (Claude Code 2.1.296, Opus 5.5), recorded 12 October 2026, with long tool sequences shortened for display. Three strings are changed on screen only: a university name and a web domain that matched real ones, and a tool's internal launch notice. The source files keep the original text. Grouping into parts, the two opening and two closing screens, and the commentary on the right are editorial.

The candidate, employers, postings, and research record are fictional, written for this demonstration.

## Use

Step with ← →. Use shift+← → to move between sections and space to play. A− / A+ change the terminal text size. URL options: `?s=<screen number>&b=<part>` opens at a given point, `?play=1` autoplays, `?t=<px>` sets the terminal size, and `?embed=1` fills its frame for embedding.

Run locally with any static server, for example `python3 -m http.server 4741 --directory public`.

## Files

`public/` is the whole site: `index.html`, `app.js`, `style.css`, `og.png`, `data/session.js` (the session and commentary, as the page plays it), `data/walkthrough.js`, `materials/` (the Materials page and 44 session files as text), self-hosted Geist fonts, and `vendor/marked.umd.js` (MIT). It makes no third-party requests. Rebuild `public/` with `./sync.sh` after any change in `../site/`.
