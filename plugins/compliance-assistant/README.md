# Noru Compliance Assistant

Guides SOC 2, ISO 27001, GDPR and other framework work using live data from your Noru organization:
what to do next, where the gaps are, whether a control, policy or piece of evidence is sufficient,
and how ready you are for an audit. It is for teams that already use Noru and needs a Noru account.

The plugin has two skills. `compliance-assistant` answers compliance questions from your Noru data
and proposes changes. `noru-setup` checks the connection, the granted scopes and the active
toolsets. Install it in Claude Code with:

```text
/plugin install compliance-assistant --marketplace noru-tech/compliance-assistant
```

After installing, sign in to the bundled `noru` server: run `/mcp` in Claude Code and
choose **Authenticate**, or run `codex mcp login noru` in Codex.

## What the Noru server's tools can do

The plugin bundles one MCP server, `noru` (`https://api.noru.tech/v1/mcp`, set in `.mcp.json`). It
has about 380 tools. Most of them read data, but some change things or reach people outside the
chat. You only get the tools your OAuth grant or API key has the scope for. Write tools need a
`write:` scope, and every write tool is marked as such so your client can ask before it runs. In
plain words, with the matching write scope these tools can:

- **Delete or remove:** delete risks and risk treatments, vendors with their contacts and
  evidence, evidence items, assets, personnel, security findings, training plans and campaigns, access reviews,
  webhook endpoints, contracts, services, business functions and privacy records. Unlink evidence,
  policies, risks and findings from controls. Merge vendors. Cancel access reviews, training
  assignments and workflow runs.
- **Send:** email policy acknowledgement requests and training reminders to your staff, send
  questionnaires to vendor contacts, send assessments for review, create tickets in your connected
  issue tracker, send test and redelivered webhook events to your own endpoints, and run workflows
  that can do any of these.
- **Publish or share:** publish or retire policies, issue a new Statement of Applicability version,
  answer your external auditor's requests and findings, export an audit package for them, and set
  your trust center address.
- **Change access:** approve or deny trust center access requests and revoke trust center viewers,
  record keep or revoke decisions and role changes in user access reviews, set policy approvers and
  the owners of controls, risks and vendors, and create webhook endpoints or rotate their secrets.
- **Pay:** nothing. No tool makes payments or moves money.

The plugin's skills always say what a write tool will change and wait for your yes in chat before
calling it, one change at a time. Grant only the write scopes you need. The full list of tools and
scopes is in [tools.md](skills/compliance-assistant/references/tools.md).

Author: Noru (support@noru.tech). Source, setup guides and support:
https://github.com/noru-tech/compliance-assistant. Privacy policy: https://noru.tech/privacy-policy.
