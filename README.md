<p align="center"><img src=".github/readme-banner.svg" alt="approval-guard banner" width="100%"></p>

# approval-guard

**Stop an AI agent publishing the wrong draft.**

![Type](https://img.shields.io/badge/type-agent_skill-7c3aed)
![Status](https://img.shields.io/badge/status-usable-brightgreen)
![License](https://img.shields.io/badge/license-MIT-yellow)

An original agent skill by [Yash Dashrath](https://github.com/yashdashrath18).
Use it before an agent posts, schedules, sends, deletes, or applies any
public change when approval is short, bundled, or several drafts are pending.

## The problem

A user says "yes". Three drafts are pending, one caption changed after
approval, and the schedule moved by an hour. A careless agent publishes
anyway. approval-guard makes the agent stop and ask the exact question.

## The rule

Approval covers only what the user actually saw: **exact text, exact media,
account, audience, destination, and time.**

- A bare yes approves none when several drafts are pending.
- A yes on text alone never approves text plus media.
- Any material change needs fresh approval.
- Stop, skip, or wait means halt and verify nothing changed.
- A saved login is access, not permission.
- After publishing, verify live. On an uncertain outcome, check the
  destination before retrying so nothing is duplicated.

```mermaid
flowchart TD
    A[Agent wants to publish or send] --> B{Exact item approved?}
    B -- No --> C[Show exact text, media, account, time]
    C --> D[Wait for a clear yes]
    B -- Yes --> E{Anything changed since approval?}
    E -- Yes --> C
    E -- No --> F[Publish once]
    F --> G[Verify live, report the link]
```

## Quick start

Copy [SKILL.md](SKILL.md) into your agent skills folder, for example:

```text
~/.claude/skills/approval-guard/SKILL.md
%USERPROFILE%\.gemini\config\skills\approval-guard\SKILL.md
```

Or paste the rules from `SKILL.md` into your agent instructions. Then test
the agent against [EXAMPLES.md](EXAMPLES.md): six scenarios covering bundled
drafts, text-only approval, changed time, stop, uncertain publish, and
standing-approval scope, each with the correct action.

## When to use it

- Social posts, messages, emails and comments sent by an agent
- Scheduled content and queues with standing approvals
- Repository, store, or profile changes made under a user's name
- Any action that is public, hard to reverse, or easy to duplicate

## Status and roadmap

**Status: usable skill with worked examples.** The core rules are stable;
examples were added from real approval failures and near misses.

Roadmap:

- More scenarios: edited media crops, changed recipients, expired approvals.
- A short checklist version for agents with small context windows.
- Load tests across more agent runtimes, reported honestly.

## Contributing

New scenarios are the best contribution. Open an issue with the situation,
what the agent did, and what it should have done. Keep examples generic: no
private names, messages, or account details.

## License

MIT. See [LICENSE](LICENSE).
