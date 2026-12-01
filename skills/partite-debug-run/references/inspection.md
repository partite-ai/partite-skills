# Inspect state and traces

Use actual IDs and the established context. These commands are read-only:

```sh
partite --context cloud conversation get CONVERSATION_ID -o json
partite --context cloud conversation requests CONVERSATION_ID -o json
partite --context cloud conversation events CONVERSATION_ID REQUEST_ID -o json
partite --context cloud conversation response CONVERSATION_ID REQUEST_ID -o json
partite --context cloud conversation task get CONVERSATION_ID REQUEST_ID -o json
partite --context cloud trace get CONVERSATION_ID -o json
partite --context cloud trace request get CONVERSATION_ID REQUEST_ID -o json
```

`trace get` accepts a trace ID, conversation ID, or external conversation ID. It
returns trace metadata, optional cost, and all request summaries. Each summary
has a zero-based `index`, `id` (trace request ID), and `request_id` (runtime
request ID), plus status and any recorded duration, cost, and token counts.
Missing token fields mean no value was recorded; reported totals can be partial.

Use `trace request get` to inspect one request's hops, messages, model calls,
and tool calls. Its second argument accepts a summary index, trace request ID,
or runtime request ID. Use runtime request IDs for conversation endpoints and
trace request IDs for evaluation filters. Inspect hop nesting rather than
assuming array order alone proves causality. For human-readable output, use
`--full` on `trace request get` to include complete long text and prompts.

When searching:

```sh
partite --context cloud trace list --mesh support --since 1d -o json
partite --context cloud mesh versions support -o json
partite --context cloud mesh version get support v1 -o json
```

`trace list` returns a `request_count` and optional trace cost for each trace.
Its `--status` filter accepts `active`, `cancelled`, `complete`, and `failed`;
these differ from conversation request states such as `running`, `waiting`,
`completed`, `failed`, and `cancelled`.

## Read the symptom

| Evidence | Next check |
|---|---|
| CLI exit 3 or 4 | Authentication, selected organization, scopes, and environment overrides |
| Invalid input or schema error | Intent schema from the conversation's selected version |
| Missing resource | Context URL, IDs, selected version, and retained resources |
| `waiting` or CLI exit 9 | Task kind and response schema; distinguish input from tool approval |
| CLI exit 10 | Existing request state; the client deadline does not cancel server work |
| Provider error | Selected Model Profile, provider credential presence, supported model parameters |
| Tool error | Tool arguments, connection state, filters, and access decision |
| Wrong answer | Actual input, selected Agent version, instructions, tool outputs, response schema |
| No trace | Trace access and whether conversation tracing was disabled |

CLI exit codes: 0 success; 1 general error; 2 usage or confirmation needed;
3 authentication; 4 permission; 5 not found; 6 conflict; 7 mesh request failed;
8 mesh request cancelled; 9 waiting for task; 10 wait timeout; 130 interrupted.
With `-o json`, CLI errors on stderr have an `error` object containing message,
code, hint, and optional param. Do not confuse this wrapper with REST problem
responses or a failed runtime request's `error` field.

Use `conversation response ... --wait --timeout 1m -o json` to wait within a
bounded interval when requested. Use `conversation events ... --follow` only
when live observation is needed. An interrupt can stop following without
cancelling the server request.

## Repair boundaries

Task completion, task cancellation, request cancellation, resource updates, and
replays are mutations. Do not perform them merely to inspect state. If a repair
was requested, use `conversation task complete --help` and the observed
`response_schema` before submitting an answer. Keep the user's approval decision
separate from technical JSON validation.

An Agent edit creates a version but does not automatically select it in the
mesh draft. Inspect pins and use `mesh set-agent-version` for an intended update.
Published mesh versions and existing conversations do not change when a draft
is edited. Report a draft-only fix as a draft-only fix.
