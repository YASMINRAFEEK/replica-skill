# Replica for ChatGPT

This folder contains a ChatGPT-oriented adaptation of the repository's Replica concept.

## Files

- `SKILL.md` — reusable workflow instructions for reference-driven application analysis, planning, implementation, validation, and handoff.
- `TOOLING.md` — capability boundaries and guidance for mapping the workflow to tools available in a ChatGPT environment.

## Important: what this is (and is not)

This is an instruction pack, not a native ChatGPT plugin or an automatically installable account skill. Adding these files to GitHub does not make ChatGPT load them automatically. To use it, provide `SKILL.md` in a conversation or place it in a supported custom workflow/agent environment. Actual browsing, coding, file editing, testing, and deployment depend on tools enabled in that environment.

The original repository's Claude Code `plugin.json` and marketplace metadata are intentionally left unchanged. This adaptation lives in a separate `chatgpt/` directory.

## Use

Share `SKILL.md` with ChatGPT and ask it to follow the Replica for ChatGPT workflow for your project. Supply a public reference URL or authorized screenshots and describe the target platform and deliverable.
