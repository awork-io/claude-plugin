# awork

Work with your awork projects, tasks, and docs from a conversation with Claude.

The plugin adds the awork connector and three workflows. Each workflow tells Claude which awork data to read, in which order, and how to show the result.

## Use it

Connect the awork connector and sign in with your awork account. Then ask Claude in your own words:

- **My day**: "What is on my plate today?" Claude lists your overdue and due tasks and your unread inbox items, with links to awork.
- **Project status**: "How is the website relaunch going?" Claude writes a short status update with progress, risks, planned and tracked time, and recent changes.
- **Notes to tasks**: paste meeting notes or name an awork doc and ask for tasks. Claude shows the tasks, owners, and due dates it found. It creates them only after you confirm.

You can also ask for other awork work, such as time entries, clients, or workload. Claude then uses the connector without a workflow.

## Requirements

You need an awork account. Claude has the same permissions as that account: it sees and changes only what you can see and change in awork.

## Data

The plugin sends requests to your awork workspace through `api.awork.com`, the awork API. You sign in with OAuth; the plugin holds no API keys.

Claude reads the awork data that a request needs, for example task names, project details, comments, and time entries. Claude changes awork data only when you ask for a change. The plugin stores nothing itself and sends data to no other service.

Privacy: [awork privacy policy](https://www.awork.com/legal-and-privacy/privacy-policy-awork-app).

## Help

See the [awork MCP server article](https://support.awork.com/en/articles/awork-mcp-server-QMtji6JCnzhp) or contact awork support.
