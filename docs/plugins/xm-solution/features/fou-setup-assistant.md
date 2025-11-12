---
stoplight-id: tpmr1beli8nlq
---

# Setup Assistant

The setup assistant is a form you can build and use in *XM Solutions* to collect user input and customize a Solution
accordingly.





For example, maybe you want to let users of your Solution to choose whether they want to use a particular question or question block in the survey. A Setup Assistant can ask them that question, then your solution can remove that question or not depending on how the user answers the question.

## Prerequisites

Before starting, you should have some basic familiarity with XM Solutions by completing these pre-requisites:

* Complete the [Quick Start guide](../qui-xm-solution.md) for XM Solutions.
* Read the [Deep Dive](../fou-xm-solution.md) for XM Solutions.

## How to access the Setup Assistant Creator

Setup Assistant forms are made by using the Setup Assistant Creator.

To launch the Creator using the CLI, use this command:

<!--
title: shell MacOS
lineNumbers: true
-->

```shell
solution editor --setupAssistant
```

Once you've launched the editor, you'll be asked to start from scratch or choose a file as your starting point. If you already have a setup assistant form, or you've started from a template that has one, you should upload your existing file. Otherwise, start from scratch.

<!-- theme: warning -->
> **The editor does not save your data.**
>
> You need to download your file when you're done working on it.

## Using the Setup Assistant Creator

To use the creator, you drag the things you'd like to use from the list on the left onto the canvas in the center. Once something has been added to the canvas, you can click the edit button to customize it.

### Elements vs Questions vs Widgets

The sidebar on the left has three types of things that you can drag onto the canvas. They are:

1. Widgets
2. Elements
3. Questions

Widgets are information blocks that can be placed in the sidebar to the right of the canvas. Elements and Questions can be placed in the main canvas area. Elements are purely informational, and questions collect input from the end user.

### Target variables and scope

When you edit questions, you will be asked to provide the target variable and scope for that question. The target variable defines the variable name you will use to access the question answers later. The scope determines where the answer will be available to you. The scope options are:

* Exported: The variable will be available on the [Solution context](./fou-context.md). You can use it in any of the script
  elements in your XM Solution.
* Form: The variable will be available to use in the display logic for all questions in the Setup Assistant.
* Page: This option is the same as "Form", except the variable will only be available to questions on the same page.

If you've selected the "Exported" scope, you can access the variable in JavaScript by using

<!--
title: Accessing answers example
lineNumbers: true
-->

```javascript
context.setup.answers.variableName
```

### Display Logic

Display logic can be added to questions, so they will only appear to the end user if the display logic conditions are met. This is useful for asking follow-up questions. For example, you could have a question asking if the user would like to include demographics questions in their survey. If they say yes, you could include more questions to see which demographics questions they would like to ask.

### Repeating Groups

Repeating group is a question unlike all the other questions. It will repeat a group of questions to the user. You can drag questions straight into the repeating group question on the canvas of the page. Repeating groups are useful if you want to ask the same questions about a series of items. For example, if you were running a product study. You could allow users to test as many products as they want by using a repeating group.

## Including Setup Assistant in a Solution

Once you're done editing your Setup Assistant form, you need to download it, put it in your plugin's *src* folder and put the file path in the Solution Execution file. The `setup` step is required for the Solution Execution file. It will look something like this:

<!--
title: solutionExecution.json
lineNumbers: true
-->

```json
{
  "setup": {
    "formFilePath": "path/to/your/file"
  },
  "steps": {
    ...
  }
}
```

### Types of Questions

Here are some of the different types of questions that can be included in your solution. The different types will require different configuration options, so make sure you understand what type of question you require.

#### Text questions

Text questions are questions where `element.configuration.type` is `Text`. Text questions prompt the user for typed input which can be configured to accept either alphabetic or numeric answers.

If `element.configuration.options.numeric` is `false`, the answer must be a `string`.

If `element.configuration.options.maxLength` is defined, the answer must have a character count of `maxLength` or less (even if `element.configuration.options.numeric` is `true`).

If `element.configuration.options.numeric` is `true`, the answer must be an `int` or a `float`.

If `element.configuration.options.max` and/or `element.configuration.options.min` is defined, the answer must be `numeric` and less than or equal to max and/or greater than or equal to min.

For example, consider the following Setup Assistant numeric text question:

<!--
title: textNumericSetupAssistant.json
lineNumbers: true
-->

```json
{
  "elementId": "textVariable",
  "type": "question",
  "configuration": {
    "prompt": "Enter your answer",
    "required": true,
    "options": {
      "numeric": true,
      "multiline": false,
      "placeholder": "",
      "min": 100,
      "max": 500,
      "maxLength": 5
    },
    "type": "Text"
  }
}
```

The following would be a valid answer:

<!--
title: textNumericAnswer.json
lineNumbers: true
-->

```json
{
  "setup": {
    "answers": {
      "textVariable": 150
    }
  }
}
```

Similarly, consider the following Setup Assistant string text question. Note that the answer will require a string as its answer because `element.configuration.options.numeric` is `false`:

<!--
title: textStringSetupAssistant.json
lineNumbers: true
-->

```json
{
  "elementId": "textVariable",
  "type": "question",
  "configuration": {
    "type": "Text",
    "prompt": "Enter your answer",
    "required": true,
    "options": {
      "numeric": false,
      "multiline": false,
      "placeholder": "",
      "maxLength": 15
    }
  }
}
```

The following would be a valid answer:

<!--
title: textStringAnswer.json
lineNumbers: true
-->

```json
{
  "setup": {
    "answers": {
      "textVariable": "Test Answer"
    }
  }
}
```

#### Checkbox questions

Checkbox questions are questions where `element.configuration.type` is `Checkbox`. Checkbox questions prompt the user to check or uncheck a checkbox and must be a `boolean` value. If `element.configuration.required` is `true`, the answer must be `true`.

For example, consider the following Setup Assistant checkbox question:

<!--
title: checkboxSetupAssistant.json
lineNumbers: true
-->

```json
{
  "elementId": "checkVariable",
  "type": "question",
  "configuration": {
    "prompt": "Check this",
    "description": "",
    "required": true,
    "defaultValue": true,
    "type": "Checkbox"
  }
}
```

The following would be a valid answer:

<!--
title: checkboxAnswer.json
lineNumbers: true
-->

```json
{
  "setup": {
    "answers": {
      "checkVariable": true
    }
  }
}
```

#### Multiple choice questions

Multiple choice questions are questions where `element.configuration.type` is `MultipleChoice`. Multiple choice questions present the user with a question and some answers, and users can select some number of them depending on the configuration.
An answer to a multiple choice question is an `object` where each key is a `choiceId` for an answer (found in `element.configuration.options.choices`) and the corresponding value is the `boolean` value that describes whether the answer has been selected.

If `element.configuration.options.single` is `true`, the answer can only have one choice marked as true.

If `element.configuration.options.single` is `false`, the answer can have multiple choices marked as true.

If `element.configuration.options.max` and/or `element.configuration.options.min` is defined, the number of `choiceIds` marked `true` must be less than or equal to max and/or greater than or equal to min.

For example, consider the following Setup Assistant single multiple choice question:

<!--
title: mcSingleSetupAssistant.json
lineNumbers: true
-->

```json
{
  "elementId": "multiVariable",
  "type": "question",
  "configuration": {
    "prompt": "Choose one of the following options",
    "description": "Description",
    "defaultValue": {
      "option1": false,
      "option2": false
    },
    "required": true,
    "options": {
      "single": true,
      "choices": [
        {
          "choiceId": "option1",
          "text": "Option 1"
        },
        {
          "choiceId": "option2",
          "text": "Option 2"
        }
      ]
    },
    "type": "MultipleChoice"
  }
}
```

The following would be a valid answer:

<!--
title: mcSingleAnswer.json
lineNumbers: true
-->

```json
{
  "setup": {
    "answers": {
      "multiVariable": {
        "option1": true,
        "option2": false
      }
    }
  }
}
```

Similarly, consider the following Setup Assistant multi-select multiple choice question. Note that multiple `true` answers are allowed because `element.configuration.options.single` is `false`:

<!--
title: mcMultiSetupAssistant.json
lineNumbers: true
-->

```json
{
  "elementId": "multiVariable",
  "type": "question",
  "configuration": {
    "prompt": "Choose one of the following options",
    "description": "Description",
    "defaultValue": {
      "option1": false,
      "option2": false,
      "option3": false
    },
    "required": true,
    "options": {
      "single": false,
      "choices": [
        {
          "choiceId": "option1",
          "text": "Option 1"
        },
        {
          "choiceId": "option2",
          "text": "Option 2"
        },
        {
          "choiceId": "option3",
          "text": "Option 3"
        }
      ],
      "min": 1,
      "max": 2
    },
    "type": "MultipleChoice"
  }
}
```

The following would be a valid answer:

<!--
title: mcMultiAnswer.json
lineNumbers: true
-->

```json
{
  "setup": {
    "answers": {
      "multiVariable": {
        "option1": true,
        "option2": false,
        "option3": true
      }
    }
  }
}
```

#### File upload questions

File upload questions are questions where `element.configuration.type` is `FileUpload`. File upload questions ask the user to upload a file. The answer to a file upload question is metadata about the uploaded file including the `filename`, the `uploadedId`, the `type`, and the `size` in bytes.

The `type` of the answer should be a subtype of one of the types of `element.configuration.options.accept`. For example, `image/png` is a valid `type` if the question accepts `image/*`.

The `uploadedId` is a string id that should be of the form `IM_ABCDEF123456789` for images or `F_ABCDEF123456789` otherwise.

For example, consider the following Setup Assistant file upload question:

<!--
title: fileUploadSetupAssistant.json
lineNumbers: true
-->

```json
{
  "elementId": "uploadVariable",
  "type": "question",
  "configuration": {
    "required": true,
    "prompt": "Upload a file",
    "description": "Description",
    "options": {
      "accept": [
        "audio/*",
        "video/*",
        "image/*"
      ]
    },
    "type": "FileUpload"
  }
}
```

The following would be a valid answer:

<!--
title: fileUploadAnswer.json
lineNumbers: true
-->

```json
{
  "setup": {
    "answers": {
      "uploadVariable": {
        "filename": "upload.png",
        "uploadedId": "IM_ABCDEF123456789",
        "type": "image/png",
        "size": 228548
      }
    }
  }
}
```

#### Constant sum questions

Constant sum questions are questions where `element.configuration.type` is `ConstantSum`. Constant Sum questions prompt the user to enter values that must sum to a pre-configured value.
An answer to a constant sum question is an `object` where the keys are `TargetSum`, `ActualSum`, and `Items` where `Items` is an object where the keys are the ids of items and the values are the values to be summed.

In the answer, the `Items` array must have at least two entries.

The sum of the values in the `Items` array must equal `TargetSum`.

The sum of the values in the `Items` array must equal `ActualSum`.

For example, consider the following Setup Assistant constant sum question:

<!--
title: constantSumSetupAssistant.json
lineNumbers: true
-->

```json
{
  "elementId": "sumVariable",
  "type": "question",
  "configuration": {
    "type": "ConstantSum",
    "prompt": "Enter your answer",
    "description": "",
    "required": true,
    "options": {
      "targetSum": 100,
      "items": [
        {
          "itemId": "item1",
          "text": "How much Item 1?"
        },
        {
          "itemId": "item2",
          "text": "How much Item 2?"
        },
        {
          "itemId": "item3",
          "text": "How much Item 3?"
        }
      ]
    }
  }
}
```

The following would be a valid answer:

<!--
title: constantSumAnswer.json
lineNumbers: true
-->

```json
{
  "setup": {
    "answers": {
      "sumVariable": {
        "targetSum": 100,
        "actualSum": 100,
        "items": {
          "item1": 20,
          "item2": 35,
          "item3": 45
        }
      }
    }
  }
}
```

#### Repeating group questions

Repeating group questions are questions where `element.configuration.type` is `RepeatingGroup`. They contain a configured block of questions that can be repeated. Repeating group questions contain a child element called `element.configuration.options.child` which often contains a `StaticGroup` sub-question.

The static group question contains a repeated set of questions in `element.configuration.options.child.configuration.options.children` which is an array of questions of other types.

The answer to a repeating group question with a static group is an array of answers to questions in the static group where each answer is a key/value pair where the key is the `elementId` of a question in the static group and the value is a valid answer to that question.

For example, consider the following Setup Assistant repeating group question:

<!--
title: repeatingGroupSetupAssistant.json
lineNumbers: true
-->

```json
{
  "elementId": "groupVariable",
  "type": "question",
  "configuration": {
    "type": "RepeatingGroup",
    "required": true,
    "prompt": "What types of customer segments do you have?",
    "description": "Describe each of the segments according to dimensions X,Y,Z.",
    "defaultValue": [
      {
        "adName": "",
        "adMessage": ""
      }
    ],
    "options": {
      "child": {
        "elementId": "SAC_C3iqHPVFI8NJL3",
        "type": "question",
        "configuration": {
          "type": "StaticGroup",
          "required": true,
          "prompt": "",
          "options": {
            "children": [
              {
                "elementId": "adName",
                "type": "question",
                "configuration": {
                  "type": "Text",
                  "required": true,
                  "prompt": "Ad name",
                  "description": "",
                  "options": {
                    "numeric": false,
                    "multiline": false
                  }
                }
              },
              {
                "elementId": "adCheck",
                "type": "question",
                "configuration": {
                  "prompt": "Check this",
                  "description": "",
                  "required": false,
                  "defaultValue": true,
                  "type": "Checkbox"
                }
              }
            ]
          }
        }
      }
    }
  }
}
```

The following would be a valid answer:

<!--
title: repeatingGroupAnswer.json
lineNumbers: true
-->

```json
{
  "setup": {
    "answers": {
      "groupVariable": [{
        "adName": "Ad Name",
        "adCheck": false
      }]
    }
  }
}
```

Note that repeating text questions are actually special repeating group questions under the hood.
These special repeating groups do not contain a static group. Instead, `element.configuration.options.child.configuration.type` specifies a question type.

For repeating text questions, this type is `Text`. The answer to this type of repeating group question is an array of valid answers that are *not* paired with `elementIds` as keys.

For example, consider the following repeating text question:

<!--
title: repeatingTextSetupAssistant.json
lineNumbers: true
-->

```json
{
  "elementId": "groupVariable",
  "type": "question",
  "configuration": {
    "type": "RepeatingGroup",
    "required": true,
    "prompt": "What types of customer segments do you have?",
    "description": "Describe each of the segments according to dimensions X,Y,Z.",
    "defaultValue": [
      "segment one is ...",
      "segment 2 is ..."
    ],
    "options": {
      "child": {
        "elementId": "SAC_MmxoSLIV7z_Phu",
        "type": "question",
        "configuration": {
          "type": "Text",
          "required": true
        }
      }
    }
  }
}
```

The following would be a valid answer:

<!--
title: repeatingTextAnswer.json
lineNumbers: true
-->

```json
{
  "setup": {
    "answers": {
      "groupVariable": [
        "text 1",
        "text 2",
        "text 3"
      ]
    }
  }
}
```

#### Resource selection questions

Resource selection questions are questions where `element.configuration.type` is `ResourceSelection`. Resource selection questions ask the user to select a resource of a pre-configured type.

The answer to a resource selection question is an `object` containing `displayText` of the choice the user made and at least the `primaryId` of the answer (with the option to include a `secondaryId` and/or `tertiaryId` as well).

For example, consider the following Setup Assistant resource selection question:

<!--
title: resourceSelectionSetupAssistant.json
lineNumbers: true
-->

```json
{
  "setup": {
    "answers": {
      "selectedResource": {
        "elementId": "selectedResource",
        "type": "question",
        "configuration": {
          "prompt": "Select a resource",
          "description": "",
          "required": true,
          "options": {
            "resourceType": "survey"
          },
          "type": "ResourceSelection"
        }
      }
    }
  }
}
```

The following would be a valid answer:

<!--
title: resourceSelectionAnswer.json
lineNumbers: true
-->

```json
{
  "setup": {
    "answers": {
      "selectedResource": {
        "displayText": "SV_1236",
        "primaryId": "SV_1236",
        "secondaryId": "secondaryId"
      }
    }
  }
}
```

#### Topic selection questions

Topic selection questions are questions where `element.configuration.type` is `TopicSelection`. Topic selection questions prompt the user to choose topics and items from within topics.An answer to a topic selection question is an `object` containing `objects` for each `topic`.

Each `topic` contains a `boolean` `selected` field which describes whether that topic has been selected and an `items` `object` which contains key/value pairs where each key is an `itemId` and each value is a `boolean` values that describe whether the `item` is selected.

If `element.configuration.options.maxTopics` and/or `element.configuration.options.minTopics` is defined, the number of topics where `selected` is `true` must be less than or equal to `maxTopics` and/or greater than or equal to `minTopics`.

If a topic's `selected` field in its answer is `false`, none of its items can be `true`.

If an item's `alwaysSelected` field in its question is `true`, that same item must be `true` in the answer.

If a topic's `selected` field in its answer is `true` and that topic's `maxItems`/`minItems` are defined in the question, the number of `true` items beneath that topic in the answer must be less than or equal to `maxItems` and/or greater than or equal to `minItems`.

For example, consider the following Setup Assistant topic selection question:

<!--
title: topicSelectionSetupAssistant.json
lineNumbers: true
-->

```json
{
  "elementId": "selectedTopics",
  "type": "question",
  "configuration": {
    "required": true,
    "prompt": "Choose which topics and questions you would like to include",
    "description": "All questions have been written by experts and are multiple choice.",
    "options": {
      "topics": [
        {
          "_uid": "SAC_X4R7u0z3P_hxlr",
          "id": "authorityEmpowerment",
          "title": "Authority and Empowerment",
          "description": "This topic aims to gauge to what degree employees feel authority and empowerment to do their jobs.",
          "items": []
        },
        {
          "_uid": "SAC_EeYijOWB5cG2Ea",
          "id": "collaboration",
          "title": "Collaboration",
          "description": "This topic aims to gauge to what degree employees feel collaboration plays a role in their jobs.",
          "minItems": 1,
          "maxItems": 2,
          "items": [
            {
              "_uid": "SAC_6mgie01MZZuNKt",
              "id": "coworkers",
              "title": "Collaboration with Coworkers",
              "description": "These questions aim to measure collaboration between employees and their coworkers",
              "alwaysSelected": true
            },
            {
              "_uid": "SAC_Uo54qqF6B8OtN6",
              "id": "vendors",
              "title": "Collaboration with Vendors",
              "description": "These questions aim to measure collaboration between employees and vendors"
            }
          ]
        }
      ],
      "minTopics": 1,
      "maxTopics": 2
    },
    "defaultValue": {
      "authorityEmpowerment": {
        "selected": false,
        "items": {}
      },
      "collaboration": {
        "selected": true,
        "items": {
          "coworkers": true,
          "vendors": false
        }
      }
    },
    "type": "TopicSelection"
  }
}
```

The following would be a valid answer:

<!--
title: topicSelectionAnswer.json
lineNumbers: true
-->

```json
{
  "setup": {
    "answers": {
      "selectedTopics": {
        "authorityEmpowerment": {
          "selected": false,
          "items": {}
        },
        "collaboration": {
          "selected": true,
          "items": {
            "coworkers": true,
            "vendors": false,
            "management": true
          }
        }
      }
    }
  }
}
```

It is required to reach 100% branch coverage with your test files for validation. That means every step in your Solution Execution file must be included in validation at least once. You may need several test files that provide different Setup Assistant answers in order to get this coverage.

It's easy to rename your test file and make a new one using the `solution generate-test` command again. If different user inputs drastically change how resources are built, then you should make multiple test files even if it is not a separate branch in your Solution Execution file.

This assures that every major branch of your Solution has some amount of test coverage, but it does NOT guarantee that your Solution is free of errors.

### Understanding Setup Assistant forms

Your test Setup Assistant answers should go in `setup.answers` in your test file. The `answers` object contains key/value pairs where each key is the `elementId` of a question in your Setup Assistant file and the value is a valid answer to that question:

<!--
title: test.json
lineNumbers: true
-->

```json
{
  "setup": {
    "answers": {
      "elementId1": "answer1",
      "elementId2": {
        "someAnswerField": "answer2"
      },
      "elementId3": [
        "answer3a",
        "answer3b",
        "answer3c"
      ],
      "etc": "etc..."
    }
  }
}
```

Each question type's answer has a specific shape and sometimes multiple shapes depending on the question's configuration, so consult the list below to build a valid answer for each question.
In the following sections, `element` will refer to one of the question objects in the `elements` array which will be in the `pages` array of your Setup Assistant file.

If `element.configuration.required` is `true`, then `answers` must have a valid answer for that question.


