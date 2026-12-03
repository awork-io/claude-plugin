---
name: my-day
description: Show the user's own awork workload. Use when the user asks what is on their plate, what to work on next, what is due or overdue, or wants a daily or weekly overview of their awork tasks and unread inbox items.
---

# My day in awork

Give the user a short, ranked view of their own work. This workflow only reads data.

## Steps

1. Load the rules. Call `find_guidance` with `skillIds: ['task-management', 'inbox-notifications']` and `includeContent: true`. Add `filter-syntax` before you write a filter that is not trivial.
2. Confirm the routes. Call `find_capability` for the operations `GetMe`, `GetMeAssignedTasks`, and `GetMeNotificationsUnseen`. Do not guess paths, filter fields, or parameters.
3. Read the data in one `awork_query` call when possible:
   - the signed-in user and the workspace URL, from `GET /me`
   - open tasks assigned to the user that are overdue or due in the window
   - unread inbox items
   Filter and page on the server. Do not fetch all tasks and filter in the conversation.
4. Build the task links from the workspace URL and the route patterns in the `core-navigation` guidance.

## Window

- Default: today. Include all overdue tasks.
- "This week" or "next few days": through the end of the named period.
- Use the user's time zone. If you do not know it, say which time zone you used.

## Output

Use these groups, in this order. Leave out a group that is empty.

1. **Overdue**: oldest first.
2. **Due today** (or in the named period): highest priority first, then earliest due date.
3. **Inbox**: the number of unread items, then mentions and comments that need a reply.

For each task, show the linked task name, the project, and the due date. Show at most ten tasks in a group, then the number that remain. End with one sentence that names the task to start with and gives the reason from the data.

If nothing is due and the inbox is empty, say so in one sentence.

## Rules

- Do not change tasks, and do not mark inbox items as read, unless the user asks.
- Report only what the data shows. If a read fails or the user has no access, say what is missing.
- Do not show trace IDs or raw API responses.
