# Build and run a first Mesh through the CLI

Guide the user through one lesson at a time. Start by explaining the entity or
concept and sharing the lesson's public documentation link. Use the explanation
in this guide. If `partite-concepts` is available, consult it when more context
would help the user understand how the entity fits into their Mesh.

Then explain the choices and show the commands and any files to be written.
Ask for one confirmation for the whole lesson, then run the commands in order
and check each result. If a result requires different commands, explain the
change and confirm the revised commands first.

On every server command, set `CONTEXT` to the verified context. In Cloud, also
verify the organization. Carry the confirmed names and the IDs returned by the
CLI through the lessons. If a step partly succeeds, read back the resources
before retrying and keep the IDs of any resources already saved. Look up a
resource by its confirmed name if the create result did not return its ID.

## Prepare

A CLI context selects the server and how the CLI authenticates to it.
You can learn more about [CLI contexts](https://docs.partite.ai/cli/#contexts).

Use [installation and access](installation-and-access.md) to establish the
effective destination, including environment overrides. Agree on the project
directory before writing any files. Review the resources available for reuse:

```sh
partite --context "$CONTEXT" model-provider list -o json
partite --context "$CONTEXT" model-profile list -o json
partite --context "$CONTEXT" model-set list -o json
partite --context "$CONTEXT" agent list -o json
partite --context "$CONTEXT" mesh list -o json
```

An empty list means no resources. An access error means the assistant cannot
inspect them. If a suitable Model Set already exists, explain which Profile it
uses by default and which Provider backs that Profile. Confirm reuse and go to
**Choose a Mesh idea**. Otherwise, reuse any suitable Provider or Profile and
create only the missing resources.

Use names that the user can keep in production. Identify the provider account
or purpose, name the profile for the model or its role, and name the set for
the workload it serves. Name the Agent and Mesh for the task they perform.
If a name is in use, check whether that resource fits before proposing another
name.

## 1. Connect a Model Provider

A Model Provider connects Partite to an inference service and stores its
connection settings. You can learn more about [Model Providers](https://docs.partite.ai/configuration-reference/models/providers/).

Confirm the provider type, name, and credential source. Use
`model-provider create --help` and `model-provider capabilities TYPE -o json`
to check the selected provider's requirements. Use an environment variable
or the CLI's secret input for credentials.

For example, if the user chose Anthropic and set `ANTHROPIC_API_KEY`:

```sh
partite --context "$CONTEXT" model-provider create "$PROVIDER_NAME" --type anthropic --api-key-env ANTHROPIC_API_KEY -o json
partite --context "$CONTEXT" model-provider models "$PROVIDER_ID" -o json
```

Set `PROVIDER_ID` from the saved or reused Provider. Check the returned model
list before choosing a Profile. For another provider, use its type and
credential method. After creation in Cloud, offer the Provider edit page.

## 2. Select a Model Profile

A Model Profile selects a model from the Provider and stores its settings.
You can learn more about [adding a Model Profile](https://docs.partite.ai/configuration-reference/models/providers/#adding-a-model-profile).

Choose one available model for the first run. Confirm the Profile name, model
ID, and any settings the model needs. Use only settings supported by that
provider and model.

```sh
partite --context "$CONTEXT" model-profile create "$PROFILE_NAME" --provider "$PROVIDER_ID" --model "$MODEL_ID" -o json
```

Check the saved Provider and model references. The first Mesh request will
verify that the Profile can run. After creation in Cloud, offer the owning
Provider's edit page and direct the user to **Model profiles**.

## 3. Choose a default in a Model Set

A Model Set tells the Mesh which Profile to use for a request. Its default
applies when no rule matches. You can learn more about [Model Sets](https://docs.partite.ai/configuration-reference/models/sets/).

For a new Set, confirm the name and use the selected Profile as its single
default. A Set can add rules for tags and complexity after the first
successful run.

```sh
partite --context "$CONTEXT" model-set create "$SET_NAME" --default "$PROVIDER_NAME/$PROFILE_NAME" -o json
```

Use the exact saved Provider and Profile names. Check that
`default_model_profile` refers to the intended Profile and record the Model
Set ID. After creation in Cloud, offer its edit page.

## Choose a Mesh idea

The first Mesh uses one Agent to handle one kind of request. You can learn
more about [building your first Mesh](https://docs.partite.ai/getting-started/).

Start with the user's idea if they have one. Otherwise, suggest issue triage
as one example and invite the user's own idea.

“For example, we could build a Mesh that triages bug reports. What would you
like your first Mesh to do?”

The issue triage example uses one Agent and one intent. It accepts a short
bug report and returns a summary, a possible cause, and a next step. If the
user wants to build something else, agree on one task the Agent can complete
in one request.
Adapt the task instructions, input schema, response schema, and test input
to the idea before showing the commands.

## 4. Define the Agent

An Agent performs a task. Its instructions tell it what to do, and its input
schema describes the data it receives. Model complexity can help a Model Set
choose a Profile when rules are added. You can learn more about [Agents](https://docs.partite.ai/configuration-reference/agents/).

Show the proposed `agent.yaml` and command together for confirmation. This
example uses issue triage. Use the name the user approves.

```yaml
name: issue-triage
description: Summarizes a bug report and suggests a next step
task_instructions: >-
  Read the bug report and return the triage response. Summarize the symptom,
  describe a possible cause supported by the report, and suggest one next
  step. If the cause is uncertain, say what is uncertain and suggest a
  check that can help confirm it.
model_complexity: MEDIUM
input_message_type:
  type: object
  properties:
    issueText:
      type: string
      description: The bug report to triage
    environment:
      type: string
      description: Where the problem occurred, if known
  required: [issueText]
  additionalProperties: false
```

```sh
partite --context "$CONTEXT" agent create -f agent.yaml -o json
```

Run from the agreed project directory. If the file name is in use, show the
proposed change or use a different path. Record the saved Agent ID. If the
user chose to reuse an Agent, check its task and input schema before using
its ID. After creation in Cloud, offer its edit page.

## 5. Assemble the Mesh

A Mesh connects one or more Agents and selects a Model Set. An intent is a
named entry point that directs a request to an Agent version. The CLI calls
it an input in the Mesh YAML. The Agent's input schema defines what callers
send, and the intent's response defines what the Mesh can return. You can
learn more about [Mesh configuration](https://docs.partite.ai/configuration-reference/meshes/).

Show the proposed `mesh.yaml` and command together for confirmation. Replace
`MODEL_SET_ID` and `AGENT_ID` in the file with the selected IDs. Use the Mesh
name the user approves.

```yaml
name: bug-report-triage
description: Triages an incoming bug report
model_set_id: MODEL_SET_ID
inputs:
  - name: analyzeIssue
    agent_id: AGENT_ID
    responses:
      - name: triage
        description: The symptom, a possible cause, and one next step
        message_type:
          type: object
          properties:
            summary:
              type: string
              description: A short summary of the reported symptom
            probableCause:
              type: string
              description: A possible cause and any important uncertainty
            nextStep:
              type: string
              description: One action to investigate or resolve the issue
          required: [summary, probableCause, nextStep]
          additionalProperties: false
links: []
```

```sh
partite --context "$CONTEXT" mesh create -f mesh.yaml -o json
partite --context "$CONTEXT" mesh version get "$VERSION_ID" -o json
```

Set `MESH_ID` and `VERSION_ID` from the create result's `id` and
`latest_version_id`. Check the saved `model_set_id`, `inputs[].agent_id`,
and intent. Take `VERSION` from the version result's numeric `ordinal`.
When resuming after an interrupted create, use
`partite --context "$CONTEXT" mesh get "$MESH_REF" -o json` to read back the
graph by ID or confirmed name. Check that it matches the confirmed graph
before using its version ID. If the CLI cannot read the saved version, use
the console where available to verify the graph, Mesh ID, and ordinal before
running it.

After creation in Cloud, offer the Mesh edit page. If the user makes edits
there, confirm which saved version to test and check that version's graph.

## 6. Run and inspect the result

A request sends input to an intent on a saved Mesh version. A trace shows
how the Agent and model handled that request. You can learn more about
[running a Mesh](https://docs.partite.ai/cli/#run-a-mesh) and [reading traces](https://docs.partite.ai/configuration-reference/observability/traces/).

Show the test request and explain what a correct response should contain.
Confirm the saved version, intent, and input together. For issue triage, use
a report with a clear symptom:

```sh
partite --context "$CONTEXT" --no-input run "$MESH_ID" --version "$VERSION" --intent analyzeIssue --input '{"issueText":"The CSV export stays on Loading for reports with more than 1000 rows. The same export finishes for smaller reports.","environment":"Web app, Chrome"}' -o json
partite --context "$CONTEXT" trace get "$CONVERSATION_ID" -o json
partite --context "$CONTEXT" trace request get "$CONVERSATION_ID" "$REQUEST_ID" -o json
```

Take `CONVERSATION_ID` and `REQUEST_ID` from the run result. Verify
`status: complete` and check the actual answer. For issue triage, the response
should describe the symptom, qualify the possible cause, and suggest one
next step. Show how the trace connects the request to the Agent and model call.

If the command returns a task (exit 9), inspect it and leave approval to the
user. Exit 10 means the wait expired. Inspect the existing request before
starting another run. Stop after a model error and explain what the trace shows
before proposing another request.

## Offer Cloud edit pages after creation

The CLI's `view` command gets the URL of a resource in the Partite web app.
You can learn more about [CLI resource commands](https://docs.partite.ai/cli/#commands).

Use this step only when the verified destination is Partite Cloud. For a
new Model Provider, Model Set, Agent, or Mesh, set `RESOURCE` to
`model-provider`, `model-set`, `agent`, or `mesh` and `ID` to the returned
resource ID. For a new Model Profile, use `model-provider` with the owning
Provider ID. The current CLI exposes Profile editing under **Model profiles**
on that page.

```sh
partite --context "$CONTEXT" --no-input "$RESOURCE" view "$ID"
```

Show the URL and ask whether the user wants the assistant to open it. If the
user agrees, run the following command in an interactive terminal. The CLI
attempts to open the default browser.

```sh
partite --context "$CONTEXT" "$RESOURCE" view "$ID"
```

If there is no interactive terminal, leave the user with the URL. If the
installed CLI cannot return an edit URL, explain the limitation and continue
the tutorial with the verified resource. Skip this step in local contexts.

## Optional release label

A release label gives a name to an existing saved Mesh version. You can
learn more about [Mesh versions and labels](https://docs.partite.ai/configuration-reference/meshes/#versioning--labels).

If the user requests a release label, check which version the requested label
selects and whether the tested version already has a label. Confirm the label
change and its effect before applying it. On CLI versions that support
`mesh label`, use:

```sh
partite --context "$CONTEXT" mesh label "$MESH_ID" "$LABEL" --version "$VERSION" -o json
partite --context "$CONTEXT" --no-input run "$MESH_ID" --label "$LABEL" --intent "$INTENT" --input "$INPUT_JSON" -o json
```

Use the same confirmed intent and test input in a new conversation to verify
the label. Leave Routes unchanged.
