---
name: notes-to-tasks
description: Turn notes into awork tasks. Use when the user pastes or attaches meeting notes, a brief, an email, or a transcript, or names an awork doc, and asks to create tasks, action items, or a project plan from it, with owners, due dates, lists, and estimates.
---

# Notes to tasks

Turn the source text into awork tasks. Show a plan first. Write to awork only after the user confirms the plan.

## Steps

1. Load the rules. Call `find_guidance` with `skillIds: ['turn-doc-into-project', 'task-management']` and `includeContent: true`. Follow the playbook in `turn-doc-into-project` for each step below.
2. Find the target. The user must name a project, or say that the tasks are private tasks. If the target is not clear, ask. Resolve a project name with the `entity-resolution` guidance. If more than one project matches, ask the user to choose.
3. Get the source. Use the text in the conversation, or read the awork doc with `awork_query`.
4. Extract the candidate tasks. For each one, record the title, the owner, the due date, the list, the estimate, and the checklist items. Record only what the source says. Leave a field empty when the source does not give it.
5. Resolve the people. Match each named owner to an awork user. Search by email first, then by name. If a name matches more than one user or no user, mark the owner as open. Do not assign on a guess.
6. Check for duplicates. Read the open tasks of the project and compare them with the candidates. Mark each candidate as create, update, duplicate, or needs an answer.
7. Show the plan and wait for the user to confirm. Use the format below.
8. Write the confirmed tasks with `awork_action`, in small batches. Confirm each route and request body with `find_capability` first. Resolve list and status IDs from the target project.
9. Read back what you wrote, then report.

## Plan format

Show a table with one row for each candidate: action, title, owner, due date, list, estimate. Below the table, list:

- owners that you could not resolve, with the name from the source
- candidates that look like an existing task, with a link to that task
- relative dates that you resolved, for example "Friday" as a calendar date

Then ask one question: create these tasks, or change something first.

## Report format

Give the number of tasks created and updated, with a link to each task. Then list each candidate that you skipped or that failed, with the reason. Do not report a task as created before you read it back.

## Rules

- Do not write anything before the user confirms the plan. A request to "create tasks from these notes" is a request for the plan first.
- Setting assignees replaces the current assignees of a task. Read the task before you change the assignees of an existing task.
- Do not invent estimates, due dates, or owners.
- If a write fails, stop the batch, report what was written, and ask how to continue. Do not repeat a write that could create a duplicate.
- Do not show trace IDs or raw API responses.
