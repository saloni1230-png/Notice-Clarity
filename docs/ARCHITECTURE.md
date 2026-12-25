# Architecture notes

[Back to README](../README.md)

## Life of a background job

```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> running: worker claims it with a lease
    running --> done: success
    running --> queued: error, retry after a delay
    running --> running: lease expired, reclaimed
    running --> dead: fails on 4th attempt
    done --> [*]
```

Heartbeats keep the lease alive, and a worker that has lost its lease cannot commit results. Dead jobs can be retried with `notice-admin redrive`.

## Core data model

```mermaid
erDiagram
    ORGANIZATION ||--o{ MEMBERSHIP : has
    USER ||--o{ MEMBERSHIP : joins
    ORGANIZATION ||--o{ DOCUMENT : owns
    DOCUMENT ||--o{ PAGE : contains
    DOCUMENT ||--o{ CASE : "is used by"
    CASE ||--o{ ACTION : tracks
    CASE ||--o{ QUESTION : receives
    CASE ||--o| REVIEW : has
```

A **document** is the uploaded file and what was read from it. A **case** is your workspace around it: context, actions, questions and review.
