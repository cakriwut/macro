# Integration accounts

Four integrations let a person connect an account of their own and let their
agents use it. Every account belongs to one Macro user; none is shared with a
team.

| Integration | What it reaches | Accounts per person | Routes, and the service that mounts them |
| --- | --- | --- | --- |
| Azure DevOps | Azure Repos, pull requests, work items | 1 | `/azure-devops`, `services/authentication_service` |
| Microsoft 365 | Microsoft Teams messages | 1 | `/m365`, `services/document_storage_service` |
| AWS accounts | Temporary AWS credentials | Any number | `/aws`, `services/document_storage_service` |
| Azure accounts | Azure Resource Manager tokens | Any number | `/azure`, `services/document_storage_service` |

Three names are easy to confuse:

- **Azure DevOps** here is a person's own sign-in, for repositories and reviews.
- **Azure accounts** are cloud subscriptions. They give no access to Azure DevOps.
- **Support's Azure DevOps channel** is a team's feed of customer tickets over a
  bridge. It uses neither of these accounts: see [Support](support.md).

The code is in `crates/integrations/{azure_devops,m365,aws_accounts,azure_accounts}`,
each split into `core`, `inbound` (routes) and `outbound` (Postgres and the
provider). How to use them in the app is in
[Settings](../agent-guide/settings.md) and
[Pull requests](../agent-guide/pull-requests.md#azure-devops-pull-requests).
Connectors can also use these accounts, with an approval per connector; that is
described in [Settings](../agent-guide/settings.md) too.

## What they share

### Settings

An integration exists only where the deployment configures it. Without its
settings the routes are not mounted, they answer 404, and the web app shows no
row for it.

| Setting | Read by | Effect |
| --- | --- | --- |
| `AZURE_DEVOPS_CLIENT_ID`, `AZURE_DEVOPS_TENANT_ID` | authentication, document storage, agent harness | The Entra application, and the tenant people sign in through. Both unset or blank: off |
| `AZURE_DEVOPS_KMS_KEY_ID` | the same three | The key that seals the tokens. Client, tenant and key must all be set, or the service does not start |
| `AZURE_DEVOPS_ALLOWED_TENANT_IDS` | authentication, document storage | Optional list of directories, below |
| `M365_CLIENT_ID`, `M365_TENANT_ID`, `M365_KMS_KEY_ID` | document storage | All three are needed. If any is unset, Microsoft 365 is off and the service logs why |
| `M365_ALLOWED_TENANT_IDS` | document storage | Optional list of directories, below |
| `AWS_ACCOUNTS_KMS_KEY_ID` | document storage, agent harness | Turns AWS accounts on. The harness needs it for the sandbox routes |
| `AZURE_ACCOUNTS_KMS_KEY_ID` | document storage, agent harness | Turns Azure accounts on. The harness needs it for the sandbox route |

Each integration has its own KMS key, so permission to decrypt one never opens
another. Document storage refuses to start when a KMS key is set but empty. The
harness treats an empty AWS or Azure accounts key as unset.

Azure DevOps and Microsoft 365 need an Entra application. Macro sends no client
secret, so the application must allow public client flows. AWS and Azure accounts
need no application: AWS registers a client for each sign-in, and Azure signs in
through Microsoft's public Azure CLI application.

### Sign-in

All four use a device code. Macro shows a short code, the person enters or
confirms it on the provider's page, and the app polls until it is done. The
device code itself never leaves the server: the browser gets an attempt id and
the short code. AWS also accepts an IAM access key, with no sign-in.

| | Azure DevOps, Microsoft 365 | AWS, Azure accounts |
| --- | --- | --- |
| Whose account | Its name must be the person's Macro email, ignoring case. Otherwise the poll answers `account_mismatch` and nothing is stored | Any account; the person names the connection |
| Which directory | `*_ALLOWED_TENANT_IDS` when set. Otherwise a tenant id in `*_TENANT_ID` admits only itself, and `organizations` or `common` admit any. Any other value needs the list, or the service does not start | The person gives the tenant id or the AWS start URL. There is no allow-list setting |
| When the sign-in ends | Calls answer 409 until the person reconnects | Asking for accounts or credentials answers 428 with a new code. After the person confirms it, the same request succeeds |

A connector's own sign-in (Azure DevOps and Microsoft 365) keeps the directory
rule but not the email rule, because its purpose is to add another account.

### Storage

Secrets are sealed with KMS, and the encryption context names their purpose and
owner. AWS and Azure connections are bound to their own id as well. A row copied
to another user does not open.

| Tables | What is sealed | Scheme |
| --- | --- | --- |
| `azure_devops_connections`, `azure_devops_login_attempts` | Refresh token, device code | KMS directly |
| `m365_connections`, `m365_login_attempts` | Refresh token, device code | KMS directly |
| `aws_connections`, `aws_login_attempts` | Identity Center tokens and client, or the secret access key; device code and client | A data key for each secret |
| `azure_connections`, `azure_login_attempts` | Access and refresh tokens; device code | A data key for each connection; KMS directly for the device code |

Deleting the Macro user deletes the rows. Every write raises the row's
`generation`, and a token refresh is stored only if the generation it read is
still there. A slow refresh therefore never overwrites a newer sign-in.

Azure DevOps and Microsoft 365 access tokens are kept only in memory, for at
most 1,024 people per process, and dropped five minutes before they expire. Each
use checks the row first, so disconnecting stops a cached token at once.

Disconnecting deletes Macro's copy. Macro does not revoke the sign-in at the
provider.

### Who may call what

Every route needs a user credential: bots, harnesses and internal services are
refused, and so are account managers. On top of that:

- **Only a person connects or disconnects**, in their own session in the app. A
  program gets 403 on the routes marked "person" below. A program is an agent, a
  routine, an artifact's page, code mode, or a script with the person's API key
  or API token (`by_program`).
- **A program may start and poll a renewal** of an AWS or Azure connection. It
  only produces a code that the person must still confirm.
- **A script with the person's API key** may still get temporary AWS and Azure
  credentials. The `macro-aws` and `macro-azure` commands work that way.
- **A scoped run** (one that sends nothing, a dry run, an artifact's page) gets
  403 on every `/aws` and `/azure` route, and from the sandbox routes that serve
  AWS and Azure credentials.
- **A run that sends nothing** cannot send a Teams message, comment or vote on an
  Azure DevOps pull request, or create or change a work item
  (`agent_attribution::scope`).

There is no approval step of their own. In particular, a Teams message goes out
when the program sends it. Two general rules can still hold a program:

- Code in a turn that somebody else prompted waits for the session's owner when
  it would use the owner's access.
- With agent permissions on, a person can set Teams sends to ask or deny. The
  default is allow. See [the gate](agent-permissions-gate.md).

## Azure DevOps

A person can browse and review pull requests in Reviews, pick an Azure Repos
repository for a coding agent, and start an agent from a review.

`/azure-devops` routes:

| Route | What it does |
| --- | --- |
| `GET /` | Status, account email and tenant. `organization` is always null: nothing sets it |
| `DELETE /` | Disconnect (person) |
| `POST /login`, `POST /login/{attempt_id}` | Start and poll the sign-in (person) |
| `GET /repositories` | Repositories in every organization the account reaches |
| `GET /pull-requests?scope=&status=` | `scope` is `reviewing` (default), `created` or `all`; `status` is `active` (default), `completed`, `abandoned` or `all` |
| `GET /pull-requests/{organization}/{project}/{repository}/{id}` | One pull request with its threads, changed files and the caller's vote |
| `PUT …/{id}/vote` | The caller's vote: `10`, `5`, `0`, `-5` or `-10` |
| `POST …/{id}/threads` | A new comment, or a reply with `parentThreadId` |
| `GET /work-items?organization=&project=` | Work items assigned to the caller that are not `Closed` or `Removed` |
| `POST /work-items`, `PATCH /work-items/{id}` | Create a work item, or change its title, state, description or assignee |

Work items have routes but no page in the web app. The SDK wraps none of these
routes, so there is no `macro.azureDevOps`; an agent's code reaches the Azure
DevOps API through a connector.

Repositories and pull requests are read live from every organization. One that
fails is left out, and the pull request list names it in `failedOrganizations`.
The request fails only when every organization does.

### The repository provider

A session's repository is one URL, read in one place (`GitRepo::parse_url` in
`crates/ai/sessions/agent_egress/core/src/model.rs`). For Azure Repos it accepts
`https://dev.azure.com/{organization}/{project}/_git/{repository}` and the older
`https://{organization}.visualstudio.com/{project}/_git/{repository}`. A port,
credentials, a query or a fragment make it invalid. Azure DevOps Server on your
own host is not supported.

`GET /agent-repositories` lists GitHub's repositories and then Azure DevOps's. If
one provider fails, the other is still listed.
`GET /agent-repositories/branches?repoUrl=` lists the branches of one.

How a repository reaches an agent depends on where the agent runs:

| Agent | Repository |
| --- | --- |
| Cursor | The `repoUrl` the session is created with, which the person must be able to reach. Macro passes the URL to Cursor, which clones it with its own access, not through Macro |
| Macro's sandboxed coder | The deployment's `HARNESS_REPO_URL`, GitHub or Azure Repos, cloned through the egress proxy |
| A person's own machine | The machine's own checkout, started from `main`. Where `macrod` manages repositories (a Herdr agent) it can be a chosen `repoUrl`, but not one whose project or repository name needs URL encoding, such as a space. The machine uses its own git credentials, not Macro's |

### Git over the egress proxy

A sandbox holds only its session token. Its git remote is the proxy's `/git`
route, which names no repository: the proxy takes it from the session. It checks
that the session owner's account reaches the organization (remembered for five
minutes), then sends the request to `dev.azure.com` with the owner's access
token.

That token can write wherever the person can, so the proxy reads every push to
Azure Repos before it leaves (`agent_egress/core/src/git_push.rs`):

- A push may update only the session's working branch, and never the default
  branch.
- A session without a working branch may create exactly one new branch. That
  becomes its working branch (`agent_session.working_branch`), and if two pushes
  race, one wins.
- Deleting a branch, pushing a tag or other reference, a signed push and a
  compressed push are refused.
- The proxy reads at most 64 KiB to find the list of updates. The packfile is
  passed on unread.

A refused push answers 403 with the reason. Clones and fetches are not
inspected, and neither are GitHub pushes, which the GitHub App scopes.

### Agents and reviews

**Ask Macro** and **Start coding agent** on a pull request open a new
conversation with an unsent draft
(`apps/web/src/features/reviews-view/azure-devops/core/agent-context.ts`). The
draft carries the pull request's details, up to 50 changed files and 10 threads,
and the first 1,000 characters of the description and of each comment. An agent
can therefore answer without reaching Azure DevOps. A Cursor agent also starts
on the pull request's repository and source branch; other agents read them in
the draft.

Once the session exists, the app links it to the pull request with
`POST /agent-sessions/{id}/pull-requests`, and it is listed there under **Agent
sessions**. Links accept both URL forms above and are stored in the
`dev.azure.com` form.

### Limits

| | |
| --- | --- |
| Pull requests in a list | 200 per organization, no further pages |
| Changed files in a pull request | 2,000, by name only: there is no diff |
| A comment | 150,000 characters |
| Organization name; project or repository name; work item type | 50; 256; 128 characters |

Macro cannot complete, abandon or create a pull request, resolve a thread, or
start a comment on a line.

## Microsoft 365

The integration covers Microsoft Teams only. It does not touch mail, files or
calendars. In the app it is one row, **Microsoft Teams**, to connect and
disconnect; reading and sending happen through agents.

`/m365` routes:

| Route | What it does |
| --- | --- |
| `GET /`, `DELETE /` | Status; disconnect (person) |
| `POST /login`, `POST /login/{attemptId}` | Start and poll the sign-in (person) |
| `GET /teams`, `GET /teams/{teamId}/channels` | The account's teams and a team's channels |
| `GET /chats` | Its chats, most recent first, with members and the latest message |
| `GET /chats/{chatId}/messages` | A chat's messages, newest first |
| `GET /teams/{teamId}/channels/{channelId}/messages` | A channel's threads, latest activity first |
| `GET …/messages/{messageId}/replies` | The replies in a thread |
| `POST /messages` | Send to a channel, a thread or an existing chat |

In code an agent uses `macro.m365`: `teams()`, `chats()`, a channel's or chat's
`messages({ since })` and `send()`, and `reply()` on a message, which answers in
the same chat or thread. `fromMe` marks the account's own messages, so a routine
does not answer itself. Microsoft decides what the account can see, and a
message appears under the person's own name.

Macro asks Graph for `openid profile offline_access User.Read
Team.ReadBasic.All Channel.ReadBasic.All Chat.Read ChannelMessage.Read.All
ChannelMessage.Send ChatMessage.Send`. `ChannelMessage.Read.All` needs an
administrator's consent.

Limits:

- A read returns 20 messages by default and at most 200. It follows at most four
  pages of 50.
- The chat list returns 20 by default and at most 50. Teams and channels are one
  page.
- A message is text or Teams HTML, not empty, and at most 28,672 characters.
- Macro cannot start a chat, and it sends no attachments.

## AWS accounts

A connection is one of two kinds:

- **IAM Identity Center** (`sso`): a start URL and a region. It reaches every
  account and role assigned to the person.
- **Access key** (`accessKey`): an IAM key, checked with STS before it is stored,
  that may assume one role.

`/aws` routes:

| Route | What it does |
| --- | --- |
| `GET /connections` | The connections, each with a sign-in that is waiting, if any |
| `POST /connections/sso`, `POST /connections/access-key` | Add one (person) |
| `PUT /connections/{id}/access-key` | Replace a key (person) |
| `DELETE /connections/{id}` | Remove one (person) |
| `POST /connections/{id}/login`, `POST /login/{attemptId}` | Renew an Identity Center sign-in; poll any sign-in |
| `GET /connections/{id}/accounts` | The accounts and roles it reaches |
| `POST /connections/{id}/credentials` | Temporary credentials, in the AWS CLI's `credential_process` format |

Only temporary credentials leave the server. From an access key they last one
hour, and CloudTrail shows an assumed role's session as `macro-` and the
person's email. From Identity Center they last as long as AWS gives them. An
Identity Center request must name an account and a role. If AWS rejects a stored
key, the connection reads `invalidCredentials` and calls answer 409 until the
person replaces it.

There are three ways to use a connection:

- **In code:** `macro.aws.connections()`, `accounts()`, `credentials()` and
  `waitForSignIn()`. An ended sign-in throws `AwsSignInRequired` with the code to
  show. The last two are left out of the generated MCP tools: one returns
  secrets, the other waits for minutes.
- **On a computer:** `macro-aws`, from the SDK package, with `MACRO_API_KEY` set.
  `list` shows the connections. `configure` writes a profile for every account
  and role into `~/.aws/config`, in a block of its own; if a connection cannot be
  listed it changes nothing. `credentials` prints one set and caches it in
  `~/.macro/aws/cache` until five minutes before it expires. It waits up to ten
  minutes for a person to confirm a sign-in.
- **In a sandbox:** at start, the sandbox fetches `GET /aws/config` from the
  egress proxy and writes `~/.aws/config`, unless the agent wrote its own.
  Profiles are named `macro-<name>-<account>-<role>`, and each asks the proxy for
  credentials when used. The proxy serves `GET /aws/connections` and
  `POST /aws/connections/{id}/credentials` too. It gives credentials only in the
  owner's own turns.

A connection name has at most 64 characters.

## Azure accounts

A connection is a device-code sign-in to one Entra directory. The person gives a
name, the tenant id and, if they want, a subscription id.

The data model also has `servicePrincipal` and `managedIdentity` connections.
No route or page creates either, so today every connection is `deviceCode`.

`/azure` routes:

| Route | What it does |
| --- | --- |
| `GET /connections` | The connections, each with a sign-in that is waiting, if any |
| `POST /connections/device-code` | Add one (person) |
| `DELETE /connections/{id}` | Remove one (person) |
| `POST /connections/{id}/login`, `POST /login/{attemptId}` | Renew a sign-in; poll any sign-in |
| `GET /connections/{id}/accounts` | The subscriptions it reaches |
| `POST /connections/{id}/credentials` | A token for Azure Resource Manager and its expiry |

A token works for Azure Resource Manager (`https://management.azure.com/`) and
nothing else, and only in Azure's public cloud. Naming a subscription checks that
the connection reaches it. It does not narrow the token, which can do whatever
the person's Azure roles allow.

- **In code:** `macro.azure`, with the same four methods as `macro.aws` and
  `AzureSignInRequired`.
- **On a computer:** `macro-azure list` and
  `macro-azure credentials <connectionId> [--subscription <id>]`, with
  `MACRO_API_KEY` set. It keeps no cache and writes no profiles.
- **In a sandbox:** `IDENTITY_ENDPOINT` and `IDENTITY_HEADER` point at the
  proxy's `GET /azure/identity`, so an Azure SDK gets a token the way it would
  from an App Service managed identity. With one connection the proxy uses it.
  With several, the SDK must pass the connection's id as the managed identity
  client id. It answers only in the owner's own turns.
