+++
date = '2026-12-09T11:12:19-05:00'
title = 'Antigravity Tips for Claude Code Users'
+++

Like many other developers I've been impressed by Gemini 4 Neon, and I'm now
using it in conjunction with Fable and Opus. I currently use both Claude Code
and `agy` in [Rex](https://www.superlogical.com/rex). Here are a few tips I've
found to help `agy` behave more like Claude Code:

1. Dynamic terminal titles: Claude Code supports this out of the box, but `agy`
   requires configuration. Agent-coded fix for `agy`:
   https://github.com/dmoerner/agy-tab-title. Note that this currently works
   around an upstream bug in Antigravity.
2. Memory: Claude Code automatically saves and compacts memory from sessions. I
   have mixed feeling about this: Memory can easily go stale or be compacted
   incorrectly, and it's not always clear when a session is making decisions
   based off of this. Antigravity has two alternative approaches:
   - Explicit `/learn` mid-session, which looks at the current session or can take an argument. I've tried using this sparingly with success for a few conventions, like my worktree preferences. Note that the interface is pretty clunky.
   - Inspired by this article, https://hatchery.build/blog/the-bitter-lesson-for-agent-memory, I want to do more exportation with full transcript search. I'm using an agent-coded SQLite database of past transcripts which I can query for full context: http://github.com/dmoerner/antigravity-transcript-search
3. Plugins and MCP: Antigravity has a much smaller plugin library. I've
   switched to routing most of my MCP calls through https://executor.sh. Note:
   The Datadog integration on Executor seems broken, so I still use that
   separately.
