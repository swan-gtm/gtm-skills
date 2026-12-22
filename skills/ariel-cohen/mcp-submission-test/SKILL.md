---
name: "mcp-submission-test"
title: MCP submission test
description: "Use this skill only to confirm that a skill submitted through the GTM Skills connector arrives as a pull request. This is a test submission and should be closed without merging."
category: Signals
---

# MCP submission test

This is a test submission sent through the GTM Skills connector to confirm the submission path works end to end. Do not merge it.

## When to use

Never in real work. It exists only to check that a submission from an assistant opens a pull request with the right files in the right folder.

## Steps

1. Submit this file through the connector.
2. Confirm a pull request opens on the skills repository with this file under the contributor's folder.
3. Close the pull request without merging.

## What good looks like

- The pull request contains exactly this file, in `skills/ariel-cohen/mcp-submission-test/`.
- The contributor's email does not appear anywhere in the pull request.
- The pull request is closed, and nothing is published.
