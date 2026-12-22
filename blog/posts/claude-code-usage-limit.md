---
site: lintel
slug: claude-code-usage-limit
title: "Claude Code usage limit: how it works and how to check it"
description: "Claude Code usage limit explained: which message means which limit, when each one resets, how to check, and the holiday 2x offer."
date: 2026-12-22
updated: 2026-12-22
pillar: ai-limits
targetKeyword: claude code usage limit
secondaryKeywords:
  - how to check claude code usage
  - claude code weekly limit
  - claude code session limit
  - claude code usage limit reset
answer: "Claude Code shares your Claude plan limits: on Pro and Max, a five-hour session limit and a weekly limit. Verified Ultra accounts have only the weekly side. Check yours with /usage in Claude Code, or in Settings, then Usage."
faq:
  - q: Does switching models get around a Claude Code limit?
    a: Switching with /model helps after an Opus or Sonnet limit message, if you move to another model family. Session and weekly limits are shared across all models, so switching does nothing for those.
  - q: Why didn't Claude Code continue after my limit reset?
    a: Automatic continue needs a recent Claude Code version and a session left open. When the reset is more than a day away it does not start by itself, so pick the wait in /rate-limit-options.
  - q: Does using claude.ai count against Claude Code?
    a: Yes. Anthropic says claude.ai, Claude Code, Claude Desktop and Claude Duet all count towards the same usage limit, so a long chat leaves less for coding.
  - q: Why is Claude Code charging me on the API instead of my plan?
    a: An ANTHROPIC_API_KEY environment variable makes Claude Code use that key instead of your subscription, which means API charges. Unset it, then sign in with your plan account.
  - q: Can I keep coding after I hit my Claude limit?
    a: With usage credits turned on, work continues on credits instead of stopping. Run /usage-credits after signing in with your claude.ai subscription to manage them.
  - q: Does the holiday usage offer apply to the Claude API?
    a: No. Anthropic says the offer does not apply to the API, usage credits, or Claude Code used through Amazon Bedrock, Google Cloud or Microsoft Foundry.
review:
  score: 85
  date: 2026-12-22
  scores:
    answer: 13
    evidence: 18
    originality: 16
    usefulness: 13
    clarity: 8
    honesty: 9
    searchAi: 8
  p0: []
  fixes: []
  round: 2
  verdict: publish
  history:
    - "Round 1 (74): P0 incomplete limit diagnosis; fixed by Opus, verified resolved in round 2."
status: draft
backlogId: claude-code-usage-limits
factcheck:
  date: 2026-12-22
  links: 8
  ok: 8
  dead: 0
  deadLinks: []
  blockedOrPdf: []
  unreachable: []
  unresolved: 0
  unresolvedFigures: []
  unverifiable: 0
  unverifiableFigures: []
---

A Claude Code usage limit message names the limit you hit, and the fix depends on that name. Some limits cover every model, so you wait or pay. Others cover one model family, so you can switch and carry on. This guide matches each message to its fix, then covers resets, checking your usage and the holiday offer. The facts come from Anthropic's help pages and docs, read on 22 December 2026.

## How does the Claude Code usage limit work?

The Claude Code usage limit is your Claude plan's limit, and on Pro and Max it has two main parts: a five-hour session limit and a weekly limit. [Anthropic's Claude Code plan article](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan) says Ultra has a weekly limit, and verified Ultra accounts have no five-hour limit. Max and Ultra also carry a separate weekly limit for Fable.

Both main limits are shared. Anthropic's [guide to usage and length limits](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) says claude.ai, Claude Code, Claude Desktop and Claude Duet all count towards the same limit. A long chat in the browser leaves less room in your terminal. How fast you use it depends on things such as conversation length, the model, the effort level and the features you use.

![The five-hour limit starts with your first message, the weekly limit resets at a fixed time, and only model limits let you switch model](/blog-assets/claude-code-usage-limit/two-limits.svg "Find out which limit stopped you before you change anything.")

## Which limit stopped you, and what should you do?

Read the message on screen first, because it names the limit. Switching model does not help with a session or weekly limit, but it does with an Opus or Sonnet limit. The wording below comes from Claude Code's [error reference](https://code.claude.com/docs/en/errors) and [costs page](https://code.claude.com/docs/en/costs).

| What you see | What it means | What to do |
|---|---|---|
| "You've hit your session limit" | The five-hour limit, shared across all models | Wait for the reset time in the message, or run `/usage-credits` to keep going on credits |
| "You've hit your weekly limit" | The weekly limit, shared across all models | Use your holiday reset if you were given one (until 24 December, PT), run `/usage-credits`, or wait |
| "You've hit your Opus limit" | Opus models only | Run `/model` and pick a model outside the Opus family |
| "You've hit your Sonnet limit" | Sonnet models only | Run `/model` and pick a model outside the Sonnet family |
| "Fable limit reached", or a full Fable weekly bar (Max and Ultra) | The separate Fable weekly limit | Change model with `/model`, or continue on Fable with usage credits |
| "Usage limit reached · wrapping up" | You hit the five-hour limit mid-response | Let it finish and don't expect a new message to run. Then wait for the reset or turn on usage credits |
| "rate limited until" a time, inside `/usage` | Only the usage lookup failed | Press `r` after that time. Your work is not limited |

Switching model mid-session has a cost. The new model re-reads the whole conversation without the cache, according to the [error reference](https://code.claude.com/docs/en/errors). If the old context no longer matters, run `/clear` first.

The wrap-up message comes from a small allowance that lets a response already in progress finish. The [plan article](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan) says it counts towards your weekly limit. It applies up to once per weekly period on Pro, and can apply at each five-hour limit on Max. It is rolling out gradually, so you may not have it yet.

## When does the Claude Code usage limit reset?

The five-hour limit resets in full five hours after your first message. The weekly limit resets at a fixed day and time assigned to your account, whenever you start using Claude. Both rules are in Anthropic's [usage limits guide](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work), and Settings, then Usage, shows your own times.

So a first message at 9am means a session reset at 2pm (9 + 5 = 14:00), however heavy the work in between.

You may not need to sit and wait. In version 2.1.234 or later, Claude Code can [wait in the open session and continue the task](https://code.claude.com/docs/en/interactive-mode#wait-for-a-usage-limit-to-reset) after the reset. This is on by default when you are signed in with your Claude plan and a limit stops Claude mid-task.

It does not start by itself in every case. The same section lists these exceptions:

- the reset is more than 24 hours away, as a weekly one can be
- you are in a Remote Control or agent team teammate session
- you hit an Opus or Sonnet limit while running a model outside that family.

In those cases, run `/rate-limit-options` and pick the row that starts "Wait here, then continue automatically". Keep the session open, because exiting ends the wait. Claude still asks for permissions as usual, so the task can pause on a prompt while you are away.

## How do you check your Claude Code usage?

Run `/usage` at the Claude Code prompt. According to [Claude Code's costs page](https://code.claude.com/docs/en/costs), subscribers see plan usage bars, activity stats and a breakdown on one screen. The dollar estimate there is meant for API users, so on Pro, Max or Ultra it is not your bill.

The breakdown shows what recent usage went to: skills, subagents, plugins and individual MCP servers, plus recommendations. Press `d` for the last 24 hours or `w` for the last 7 days. The [costs page](https://code.claude.com/docs/en/costs) says the figures are approximate and come from session history on that machine, so claude.ai and other devices are missing from it.

You can also open Settings, then Usage, in a browser. Anthropic's [best practices article](https://support.claude.com/en/articles/9797557-usage-limit-best-practices) says it shows progress bars for your five-hour and weekly limits, and when the weekly ones reset.

If the bars look fine but you see API charges, check your environment. The [plan article](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan) says an `ANTHROPIC_API_KEY` variable makes Claude Code use that key instead of your plan. Unset it and sign in with your plan account.

## What changes with the 2026 holiday usage offer?

For a fortnight, your usage goes twice as far on Pro, Max, Ultra, Team and seat-based Enterprise plans. The [holiday 2026 usage promotion](https://support.claude.com/en/articles/19096155-holiday-2026-usage-promotion) runs from 21 December 2026 at 11am PT to 3 January 2027 at 4pm PT, and applies by itself.

**Who gets it.** Your personal Claude account must have been created before 21 December 2026 at 10am PT. On Team and seat-based Enterprise plans, the [same cut-off](https://support.claude.com/en/articles/19096155-holiday-2026-usage-promotion) applies to when the organisation was created. Free and usage-based Enterprise plans are not included, and nor are some regulated and public-sector Enterprise organisations.

**How it counts.** What you use counts half as much towards your five-hour and weekly limits. Work that would normally add 10 points to a bar adds 5 (10 ÷ 2 = 5). What you had already used stays on the bar, and your normal reset times do not change.

**Fable.** Fable use counts half only on Max, Ultra and premium seats. On Pro and standard seats, Fable runs on usage credits, which the [offer does not cover](https://support.claude.com/en/articles/19096155-holiday-2026-usage-promotion).

### When should you use the one-off limit reset?

Use it when your weekly bar is at its highest before the deadline. Plans that started before 21 December at 10am PT get [one reset](https://support.claude.com/en/articles/19096155-holiday-2026-usage-promotion), which clears your five-hour and weekly usage, Fable's included. It expires on 24 December at 11:59pm PT. That is 25 December at 7:59am in the UK and 1:29pm in India.

The reset does not move your normal reset times. Just after your weekly reset it is worth little, because there is hardly anything to clear. If your weekly reset falls before the deadline, compare the bar just before it with where you expect to be on the 24th.

Look for it in Settings, then Usage. With usage credits turned on, you may not be offered it when you reach a limit.

## How can you make your Claude Code limit last longer?

Cut the context you resend. [Claude Code sends your whole conversation with every request](https://code.claude.com/docs/en/costs), so long sessions cost more per turn. These habits come from the same page:

1. Run `/clear` when you switch to unrelated work. It costs nothing, while `/compact` is itself a large request on a big context.
2. Use `/model` to drop to Sonnet for lighter, well-scoped tasks, and keep Opus for harder ones.
3. Lower the effort level with `/effort` for simple jobs.
4. Run `/mcp` and disable servers you are not using.
5. Move long instructions out of `CLAUDE.md` into skills, and keep that file under 200 lines.
6. Be specific. "Add input validation to the login function" reads fewer files than "improve this codebase".
7. Use plan mode on complex work, so a wrong direction is caught before it is built.
8. Watch subagents and scheduled loops, since each sends its own requests.

Then check `/usage` again after a day. Its recommendations point at the habits that account for your own usage, which beats any generic list.

## Can you watch the limit without stopping to check?

Yes, and Claude Code can do it without another app. The [error reference](https://code.claude.com/docs/en/errors) says you can add the `rate_limits` fields to a custom status line, or click the usage ring in the Desktop app.

If you want it outside the terminal, [Lintel](https://apps.apple.com/app/id6838205282) is the Mac notch app I make. It shows Claude plan limits on its Free plan and needs macOS 14 or later. This table describes the features. It is not a screenshot or a test result.

| What Lintel shows | What it needs | When it helps |
|---|---|---|
| Percentage left in each window, with reset times | Your claude.ai sign-in | Before you start a long task |
| A "runs out ~" projection | Your claude.ai sign-in | Deciding whether a task fits before the reset |
| Alerts at 20% and 10% left | Your claude.ai sign-in | Finishing a step before you are cut off |
| Today's tokens, cost estimate, burn rate, sessions and a 7-day view | Your `~/.claude` folder connected | Spotting a heavy day |
| Codex and OpenCode Go limits | Their folders connected once | Choosing which tool to use next |

Lintel counts down what is left, while Claude's Settings page shows what you have used. The 20% alert therefore matches a bar at 80% (100 − 20 = 80), and the 10% alert a bar at 90% (100 − 10 = 90). A sensible rule is to finish the current step at the first alert and start nothing new at the second.

Lintel only reports limits. It cannot raise or reset them, and for an Opus or Sonnet limit the message in Claude Code is what to go by. You can [see Lintel's plans](/#pricing), read the [privacy policy](/privacy.html) for what stays on your Mac, or get setup help on the [support page](/support.html).

:::cta link="https://apps.apple.com/app/id6838205282" button="Get Lintel free"
See your Claude limits in the notch while you work.
:::

## What this guide does not cover

Anthropic does not publish message counts or token allowances in the pages linked above, so this guide gives no quota numbers. Team and Enterprise admins can set their own limits, and those work differently. Limits can change, and Anthropic says it may adjust them at its discretion. Check Settings, then Usage, for your own account before you plan a long session.
