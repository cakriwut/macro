# Self-hosted Macro

What the self-hosted build of Macro adds to upstream, and where each part is
documented.

These pages are kept in two places: with the self-hosted source, and in a public
copy that has upstream Macro at `2d86135ba2` and these documents, but not the
self-hosted code. A path written as `code` may therefore be missing from the
public copy. A link opens something in both.

## Features

| Feature | How it works | Using it | Turned on by |
| --- | --- | --- | --- |
| Self-hosted build: public origin, own models, mail, staff and storage settings | [Self-hosting](../guides/self-hosting.md) | | Settings at build and run time |
| Support: team workspaces of customer tickets | [Support](support.md) | [Support guide](../agent-guide/support.md) | `enable-support` |
| Telegram accounts, beside WhatsApp, in External and Support | [Telegram linked accounts](telegram-linked-accounts.md) | [External guide](../agent-guide/external.md) | `enable-telegram-linked`, with `TELEGRAM_API_ID` and `TELEGRAM_API_HASH` |
| WhatsApp accounts owned by a Support workspace | [Linked devices](whatsapp-linked-devices.md) | [Support guide](../agent-guide/support.md) | `enable-support` |
| Agent reply drafts in External chats | [External chats](external-chats.md#drafts) | [External guide](../agent-guide/external.md) | With the chat's provider |
| Connectors: many named connections per type, called by agents | [Connectors](connectors.md) | [Settings](../agent-guide/settings.md#connectors--appsettingsconnectors) | `CONNECTORS_KMS_KEY_ID` |
| Request headers for MCP servers added by URL | [Connectors](connectors.md#custom-mcp-servers) | [Settings](../agent-guide/settings.md) | Always on |
| Azure DevOps: repositories, git for agents, pull requests in Reviews | [Integration accounts](integration-accounts.md#azure-devops) | [Pull requests](../agent-guide/pull-requests.md#azure-devops-pull-requests) | `AZURE_DEVOPS_CLIENT_ID`, `AZURE_DEVOPS_TENANT_ID`, `AZURE_DEVOPS_KMS_KEY_ID` |
| Microsoft Teams messages | [Integration accounts](integration-accounts.md#microsoft-365) | [Settings](../agent-guide/settings.md) | `M365_CLIENT_ID`, `M365_TENANT_ID`, `M365_KMS_KEY_ID` |
| AWS accounts | [Integration accounts](integration-accounts.md#aws-accounts) | [Settings](../agent-guide/settings.md) | `AWS_ACCOUNTS_KMS_KEY_ID` |
| Azure accounts | [Integration accounts](integration-accounts.md#azure-accounts) | [Settings](../agent-guide/settings.md) | `AZURE_ACCOUNTS_KMS_KEY_ID` |
| Long agent sessions open on their latest turns | [Agent session log](agent-session-log.md) | | Always on |
| Tasks made from a channel message, shown on that message | | [Channels](../agent-guide/channels.md), [Tasks](../agent-guide/tasks.md) | `enable-task-source-property` |
| Installable web app, choice of apps in the phone dock | [Self-hosting](../guides/self-hosting.md) | [Navigation](../agent-guide/navigation.md) | Always on |

Feature flags are declared in `feature-flags.json`. `enable-support`,
`enable-telegram-linked` and `enable-whatsapp-linked` are off by default on a
local or self-hosted stack.

## Designs

Each design began as a proposal. Once built, it records the result item by item,
with what was built differently and what was not.

| Design | Result |
| --- | --- |
| [Support management](../design/support-management.md) | Built, with differences |
| [Workspace connectors](../design/workspace-connectors.md) | Built, with differences |
| [Telegram external chats](../design/telegram-external-chats.md) | Built, with differences |
| [External message contacts in CRM](../design/whatsapp-crm-contacts.md) | Proposed, not built |
| [Proxies for external message connections](../design/external-message-proxies.md) | Proposed, not built |

## Keeping this current

A change to one of these features updates its page in the same commit as the code.
When the self-hosted source moves to a newer upstream, update the commit named
above. After a release, check that every path, setting and route these pages name
still exists, then update the public copy.
