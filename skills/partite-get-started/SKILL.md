---
name: partite-get-started
description: Install the Partite CLI and connect to local Mesh or Partite Cloud. Help the user get started with their own Partite goal.
---

# Set up Partite and help with a first Mesh

This skill is for a developer's coding assistant with terminal access. It does
not install skills on agents inside Mesh. It works without any other skill.

For setup concepts, consult [Getting Started](https://docs.partite.ai/getting-started/)
and [Models](https://docs.partite.ai/configuration-reference/models/). The local
references below contain the steps needed for this workflow.

## Installation and access

Use [installation and access](references/installation-and-access.md) to check
for `partite`, install it if needed, and verify access to the requested server
and organization. When the user asks for setup, keep the initial message and
progress updates focused on those checks. Report the CLI version, context,
and access result.

## After setup

For setup-only requests, give an open invitation after reporting the result. Use
this wording: “I can help you build your first Mesh or help with something
else you have in mind.” Then wait for the user to tell you their goal.

## Respond to a Mesh request

Use the relevant lesson when the user asks to build or run a Mesh. Read the
tutorial at that point.

- **Build a first Mesh.** Follow [first mesh](references/first-mesh.md) one
  lesson at a time through **Assemble the Mesh**. Agree on what the user
  wants to build before drafting the Agent and Mesh. Reuse suitable resources
  and give new resources lasting names. Keep the first Mesh to one Agent,
  one intent, and one default Model Profile.
- **Run a Mesh and inspect the result.** Use the
  [run lesson](references/first-mesh.md#6-run-and-inspect-the-result)
  with the confirmed Mesh, version number, intent, and test input.

Start each lesson with a short explanation of the entity or concept and a
link to its public documentation. Then show the proposed commands and ask
for one confirmation before running them. Check the result before offering
the next lesson. Assign a release label only if the user requests it.
Leave Routes unchanged.

## Execution rules

If mesh configuration commands fail on the removed GraphQL field `draftVersion`, inspect or save the mesh in the console. Use its mesh ID and numeric version for CLI runs. Read back the saved graph before retrying a write.

- Use an explicit context on server commands. Check for environment overrides.
- Prefer CLI commands over direct GraphQL during setup. Read command `--help`
  if the installed CLI differs from the examples.
- Keep Partite API keys and model provider credentials out of chat and tracked
  files. When the user needs to enter a Partite API key, give them the hidden
  terminal prompt from [installation and access](references/installation-and-access.md).
  Use an environment variable or secret input for model provider credentials.
- If a name is in use, use the resource if it meets the user's needs or agree
  on a different name. Keep existing resources intact.
- If a step partly succeeds, inspect server state before retrying. Keep the
  created IDs. Do not delete working resources as automatic cleanup.
- Model calls can incur charges. Use only the provider and scope the user chose.
  Do not enable background monitors during first-run setup.

## Completion

For any build lessons the user chose, report the resource names and IDs and
the saved Mesh version when available. If the user chose a run, report the
conversation ID, request ID, observed response, and a command to run again.
If the run could not complete, report the cause shown by the CLI or trace.
