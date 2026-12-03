---
name: project-status
description: Write a status update for one awork project. Use when the user asks how a project is going, wants a status report or client update, or prepares a project review, standup, or handover and needs progress, risks, tracked time, and recent changes.
---

# Project status update

Write a status update that a project lead can send without edits. This workflow only reads data, unless the user asks you to save the update.

## Steps

1. Find the project. If the user gives a name, call `find_guidance` with `skillIds: ['entity-resolution']` and `includeContent: true`, then search. If more than one project matches, list the matches and ask the user to choose. Do not continue with a guess.
2. Load the rules. Call `find_guidance` with `skillIds: ['reporting', 'activity-insights']` and `includeContent: true`. The `reporting` guidance has the rules for period scope, planned and tracked time, and double counting. Apply them to each number.
3. Confirm the routes with `find_capability`: `GetProjectById`, `GetProjectProjectTasksByProjectId`, `GetProjectMilestonesByProjectId`, `GetProjectTimeEntries`, and `GetProjectActivities`.
4. Read the data with `awork_query`. Filter and page on the server:
   - the project: status, start and due date, and members
   - tasks: counts by status, overdue tasks, and tasks with no assignee
   - milestones and their dates
   - planned effort and tracked time
   - activity in the report period
5. Write the update in the format below.

## Report period

Default: the last 7 days for "recent changes", and the full project for progress and time. If the user names a period, use that period and state it in the update.

## Output

Start with one sentence that gives the state of the project: on track, at risk, or off track, with the main reason. Base the state on the data only: overdue tasks, missed milestones, and tracked time compared to planned effort.

Then use these sections. Leave out a section that has no data.

- **Progress**: done and open tasks, the next milestone and its date.
- **Risks**: overdue tasks with owner and due date, tasks with no assignee, and milestones in danger. Show at most five items, then the number that remain.
- **Time**: tracked time compared to planned effort. State the period and the unit.
- **Recent changes**: the three to five changes that matter most. Do not list all activity.
- **Next steps**: what is due next, and who owns it.

Link the project and each task you name. Build the links from the workspace URL in `GET /me` and the route patterns in the `core-navigation` guidance. Keep the update under 200 words unless the user asks for detail.

## Save or export

Do these only when the user asks:

- Save as an awork doc: load the `build-project-report` and `document-management` guidance, then write with `awork_action`.
- Spreadsheet or CSV: load the `spreadsheet-exports` guidance.

## Rules

- Do not estimate a number that you cannot read. Say that the data is missing.
- State the period for each time value. Do not mix planned effort and tracked time in one total.
- Do not show trace IDs or raw API responses.
