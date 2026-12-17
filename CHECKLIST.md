# Approval checklist template

Copy this block before publishing, sending, scheduling, or merging anything
that needed a human yes. Fill every line; an empty line means stop.

```text
Action:
Exact text / file / diff approved:
Destination (account, page, repo, recipient):
Audience / visibility:
Time:
Media attached (exact file):
Approval quote:
What changed since approval: nothing / describe and re-approve
Stop conditions checked: login prompt, wrong account, duplicate, rate limit
Result verified at (URL or ID):
```

Rules:

- Approval for text alone never approves text plus media.
- Any change to wording, crop, order, destination, audience, or time needs a
  fresh yes on the changed version.
- A bare "post it" with several drafts pending approves none of them.
- Verify the live result after acting; a success toast alone is not proof.
