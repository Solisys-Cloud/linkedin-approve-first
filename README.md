# linkedin-approve-first

**A free Claude skill to manage your LinkedIn presence: Claude writes, you approve, Claude acts in your own browser.**

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)
![Works with: Claude in Chrome](https://img.shields.io/badge/works%20with-Claude%20in%20Chrome-D97757)
![Cost: free](https://img.shields.io/badge/cost-free-brightgreen)

---

## Why this skill

Most LinkedIn skills for Claude either stop at writing drafts, or they need a paid service (a scheduler subscription, a publishing API key, a scraping account) to actually post anything.

`linkedin-approve-first` takes a third route:

- Claude drafts posts, comments and replies with your rules.
- You read and approve the exact final text.
- Claude then publishes, schedules or replies **in your own Chrome**, where you are already signed in to LinkedIn, through the official **Claude in Chrome** extension.

No subscription, no API key, no cookies to export, no third party between you and LinkedIn.

## What it does

| Task | What happens |
|---|---|
| **Write a post** | Drafts a post with a title, a hook, a concrete example and a call to action, checks it against your style rules, shows the character count. |
| **Publish or schedule** | Opens the right identity (profile or company page), pastes the approved text, uses LinkedIn's built-in scheduler, and stops before the final click until you say "go". |
| **Reply to comments** | Lists unanswered comments, sorts them (question, pushback, lead, praise, spam), drafts short replies, posts them one by one after your approval, and flags the leads. |
| **Profile review** | Reads your profile and company page, scores each section from 1 to 5, and gives the top 3 fixes with ready-to-paste text. |
| **Daily routine** | A 15-minute session: comments to answer, three peer posts worth commenting on, status of your next scheduled post. |

## Safety rules built in

The skill is designed so that you stay in control of your account:

1. **Nothing is published without your explicit "go"** on the exact final text.
2. **No passwords, no cookies, no 2FA codes.** If LinkedIn asks you to sign in, you do it yourself.
3. **Human pace.** No loops, no bulk actions, about 15 replies per session at most. LinkedIn restricts accounts that behave like bots.
4. **No connection requests or private messages** unless you name the person and approve the text.
5. **No silent profile edits.** Claude proposes the new text; you apply it or approve each field.
6. **Every action is verified.** Claude reads the page back and reports what LinkedIn actually shows.

## Requirements

- A Claude plan with skills enabled.
- Google Chrome with the **Claude in Chrome** extension, signed in to LinkedIn.
- Optional: a scheduling connector such as Typefully if you prefer it to LinkedIn's built-in scheduler.

If the Chrome extension is not available, the skill falls back to draft-only mode: you get the text, you post it yourself.

## Installation

### Claude app (web or desktop)

1. Download this repository as a ZIP (green **Code** button, then **Download ZIP**), or download `dist/linkedin-approve-first.zip`.
2. If you downloaded the whole repository, zip the folder `skills/linkedin-approve-first` on its own.
3. In Claude, open **Settings**, then **Capabilities**, then **Skills**, and upload the ZIP.
4. Start a new conversation and ask: *"Audit my LinkedIn profile."*

### Claude Code

```bash
git clone https://github.com/Solisys-Cloud/linkedin-approve-first.git
mkdir -p ~/.claude/skills
cp -r linkedin-approve-first/skills/linkedin-approve-first ~/.claude/skills/
```

## Configuration

The skill is generic. Tell Claude your settings once (in your preferences, in memory, or at the start of a conversation):

```yaml
linkedin-approve-first:
  profile_url: https://www.linkedin.com/in/your-name/
  company_page: Your company page, or none
  positioning: Who you help, with what
  publish_language: English
  chat_language: English
  posting_windows: Tuesday to Thursday, 8:00 to 10:00, your time zone
  style_rules:
    - Title on the first line
    - No em-dash
  repo_link: https://github.com/your-org
```

A complete real example is in [`examples/config-example.md`](examples/config-example.md).

## Example requests

- "Write a post about the 5 network design mistakes I see in Azure Landing Zones."
- "Schedule it on the company page for Tuesday 8:30."
- "Reply to the comments under my last post."
- "Audit my LinkedIn profile."
- "Run my 15-minute LinkedIn routine."

## Limits

- Claude can only act while Chrome is open, signed in to LinkedIn, with the extension enabled.
- LinkedIn changes its interface often. The skill reads the page before clicking instead of relying on fixed positions, but a redesign can still require a retry.
- It does not do deep analytics, mass outreach or anything that would bypass LinkedIn's limits. That is on purpose.
- Use it within the [LinkedIn User Agreement](https://www.linkedin.com/legal/user-agreement). You remain responsible for what is posted from your account.

## Repository layout

```
linkedin-approve-first/
├── skills/
│   └── linkedin-approve-first/
│       └── SKILL.md          # the skill itself
├── examples/
│   └── config-example.md     # a real configuration
├── dist/
│   └── linkedin-approve-first.zip   # ready to upload in the Claude app
├── CREDITS.md                # what was reused from other projects, and how
├── LICENSE                   # MIT
└── README.md
```

## Credits

This skill is original work, but it did not start from zero. It reuses, in adapted form, ideas from two open-source projects released under the MIT License:

- [TaplioOfficial/taplio-linkedin-claude-skills](https://github.com/TaplioOfficial/taplio-linkedin-claude-skills): the comment triage model, the review-then-commit pattern and the profile audit structure. Their skills require a Taplio account; this one does not.
- [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills): the draft-only principle, the approval gate and the idea of removing AI writing tells before publishing. Their publishing relies on the Publora API; this one does not.

Details and the original copyright notices are in [CREDITS.md](CREDITS.md).

## Author

**Olivier Lumeau**, Senior Azure and Microsoft 365 Architect and Security Engineer, [Solisys](https://github.com/Solisys-Cloud).

Feedback and pull requests are welcome.

## License

[MIT](LICENSE)
