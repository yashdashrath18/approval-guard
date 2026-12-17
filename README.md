<p align="center">
  <img src=".github/readme-banner.svg" alt="approval-guard banner" width="100%">
</p>

# approval-guard

**Stop an AI agent publishing the wrong draft.**

An original agent skill by Yash Dashrath. Use it before posting, scheduling, sending, or applying any public change when approval is short, bundled, or several drafts are pending.

## The rule

Approval covers only what the user actually saw: exact text, exact media, account, audience, destination, and time.

- A bare yes approves none when several drafts are pending.
- A yes on text alone never approves text plus media.
- Any change needs fresh approval.
- Stop, skip, or wait means halt and verify nothing changed.
- After publishing, verify live and never duplicate on an uncertain outcome.

## Use

Copy [SKILL.md](SKILL.md) into your agent skills folder, or paste its rules into your agent instructions.

See [EXAMPLES.md](EXAMPLES.md) for approval scenarios and the correct action for each one.

## License

MIT. See [LICENSE](LICENSE).
