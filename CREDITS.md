# Credits

`linkedin-approve-first` is an original skill. It was written after reviewing two open-source LinkedIn skill collections, and it reuses some of their ideas in adapted form. Both projects are released under the MIT License. Their copyright notices are reproduced below, as the MIT License requires when parts of the work are reused.

## TaplioOfficial/taplio-linkedin-claude-skills

https://github.com/TaplioOfficial/taplio-linkedin-claude-skills

What we took, in adapted form:

- The comment triage model (question, pushback, lead signal, praise, spam) and its priority order, from `linkedin-comment-reply-manager`.
- The review-then-commit pattern: one review table, one explicit "go", then a confirmation of what actually went live.
- The profile audit structure (score each element, top 3 fixes, ready-to-paste rewrites), from `linkedin-profile-optimizer`.

What we changed: the original skills require the Taplio MCP server and a Taplio account. This skill does not use Taplio at all. It acts in the user's own browser through Claude in Chrome.

```
MIT License

Copyright (c) 2026 Taplio
```

## sergebulaev/linkedin-skills

https://github.com/sergebulaev/linkedin-skills

What we took, in adapted form:

- The "draft only" principle: the skill is fully useful without any paid publishing service or API key.
- The approval gate: nothing is published before the user has seen the final draft.
- The idea of a pass that removes AI writing tells before publishing, from `linkedin-humanizer`. Our list of tells is shorter and written from scratch.

What we changed: the original collection publishes through the Publora API and reads posts through Apify. This skill uses neither.

```
MIT License

Copyright (c) 2026 Sergey Bulaev
```

## Other references

- Claude in Chrome, the browser extension by Anthropic used to act in the user's browser.
- LinkedIn's built-in post scheduler, used for free scheduling.

Thank you to both teams for publishing their work openly.
