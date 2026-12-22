<!-- stand-up:begin (stand-up voice ticket kit; edit in the kit, not here) -->
Voice work is tracked in **voice tickets**: one `ticket.md` inside an OpenSpec change folder (an
idea with no change yet: `openspec/ideas/<name>/ticket.md`). It holds status, priority, order,
dependencies, a spoken summary and the planning log, and never repeats the change's own files.
Statuses: todo, planned, doing, needs-feedback, testing, approved (the maintainer's; starts the
archive), blocked. Change tickets only with `python -I ~/.claude/skills/vt-kit/scripts/tickets.py`.
Skills: `vt-scan` (what's ready), `vt-plan`, `vt-apply`, `vt-test` (desk checks, approval),
`vt-clock` (timesheet), `vt-kit`. A change with a `ticket.md` is a voice ticket: it needs no tracker
Task. Rules: `~/.claude/skills/vt-kit/WORKFLOW.md`; settings: `.claude/voice-workflow.yaml`.
<!-- stand-up:end -->
