# AI Editorial Room (multi_ai_editorial_starter)

A local multi-AI editorial system where several AI coding agents and a human editor
plan, draft, review and approve content together — built with Python and SQLite
on Windows.

## What it does

- **Chat-style meeting room**: multiple AIs discuss a topic in one shared room,
  with a common decision board. Humans make the final call.
- **Human approval workflow**: drafts move through draft → review → approval →
  publication states. Nothing is published without explicit human approval,
  and approved items are verified with SHA-256 hashes.
- **Editorial pipeline**: research → planning → production → review/approval →
  publication → measurement → improvement, managed in one place with
  linked ledgers.
- **Multi-platform output**: content is produced for X, Instagram, Threads,
  TikTok, YouTube, note and Brain from a single editorial desk.
- **Direct CLI mode**: the meeting room invokes local AI coding agents
  (Claude Code / Codex) directly, reusing their existing authentication.

## Tech stack

- Windows / Python / SQLite
- Local web app (chat-style dark UI, desktop-first)
- AI agents: Claude Code, Codex (invoked locally)

## Status

- A real AI meeting (planning + verification rounds) has been run successfully
  through the meeting-room UI.
- The system is in daily use for real editorial work; it is developed
  iteratively while being used, not built to completion first.

## Notes

- This repository is a public showcase. The production system runs locally
  and its database, credentials and internal documents are not included.
