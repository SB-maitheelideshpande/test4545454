---
stoplight-id: s53yklktsayse
---

# Program

## What is a Program

*Programs* are a means of organizing different related projects in one container. The key difference between programs and folders is that programs come with guidance and a means of sharing the entire program with your colleagues. For more information on programs, check out [this Qualtrics support page](https://www.qualtrics.com/support/website-app-feedback/dx-programs/digital-experience-programs/)





## Context

The *Program* resource will generate one field:

* `programId`

The `programId` will be your *Program's* id, and it can be accessed with `<step.id>.programId` or `<step.id>.id`.

## Solution Execution

*Program* resources are created using a `"Create"` step.

<!--
title: solutionExecution.json
lineNumbers: true
-->

```json
{
  "id": "MyProgram",
  "type": "Create",
  "config": {
    "apiVersion": "program.v0",
    "templateFilePath": "Resources/program.json",
    "transformationFilePath": "Resources/interpolate.js"
  },
  "dependencies": [
    "survey",
    "vocalize"
  ]
}
```

The current `apiVersion` for *Program* is `"program.v0"`.

<!-- theme: info -->

> **Make sure every project that will be included in the Program is listed in the dependency array**
>
> The projects need to be created first so that we have an existing ID to link to the Program

The resource body will always look similar to this:

<!--
title: program.json
lineNumbers: true
-->

```json
{
  "name": "{{ $.setup.answers.title }}",
  "productLine": "PX",
  "type": "ProductTesting",
  "projects": [
    {
      "id": "{{ $.survey.id }}",
      "type": "basicSurvey",
      "definedOrder": 1
    },
    {
      "id": "{{ $.vocproject.id }}",
      "type": "vocalize",
      "definedOrder": 2
    }
  ]
}
```

<!-- theme: info -->

> **Do NOT manually set the name**
>
> The `name` field will not be translated, because it's recommended that the program name always be provided by the user. You should ask the user to input their program name in the [Setup Assistant](../Configuration%20Details/setup-assistant.md), and use that value for the name in this resource.

### Program Configuration

| Program Fields | Required | Value                                              | Description                                           |
|----------------|----------|----------------------------------------------------|-------------------------------------------------------|
| `name`         | true     | string                                             | The name of the program from a setup assistant answer |
| `productLine`  | true     | string: `CORE`, `CX`, `EX`, `BX`, `PX`             | The product line of the program                       |
| `type`         | true     | string: View list [here](#supported-project-types) | The type of program                                   |
| `projects`     | false    | []Object: `project` object table below             | The projects within the program                       |

### Project Configuration

| Project Fields | Required | Value                                              | Description                                  |
|----------------|----------|----------------------------------------------------|----------------------------------------------|
| `id`           | true     | string                                             | The id of the project                        |
| `type`         | true     | string: View list [here](#supported-program-types) | The type of the project                      |
| `definedOrder` | false    | int                                                | The order of the project in the program view |

### Supported Project Types

* `basicSurvey`
* `BrandLiftPremium`
* `siteIntercept`
* `maxDiff`
* `conjoint`
* `featureRequest`
* `productTesting`
* `importedData`
* `brandTracker`
* `employeePulse`
* `threeSixty`
* `employeeEngagement`
* `employeeAdHoc`
* `employeeLifecycle`
* `vocalize`
* `vocalizeDashboard`
* `OnlineReputation`
* `XMProject`

### Supported Program Types

* `dx`
* `GlobalBrandTracker`
* `CandidateExperience`
* `XMProgram`
* `ConceptTesting`
* `FollowUpDetails`
* `DigitalJourneyOptimization`
* `DigitalSupportOptimization`
* `DigitalXMSolutionForGovernment`
* `InAppUXOptimization`
* `WebUXOptimization`
* `PatientExperience`
* `IBMEmployeeXMforIT`
* `VaccinationStatusManager`
* `AudienceManagement`
* `ZeroPartyData`
* `FrequentPulse`
* `ServiceDesk`
* `HiringManager`
* `BaseProgram`
* `RetailBankingSolution`
* `ProductTesting`

## Actions

[Actions](../Configuration%20Details/solution-execution.md#action) are additional operations you can perform after a resource is created, and there is one associated with the *Program* resource. To include an action, your solution execution steps might look like this:

```json5
[
  // ...
  {
    "id": "MyProgram",
    "type": "Create",
    "config": {
      "apiVersion": "program.v0",
      "templateFilePath": "Resources/program.json",
      "transformationFilePath": "Resources/interpolate.js"
    },
    "dependencies": [
      "survey",
      "vocalize"
    ]
  },
  {
    "id": "metadata",
    "type": "Action",
    "dependencies": ["MyProgram"],
    "config": {
      "apiVersion": "program.v0",
      "actionName": "programmetadata",
      "templateFilePath": "Resources/programmeta.json",
      "transformationFilePath": "Resources/interpolate.js"
    }
  }
]
```

### Program Metadata

The `programmetadata` action will add metadata to your program. It is intended to be a generic key/value pair, you can use the following example as a starting point:

```json5
{
  "programId": "{{ $.MyProgram.id }}",
  "metadataKey": "overview-dx-settings",
  "data": {
    "watchList": {
      "survey": [
        {
          "type": "survey",
          "id": "{{ $.survey.id }}"
        },
        {
          "type": "survey",
          "id": "{{ $.survey2.id }}"
        }
      ],
    }
  }
}
```


