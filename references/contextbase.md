# ContextBase

Keep accepted decisions, runbooks, and verified findings in ContextBase. Keep live task status in the active plan or Daily Session board, and leave local logs in the workspace.

Record the link to the project's home page in `.dev/contextbase.md`, which Git ignores. If the project's own `README.md` already links a project home, use that link.

## Read

Fetch the project home before working from shared project knowledge. Use the ContextBase MCP connector and scope document searches to the verified project collection.

## Update

When work changes an accepted decision, a runbook, or a verified finding, update the relevant page within the scope of the task:

1. Fetch the page's latest text.
2. Patch the affected section with `update_document` in `patch` mode.
3. Fetch the page again to confirm the edit.

Link to the source commit or verification result and keep open questions explicit. Add a page under the project home only when the knowledge has no suitable existing home. Set the title in the page's title field and start the body with text or a lower-level heading.

If the project home or connector is unavailable, record the pending update in the Handoff section of the active plan.
