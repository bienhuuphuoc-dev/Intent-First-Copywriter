# Editorial learning protocol

Use this protocol only when the user wants persistent voice learning. Store the
result in the user's own project, for example:

```text
.intent-first/
├── voice-profile.md
├── approved-examples.md
└── editorial-learning-log.md
```

Do not write these files without authorization. Never store one author's voice
inside the distributed skill package.

## Voice profile template

```markdown
# Voice profile

## Scope
- Author:
- Channels/content types:
- Last reviewed:

## Confirmed traits
| Trait | Scope | Evidence | Confidence |
|---|---|---|---|

## Avoid
| Pattern | Evidence | Confidence |
|---|---|---|

## Open hypotheses
| Hypothesis | Evidence needed |
|---|---|
```

## Learning-log template

```markdown
## EL-### — Short title

- Date:
- Source artifact:
- User signal: approved / rejected / revised
- Classification: durable / contextual / surface / unresolved / policy

### Differences observed

### Learned and confidence

### Rules or tests changed

### Next evidence needed
```

## Promotion rules

- Apply an explicit long-term author instruction immediately.
- Promote a repeated preference after at least two independent approved texts.
- Keep a one-off lexical or structural choice contextual unless the author says
  it is a rule.
- Never promote a typo, punctuation accident, or grammatical slip.
- Preserve conflicts and state what newer evidence supersedes.
- Create governance or architecture records only for durable policy decisions,
  not ordinary sentence edits.
- Add a validation case when a failure mode could recur.

## Privacy and portability

Treat voice samples as user content. Keep them local unless the user explicitly
chooses to publish them. Separate the reusable method from author-specific data
so profiles can be removed or shared independently.
