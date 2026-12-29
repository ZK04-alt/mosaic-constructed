# Mosaic | ConstructEd 2026

Mosaic is a student planner and revision workspace conceived by Muhammad Zunair Ali Khan around the difficulties he encountered while studying for A Levels. He used ChatGPT and OpenAI Codex to help implement and test the app.

**Live browser edition:** https://zk04-alt.github.io/mosaic-constructed/

## How to use it

- Plan a study session on Today or Week around your classes and deadlines.
- Keep resource links organised by subject in Library; turn a link into a study task or practice question.
- Start a focus timer, write session notes and save a question that came up.
- Attempt a saved question from memory before revealing the answer. Record what went wrong, add a changed follow-up problem if helpful, then choose when to return.
- Progress reports study activity and the student's own review ratings over time. These are not validated learning outcomes.

## Data and offline use

This edition starts without an account. Study data is stored in the current browser profile and origin. Finish a first online load before going offline. Links open external sites, which can need internet access. Export your JSON records from Settings & backup and keep the original file. Restore is limited to supported active archive records in an empty space; files, archived and trashed items, drafts and unfinished timers are not restored. Clearing browser data can erase work.

## Distribution

This repository contains the compiled browser application and required static assets. It does not contain private study records, development dependencies or source maps. The compiled asset paths under assets/node_modules contain only the required fonts and icons. Build uses Expo/React, TypeScript and static HTML/CSS/JavaScript. See LICENSE and licenses/ for included notices.