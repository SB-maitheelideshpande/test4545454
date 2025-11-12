---
stoplight-id: 71mfzaosltgw0
---

# Workflow

## What is a Workflow

The *Workflow* resource is a resource that bundles a trigger, tasks, and controls (similar to *if* statements) inside of a single file. The *trigger* initiates the *tasks*, following the flow of the *controls*.

For example, a trigger may be executed by a completion of a survey, which will initiate the task of sending an email if the control logic evaluates to true.





## Context

The *Workflow* resource will generate two fields:

* `id`
* `workspaceId`

The `id` will be your *Workflow's* id (`WF__***`) and can be accessed with `<step.id>.id`.
The `workspaceId` is the workspace identifier for this workflow. This is usually a *Survey* id (`SV_***`) or
an *Outcome* id (`OC_***`) and can be called with `<step.id>.workspaceId`.

## How to import it into an XM Solution

### Using the XM Solution CLI

You can import a *Workflow* resource along with its associated *Survey* using the CLI import command as long as the imported *Survey* is linked to the *Workflow*.

Start by running the following command:

```shell
solution import
```

Next, a project category list should be displayed.

Select *"basicSurvey"* to view all potential *Surveys* to import:

```shell
1. AgileVideoDiscovery
2. BrandTracker
3...
11. basicSurvey
12...
```

Then a list of all your basic *Survey* projects will render, and you can select one to import.

```shell
1. [basicSurvey] Survey1
2. [basicSurvey] Survey2
3. [basicSurvey] Survey3
4...
```

Now you should have your *Survey* project and all of its dependencies downloaded into a `src/Resources_****` folder of your solution plugin. This will include any *Workflow* resources that are attached to your *Survey* project.

## Solution Execution

*Workflow* resources are created using a `"Create"` step in the Solution Execution file.

<!--
title: solutionExecution.json
lineNumbers: true
-->

```json
{
  "id": "workflow",
  "type": "Create",
  "config": {
    "apiVersion": "workflow.v1",
    "templateFilePath": "Resources_ab12/workflow.json",
    "transformationFilePath": "Resources_ab12/modifyWorkflow.js"
  },
  "dependencies": [
    "survey"
  ]
}
```

The current `apiVersion` for *Workflow* resources is `"workflow.v1"`.

## Common / Required changes

The main changes that *Workflows* will require are updating the `contextId` fields to be replaced with the proper id. We recommend that you use a transformation JavaScript file to accomplish this.

Inside of your `src/Resources_****` folder, create a new file named something like `modifyWorkflow.js` and add the following code:

<!--
title: modifyWorkflow.js
lineNumbers: false
-->

```javascript
import { interpolate } from "@qualtrics/solution-utils";

function main(workflow, context) {
  // Use the origin context if available, otherwise use the id from the survey created for this solution
  let contextId = context.origin?.workflows?.contextId ? context.origin.workflows.contextId : context.survey.id

  // Add a new variable to the context, so interpolate has access to it
  context.custom = {}
  context.custom.contextId = contextId

  // Add any other logic you may want here

  // Run interpolate
  workflow = interpolate(workflow, context)

  // Return the workflow
  return workflow
}

export default main
```

This will add a new variable to the context inside `context.custom.contextId`, which can be used inside the resource.

*Workflow* resources will need their `contextId` and `workspaceId` fields replaced with `{{ $.custom.contextId }}`. This fields will most likely originally look like `{{template_caller_defined_context_id}}`

<!-- theme: info -->
> **Transformation Syntax**
>
> Notice the syntax used to reference resource fields you intend to replace during transformation, such as `{{ $.custom.contextId }}`. This bracket notation should be stripped out during the transformation step and replaced with a real value that would exist on the context at that time (in this case, `context.custom.contextId`).
>
> The best way to do this is to run the `interpolate` function on each resource in its corresponding transformation file. This function is available as a part of the `@qualtrics/solution-utils` package.

*Workflow* resources will also have other fields which value match the pattern `{{template_caller_defined_*}}`. Remember that it has "*caller*" in it, not "*template*". These are fields you'll want to update with the information you want, like name of the *workflow*, or the name of the *control* branch.

<!-- theme: warning -->
> **Be Careful Updating Fields**
>
> Make sure you **only** update the fields which value have `caller_defined` in it. This is a pattern that will be used to identify fields that need to be replaced.
>
> The fields containing `template_defined` should be left like that, as those will be replaced with the proper values when the *workflow* is created.


