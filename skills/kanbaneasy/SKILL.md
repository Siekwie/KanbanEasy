---
name: kanbaneasy
description: Read and update the user's KanbanEasy kanban board through its local HTTP API (127.0.0.1:7420). Use when the user mentions KanbanEasy, their board or a card ID such as KE-12, asks you to take or claim the next task, or wants progress, status changes or follow-up tasks recorded on the board.
license: MIT
compatibility: Needs the KanbanEasy desktop app running on the same machine, and curl.
---

# KanbanEasy task board

KanbanEasy is a desktop kanban board. While it is open it serves a JSON API on `http://127.0.0.1:7420`: local
only, no authentication. Cards have IDs like `KE-12` (project key plus a number). The board is on the user's
screen, and every write shows up there at once.

## Get your bearings

```sh
curl -s http://127.0.0.1:7420/projects
```

For each project this returns:

- `key`: the project key, the `KE` in `KE-12`.
- `columns`: each has an `id` to use as a status, plus `auto_assign` and `instructions` when the column has rules.
- `people`: `me` is the user's name on the board and `agent` is yours.

Send your name (`people.agent`) in an `X-Actor` header on every write, so the activity log shows who made the
change. Wherever an assignee is expected, the roles `agent` and `me` work in place of the names.

If the request can't connect, the app isn't running, or `KANBANEASY_PORT` moved it to another port. Tell the user
and carry on with the task without the board. The app is at https://github.com/Siekwie/KanbanEasy/releases/latest.

In Windows PowerShell call `curl.exe`: plain `curl` is an alias for `Invoke-WebRequest` there.

## Commands

In these examples replace `KE` with the project key, `KE-12` with the card and `claude` with your name.

```sh
# The whole board as a Markdown checklist
curl -s 'http://127.0.0.1:7420/projects/KE?format=md'

# Cards assigned to you (each line shows the card's column)
curl -s 'http://127.0.0.1:7420/issues?project=KE&assignee=agent&format=md'

# One card: description, comments and its column's instructions
curl -s 'http://127.0.0.1:7420/issues/KE-12?format=md'

# Take the next free card in Todo: assigns it to you, moves it to In Progress and returns it.
# A 404 means there is nothing to take.
curl -s -H 'X-Actor: claude' -d assignee=agent -d project=KE http://127.0.0.1:7420/claim

# Start a specific card
curl -s -X PATCH -H 'X-Actor: claude' -d status=in_progress -d assignee=agent http://127.0.0.1:7420/issues/KE-12

# Add a comment
curl -s -H 'X-Actor: claude' --data-urlencode 'body=Fixed the retry loop. Tests pass.' http://127.0.0.1:7420/issues/KE-12/comments

# Change the status
curl -s -X PATCH -H 'X-Actor: claude' -d status=review http://127.0.0.1:7420/issues/KE-12

# Create a card
curl -s -H 'X-Actor: claude' -d project=KE -d status=backlog --data-urlencode 'title=Follow-up: flaky retry test' http://127.0.0.1:7420/issues
```

`curl -s http://127.0.0.1:7420` prints the full reference: every route, field and search filter.

When there are several projects and the user hasn't said which one, leave `project` out of the claim and create
requests. The API then uses the project that is open in the app.

## Working a card

1. Read the card before you start. If it comes with column instructions, follow them. They are the user's
   standing orders for cards in that column and they override the defaults below.
2. Make sure the card is In Progress and assigned to you. Claiming does both.
3. Comment when there is something the user would want to know: a decision you made, a blocker, a result. Keep
   comments short and factual.
4. When you finish, comment with what you did and what is still open, then move the card to `review`, not `done`.
   The user closes cards.
5. If you need the user, comment with the question and hand the card over with `-d assignee=me`.
6. Work you discover that is outside the card goes on a new card in `backlog`. Don't widen the card you have.

## Care with the user's cards

- Columns differ between projects. Use the ids from `/projects`. Names are matched loosely (`In Progress` and
  `doing` both mean `in_progress`), and an unknown status is rejected with a `400`.
- Don't delete cards, and don't rewrite a title or description, unless the user asks. Add a comment.
- When you do edit a card's text, don't overwrite a change the user made in the meantime. Read the card as JSON
  (leave out `?format=md`), then send its `rev` back with `-H 'If-Match: <rev>'`. A `409` means the card changed
  since you read it. The response has the current card in `current`: read it and try again.
