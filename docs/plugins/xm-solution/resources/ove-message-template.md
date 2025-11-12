---
stoplight-id: txb5be375amq3
---

# EX Project Message Templates

## What is the EX Project Message Templates resource?

The *EX Project Message Templates* resource contains a set of messages that can be sent to participants of this EX Project.

<!-- theme: info -->

> **You can have at most 1 *EX Project Message Templates* resource per EX Project.**
>
> Any and all messages associated with that EX Project are consolidated into one resource.





## Context

The *EX Project Message Templates* resource will generate one field:

* `exProjectId`

The `exProjectId` will be the id of your *EX Project* and can be accessed with `<step.id>.exProjectId`.

## How to import an EX Project Message Templates resource into an XM Solution

### Using the XM Solution CLI

You can import an *EX Project Message Templates* resource along with its associated EX Project resources using the CLI import command.

To do this, follow these directions to [import an EX Project](./ove-ex-project.md#how-to-import-an-ex-project-resource-into-an-xm-solution).

Now you should have your EX Project and all of its dependencies downloaded into a `src/Resources_****` folder of your solution plugin. This will include an *EX Project Message Templates* resource if the EX Project has any messages.

## Solution Execution

*EX Project Message Templates* resources are created using a `"Create"` step or updated using an `"Update"` step in the Solution Execution file.

<!--
title: solutionExecution.json
lineNumbers: true
-->

```json
{
  "id": "Messages",
  "type": "Create",
  "dependencies": [
    "EXProject"
  ],
  "config": {
    "apiVersion": "exprojectmessagetemplates.v1",
    "templateFilePath": "Resources/Messages.json",
    "transformationFilePath": "Resources/interpolate.js"
  }
}
```

The current `apiVersion` for *EX Project Message Templates* resources is `"exprojectmessagetemplates.v1"`.

## Common / Required changes

*EX Project Message Templates* resources will need their `exProjectId` field replaced with `"{{ $.EXProjectStep.id }}"` where `EXProjectStep` is the id of the *EX Project* step that this *EX Project Message Templates* resource depends on.


