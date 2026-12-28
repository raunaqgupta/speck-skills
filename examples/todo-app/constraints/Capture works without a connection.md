---
tags:
  - constraint
applies_to:
  - "[[Todo App]]"
  - "[[Capture a task]]"
---

## Rules

- Capturing a [[Task]] in the [[Todo App]] must succeed with no network connection.
  - Choosing a [[List]] during capture works without a connection too, so a Task can be filed as it's captured.
  - Editing Tasks that already exist is not covered; only capture has to work without a connection.
- The person captures the same way whether or not they're connected.
- The person never has to capture a Task a second time once a connection returns.

## Rationale

[[Get a task out of my head]] fails if capture ever stalls, and the moments a to-do comes to mind (commuting, travelling, in a basement meeting room) are often the ones with poor connectivity. See [[When and where people capture tasks]].
