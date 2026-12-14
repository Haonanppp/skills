---
name: no-prose
description: "Audit unstructured agent-facing prose, replace enforceable rules with code, types, lints, and tests, and keep only what no check can catch. Use for /no-prose."
disable-model-invocation: true
---

# No prose

Audit unstructured agent-facing text in scope, replace enforceable rules with executable code, types, lints, or tests, and keep only prose that no check can catch.

Scope defaults to the repository root, or to the directories and files the caller names.

## 1. Inventory and classify

List every unstructured agent-facing file in scope, including `AGENTS.md`, `CLAUDE.md`, `.claude/rules/**`, `.claude/skills/**`, and architecture or spec docs. For multi-file audits, record each file's byte size and total bytes before and after edits. Classify each individual claim, not just whole files, into restates code or types, mechanically enforceable, or irreducible judgment call.

## 2. Enforce first and delete dead prose

If a fix is structural, use only the structural fix; the instruction is the symptom. If a lesson needs judgment and cannot be encoded, make the instruction more prominent and add an example of the failure mode.

1. Delete claims that restate code, types, package scripts, or rules an existing linter or compiler check already enforces.
2. Convert remaining mechanically enforceable claims in scope into types, typed APIs, lints whose error messages name the replacement, or tests. Verify each new check fails on a real violation, then delete the replaced prose completely. Never leave duplicate prose beside the check.
3. Never delete an operational, runtime, or security rule based on a speculative sketch for code you did not inspect or edit. Keep operational, risk, and policy guardrails until real enforcing code exists and passes verification.
4. Shrink always-on root files such as `AGENTS.md` and `CLAUDE.md` to concise survivors that checks cannot catch. Keep task-specific judgment calls in on-demand skills or path-scoped rules instead of moving them into always-on root files.

## 3. Report

Search this workspace's session transcripts for file opens (Claude Code keeps them under `~/.claude/projects/<workspace slug>/`; search them, do not read them whole, and never look in another workspace's folder). List every agent-facing doc and skill in scope that no session opened.

Reply with byte sizes before and after, per file and in total, and that list. Convert a recurring failure mode into a test, type, or lint instead of adding new prose.
