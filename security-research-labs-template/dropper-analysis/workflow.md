# Dropper Workflow

## High-Level Architecture

```text
User Executes File
          ↓
Decoy Content Displayed
          ↓
Secondary Action Triggered
          ↓
Process Terminates
```

## Stage 1 — User Interaction

The user interacts with a seemingly legitimate file or application.

## Stage 2 — Decoy Presentation

A benign-looking resource is displayed to the user.

## Stage 3 — Secondary Action

A secondary action may occur in the background.

Implementation details are intentionally omitted.

## Detection Opportunities

- Unexpected process creation
- Suspicious parent-child relationships
- Anomalous execution patterns
- Unusual file system activity

## Research Focus

This workflow is provided exclusively for educational cybersecurity research and defensive analysis.