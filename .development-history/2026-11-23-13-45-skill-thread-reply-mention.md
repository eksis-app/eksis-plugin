# Skill: thread replies carry the mention

## Summary

eksis now starts a reply to a comment inside a YouTube or Instagram thread with `@username` of its author, and `reply_to_comment` returns `reply.text` (eksis-app/eksis-backend#437). The publishing skill tells an assistant to leave the mention out of its draft.

## Changes

- `skills/publishing-with-eksis/SKILL.md`: three lines in the Comments section
- `.claude-plugin/plugin.json`, `.cursor-plugin/plugin.json`, `plugin.json`: version 1.8.1

## Verification

- Diff read; no build step for the skill

## Follow-up

- none
