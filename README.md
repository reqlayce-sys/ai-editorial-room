# AI Editorial Room (multi_ai_editorial_starter)

A local multi-AI editorial system where AI agents with distinct roles and a human
editor plan, draft, review, and approve content together.
Built with **Python / SQLite** on Windows, as a local web app.

> This repository is a **public showcase**. The production system runs locally;
> its code, database, credentials, and internal documents are not included here.

日本語の説明は下半分にあります。

---

## Why

Running content production across many platforms with AI help tends to break in
two places: AI outputs get trusted without verification, and the human becomes a
copy-paste courier between tools. This system is built to fix both:

- AIs must **propose, verify, and argue with each other** — not just agree.
- The human concentrates on **direction and final approval**, not relaying text.
- Everything an AI produces passes through **review and explicit human approval**
  before it can be published.

## What it does

- **Chat-style meeting room** — multiple AIs discuss a topic in one shared room
  with a common decision board; the human makes the final call.
- **Approval workflow** — work moves through draft → review → approval →
  publication. Nothing is published without explicit human approval, and
  approved items are verified with **SHA-256** hashes so an approved version
  cannot silently change afterwards.
- **Production board** — an 8-stage pipeline covering research, planning,
  production, review, approval, publication, measurement, and improvement,
  with linked ledgers shared across stages.
- **Versioned drafts** — drafts keep their versions, review results, revision
  history, and the references each statement was based on.
- **Multi-platform output** — one editorial desk produces for 7 platforms:
  X, Instagram, Threads, TikTok, YouTube, note, and Brain.
- **Direct CLI mode** — the meeting room invokes local AI coding agents
  (Claude Code / Codex) directly, reusing their existing authentication.
  Real AI, mock, and manually relayed messages are always kept distinct.
- **Operations safety** — backup and isolated restore, recovery after abnormal
  database shutdown, and an emergency stop.

## Workflow

```mermaid
flowchart LR
    A[Research] --> B[Planning meeting]
    B --> C[Production]
    C --> D[Review & revision]
    D --> E{Human approval}
    E -- approved --> F[Publication]
    E -- rejected / revise --> C
    F --> G[Measurement]
    G --> H[Improvement]
    H --> A
```

## Tech stack

| Layer | Choice |
|---|---|
| OS | Windows |
| Language | Python |
| Database | SQLite (single source of truth) |
| UI | Local web app, chat-style dark UI, desktop-first |
| AI agents | Claude Code, Codex (invoked locally via CLI) |

## Screenshots

A screenshot of the actual meeting room will be added here after a
content review (the production screens contain real editorial data,
so only a checked capture will be published).

## Status (December 2026)

- A real AI meeting (planning round + verification round) has been run
  successfully end-to-end through the meeting-room UI.
- The system is in daily use for real editorial work across the 7 platforms.
- Development is iterative: the system is improved where it jams while the
  editorial loop is running, rather than being finished first and used later.
- Current focus: smoothing the meeting → production hand-off.

## Roadmap

- Add a reviewed screenshot of the meeting room
- Publish a sanitized architecture note
- Keep improving the meeting → production flow and the approval inbox

---

## 概要（日本語）

複数のAIが役割分担して企画・制作・検品を行い、人間が最終承認する
ローカル運用のAI編集部システムです。Windows上で Python / SQLite で構築し、
ローカルWebアプリとして動いています。

### 解決したいこと

- AIの出力を無条件に信用しないこと（提案・検証・反論を仕組みに入れる）
- 人間がAI同士のコピペ係にならないこと（人間は方針と最終承認に集中する）
- 公開前の承認を必ず通すこと（承認済み原稿はSHA-256で照合し、すり替えを防ぐ）

### 主な機能

- チャット形式の会議室と共通決定ボード
- 承認インボックスと、状態管理（下書き→検品→承認→公開）
- 8工程の制作ボードと、共通IDで連携する台帳
- 原稿の版管理・検品・改稿・再レビューのループ
- 7媒体（X・Instagram・Threads・TikTok・YouTube・note・Brain）への展開
- Claude Code / Codex を直接呼び出すCLIモード（実AI／Mock／手動中継を区別）
- バックアップ・隔離復元・緊急停止

### 状態

実AI会議（企画＋検証）は会議室UIから通しで成功済みで、実務で毎日使っています。
画面のスクリーンショットは、実データの写り込みを確認したうえで追加予定です。

---

## About this repository

This is a showcase repository maintained by the system's operator.
The production system itself is private and runs on a local Windows PC.
No production code, database, credentials, or business data will be added here.

## Author

- X: [@hataraki_k](https://x.com/hataraki_k)
- note: [hataraki_k](https://note.com/hataraki_k)
- GitHub: [@reqlayce-sys](https://github.com/reqlayce-sys)
