# Agent session log

An agent session is stored as the protocol frames exchanged with its runtime, in
`agent_session_log`. The web app builds the transcript from those frames with the
same fold the server uses, compiled to WebAssembly. A long session has thousands
of frames, so the app opens it on its latest turns and loads the rest when asked,
and a read of the whole log leaves out what the fold never uses.

A **turn** here starts at a `session/prompt` frame.

## Where things are

| Part | Where |
| --- | --- |
| Trimming | `crates/ai/folds/agent_fold/core/src/fold/compact.rs` |
| Numbering of a window's turns | `crates/ai/folds/agent_fold/core/src/ingestion.rs` |
| Reading whole logs, windows and stored trims | `crates/ai/sessions/agent_session/outbound/src/postgres.rs` |
| The GraphQL `log` field | `crates/graphql/complete_graph/src/edges.rs` |
| The log query and its cache | `apps/web/src/lib/queries/agent-session/log.ts` |
| The open session: window, older turns, jumps | `apps/web/src/lib/core/agent-session/AgentSession.ts` |
| The transcript | `apps/web/src/features/block-agent/component/Transcript.tsx` |

## Reading the log

| Read | Returns |
| --- | --- |
| GraphQL `agentSession.log(turns, before)` | A window of turns, or the whole log |
| `GET /agent-sessions/{id}/log` | The whole log, trimmed |
| `GET /agent-sessions/{id}/log/folded` | Messages folded on the server, from the stored frames |

Every read starts at the session's effective history. That is the last successful
load, unless the session has trusted notifications; then it is the first frame.

### Window arguments

| Argument | Meaning | Default |
| --- | --- | --- |
| `turns` | How many turns to return | Absent or `0`: the whole log, and `before` is ignored |
| `before` | `{createdAt, id}`: return the turns that end just before this frame | The end of the log |

`olderFrom` in the answer is the first turn's prompt. Send it back unchanged as
`before` to get the turns before it. It is `null` when nothing older holds a turn.
A `before` that is not a timestamp and a UUID is an error.

The web app opens a session with `turns: 2` (`OPEN_TURNS`) and loads older
history three turns at a time (`OLDER_TURNS`).

### What a window holds

Every frame from its first prompt to its end, and the earlier frames that carry
the session's state:

- the newest `initialize`, `session/new`, `session/load`, `session/resume` and
  `session/set_config_option` request, each with its answer
- every earlier update of the title or of the slash commands
- the newest runtime lifecycle event

So the turns fold with the model and options they ran with. Partial indexes find
these frames and the cut without reading the whole log
(migration `20261215150000_agent_session_log_window_indexes.sql`).

A log with a `session/load` before the window's end is returned whole. A load
replaces the history before it and restarts the turn numbers, so a part of such a
log cannot be folded alone.

## Trimmed payloads

`compact_log` folds the log and removes what that fold shows is never read:

- `rawOutput` and `content` on the updates of a terminal call. Each update repeats
  the output so far, while the terminal reads its command and `_meta`.
- `configOptions` lists that a later list replaced. The list is emptied; the frame
  stays.

No frame is dropped, and the trimmed log folds to the same messages and metadata.
Frames held back during a load are left whole, because the load may still use them.

### Stored trims

`agent_session_log_compacted` keeps the trimmed content of a frame. The frame in
`agent_session_log` never changes, so the agent's own history is complete. A
stored trim is written once, never updated, and deleted with its frame.

Only a read of the whole log trims and stores: the REST log, a routine reading
its session, or GraphQL without `turns`. It trims the frames that have no stored
trim yet. A window returns stored trims where there are any and other frames as
they were logged. It stores nothing, because a part of the log cannot tell which
frames are superseded.

## Opening a session

1. The app subscribes to new frames (`agentSessionLogAppended`), then sends the
   query, so nothing logged in between is lost.
2. If the local cache has the session, its window is shown first. The fetched
   window replaces it.
3. New frames fold on top. They are written to the cached window after the stream
   has been quiet for five seconds.

Older blocks always come from the network. A refetch, after a
reconnect or a gap in the subscription, asks for as many turns as the app already
holds, so the transcript does not shrink.

### Turn numbers

Model changes, stops and replays also use up turn numbers, so a window cannot know
the real number of its turns. The app numbers them from 1,000,000. When an older
block is added in front, the turns already shown keep their numbers and the list
does not jump. Only a fold of the whole log gives the real numbers.

### Loading older turns

Scrolling near the top loads the next block. Requests made while one is loading
share it. None starts before the first fetch has arrived or during a refetch.
A block that fails to load changes nothing; scrolling up again retries.

### Jumping to a turn

Links, search results and notifications name a turn by its real number. To follow
one, the app waits for any refetch, loads block after block to the start of the
log, and folds the whole log once. The transcript is laid out after that, starting
at the linked message. If a block fails, the transcript opens with the turns it
has.

In a session opened on a window, the cost of a jump therefore grows with the
length of the log, even for a recent turn.

## Delegated subagents

The delegating call can be outside the window while the subagent still runs.
`log.hasSubagentRuns` says whether the session has any child session, wherever the
call is. The app starts asking for the session's subagents when that is true, or
when a loaded turn shows one. The server looks it up only when the field is
requested.

The row of a subagent call says where the work stands:

| State | Shown when |
| --- | --- |
| **Running** | The call is pending or running |
| **In background** | A background subagent was started and has not reported back |
| **Done**, or its tool count and time | It reported back, or the call ended without a report |
| **Failed** | Its result has an error |
| **Stopped** | The turn ended while the call was still open |

The row also shows the child session's id and its model, when the runtime reports
them (`apps/web/src/features/block-agent/component/parts/SubagentToolCall.tsx`).
