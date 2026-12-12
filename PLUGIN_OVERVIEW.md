Your agent's open questions, the bugs it noticed and the work it deferred stop scrolling away in chat. They land in a panel beside the thread, each with a short id, and they get closed when they are answered or done.

## What you get

- A **Side board** tab in every thread's side panel, with Questions, Todos and Bugs. Open items come first, and closed ones stay visible with their resolution. Choose the style in settings: **Tabs** (one tab per kind, filters, and one-click answers that fill the message box without sending) or **Markdown** (one formatted page, emoji optional).
- Ids that are easy to answer: reply `Q3 clerk` in chat, or `go` to accept every recommendation.
- A header badge with the open count. It opens the panel when the agent adds something new.

## How it works

The plugin gives every agent three tools, `board_add`, `board_close` and `board_list`, plus standing instructions to call them whenever it logs a question for later, notices a bug or defers work, and to close items in the same turn they are resolved. A question the agent cannot continue without goes through its own question prompt (such as AskUserQuestion in Claude Code) instead; the board holds it only when the agent has no such prompt. It works the same in Claude Code, Codex and other bb providers. You don't need to set anything up per thread.

A safety net watches each reply. If an agent left a question for later, a bug or deferred work off the board, or finished work without closing it, it gets one short reminder. You can turn this off in the plugin settings.

## Requirements

Nothing beyond bb. Boards are stored in bb's own database on your machine. There is no account, API key or external service.
