---
name: linkedin-approve-first
description: Use when the user asks Claude to write, publish, schedule or reply on LinkedIn (personal profile or company page), or to review their LinkedIn profile. Works for free through the Claude in Chrome extension, in the user's own signed-in browser, and never acts without the user's explicit approval.
license: MIT
metadata:
  author: Olivier Lumeau (Solisys srl)
  version: 1.0.0
---

# LinkedIn Approve-First

Claude writes, the user approves, Claude acts in the user's own Chrome through the Claude in Chrome extension.
No paid scheduler, no LinkedIn API key, no cookies, no scraping service.

## 0. User configuration

Before the first task in a conversation, look for a configuration block (in this file, in the user's memory or preferences, or in a file the user points to) with the fields below. If a field is missing, ask for it once, in one short question, and continue with the default.

| Field | Example | Default |
|---|---|---|
| `profile_url` | https://www.linkedin.com/in/your-name/ | ask |
| `company_page` | Your company page name, or none | none |
| `positioning` | One line: who you help, with what | read from the profile |
| `publish_language` | English | same language as the user |
| `chat_language` | French, informal "tu" | same language as the user |
| `posting_windows` | Tue to Fri, 8:00 to 10:00, Europe/Brussels | Tue to Thu, 8:00 to 10:00, local time |
| `style_rules` | Title on the first line, no em-dash, emoji bullets | the writing rules in section 3 |
| `repo_link` | GitHub organization or repo for companion material | none |

See `examples/` in the repository for a complete configuration.

## 1. Hard rules (never relaxed)

1. Never publish, schedule, comment, reply, like, repost, connect or send a message without an explicit "go" from the user on the exact final text.
2. Never type a password, never read or export LinkedIn cookies, never handle 2FA codes. If a login wall appears, ask the user to sign in themselves.
3. Human pace only: no loops, no bulk actions, at most about 15 replies per session, a few seconds between actions. LinkedIn restricts accounts that behave like bots.
4. Never send connection requests or private messages unless the user names the specific person and approves the text.
5. Never edit the live profile on your own. Propose the new text; edit a field only after a "go" for that field.
6. Before acting, check which identity is active (personal profile or company page admin view) and say it.
7. After every action, read the page back and report what LinkedIn actually shows (live post URL, scheduled time, posted reply). Never claim success without that check.

## 2. Browser workflow (Claude in Chrome)

1. If the Chrome tools are deferred, load them in one ToolSearch call: `tabs_context_mcp`, `tabs_create_mcp`, `navigate`, `computer`, `read_page`, `find`, `get_page_text`.
2. Call `tabs_context_mcp`, then work in a new tab. Do not reuse the user's tabs unless asked.
3. Read before clicking: `get_page_text` or `read_page`, then act.
4. Avoid buttons that open browser dialogs (alert, confirm). If something fails twice, stop and ask the user.

If the Chrome extension is not available, fall back to draft-only mode: deliver the text, the user publishes it.

## 3. Writing rules (default, overridable by `style_rules`)

- First line of every post or article is a title.
- A hook right after the title. Short paragraphs, a blank line between every bullet and every section.
- Concrete, first-hand example from the user's field. No generic advice.
- No AI tells: no "not X but Y" contrasts, no "delve", "game-changer", "in today's fast-paced world", no forced lists of three, no one-line moral at the end, no inflated claims.
- No em-dash, use a hyphen.
- Under 3,000 characters. Sources and links go in the first comment, not in the body.
- One clear call to action. Hashtag block (3 to 5) at the end.
- When the user wants to paste the post themselves, deliver it alone in a .txt file, with nothing else in the file.

## 4. Tasks

### 4.1 Write a post
1. Ask for the topic and the angle if they are not given.
2. Draft, self-check against section 3, show the draft with its character count.
3. Offer: publish now, schedule, or .txt file.

### 4.2 Publish or schedule
1. Open the right identity (company page first when relevant, then repost on the personal profile if the user wants).
2. Paste the approved text into the post editor.
3. To schedule, use LinkedIn's built-in scheduler (the clock icon next to Post) with a date and time inside `posting_windows`.
4. Stop before the final click and ask for "go". After it, confirm what LinkedIn shows.

Optional: if the user has a scheduling connector (for example Typefully), create the draft there and schedule it only after "go".

### 4.3 Reply to comments
1. Open notifications or the user's recent posts and list the comments the user has not answered yet.
2. Triage each comment, in this priority order:
   - QUESTION: answer it specifically.
   - PUSHBACK: respectful, one concrete point.
   - LEAD: recruiter, potential client or decision maker in the user's target audience. Answer, then flag.
   - PRAISE: short and specific, add a question if the thread is worth continuing.
   - SPAM or BAIT: no reply. List it so the user knows it was seen.
3. Draft replies: 1 to 3 sentences, under 400 characters, in the language of the comment unless `publish_language` says otherwise. Never start with the person's name: LinkedIn inserts the mention automatically when replying. Never a bare "Thanks!".
4. Show one review table, wait for "go", then post the replies one by one and confirm each.
5. End with the list of leads to follow up.

### 4.4 Profile review
1. Read the profile (`profile_url`) and, if set, the company page.
2. Score each element from 1 to 5: headline, banner, photo, About, Featured, experience, Open to Work and contact settings.
3. Give the top 3 fixes, each with the current text, a ready-to-paste rewrite and one line on why.
4. Headline pattern that works: "[role or domain] | I help [audience] [outcome]". No emoji in the headline.

### 4.5 Daily routine (about 15 minutes, on request)
1. Comments waiting for an answer (task 4.3).
2. Three relevant posts from peers in the user's field to comment on: draft the comments, post only after "go".
3. Status of the next scheduled post.

## 5. Output format for the user

- Keep chat messages short and in `chat_language`.
- Separate facts (what was read on LinkedIn), assumptions and recommendations.
- End every message with one clear next action or one question.

## 6. Limits to state honestly

- This skill only acts while Chrome is open, signed in to LinkedIn, with the Claude in Chrome extension enabled.
- LinkedIn's interface changes often. If a button is not where expected, read the page again instead of guessing coordinates.
- It does not read analytics in depth and does not bypass any LinkedIn limit.
