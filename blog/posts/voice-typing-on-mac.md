---
site: lintel
slug: voice-typing-on-mac
title: "Voice typing on Mac: set it up, fix it, or pick an app"
description: Voice typing on Mac is free and built in, nothing to install. Turn on Dictation, learn the spoken commands, fix it when it stops, and see when an app helps.
date: 2026-12-15
updated: 2026-12-15
pillar: voice
targetKeyword: voice typing on mac
secondaryKeywords:
  - how to use voice typing on mac
  - voice typing mac shortcut
  - mac dictation not working
answer: Turn on Dictation in System Settings → Keyboard → Dictation, click into any text field, press your Dictation shortcut and speak. Press Escape or the same shortcut to stop. Dictation also stops by itself after 30 seconds of silence.
faq:
  - q: What is the shortcut for voice typing on a Mac?
    a: You choose it. In System Settings → Keyboard → Dictation, open the Shortcut pop-up menu and pick one, such as Press Fn Key Twice, or choose Customize and press your own keys. Edit → Start Dictation works in any app too.
  - q: Why does voice typing stop on my Mac after a few seconds?
    a: Mac Dictation stops by itself when it hears no speech for 30 seconds, according to Apple's guide. There is no limit on length while you keep talking. Press the shortcut again to restart, and check that Voice Control is off.
  - q: How do I fix a wrong word after voice typing on a Mac?
    a: Apple's guide says Dictation underlines words it is unsure of in blue. Click the underlined word and pick an alternative, or type or dictate the right word over it.
  - q: How do I add punctuation when I voice type on a Mac?
    a: Say the name of the mark, such as "comma", "full stop" or "question mark". In supported languages, Dictation also adds commas, full stops and question marks for you, unless you turn off Auto-punctuation.
  - q: Can I voice type in more than one language on a Mac?
    a: Yes, but you add each language yourself. Click Edit next to Languages in the Dictation settings and pick a language and region. Apple's guide describes switching between them by hand, from the label next to the cursor or the Globe key.
  - q: Is there a free way to voice type on a Mac?
    a: Yes. Dictation is built into macOS and costs nothing. Lintel's App Store listing puts its voice typing in the Pro plan, so the free route is Apple's Dictation.
status: draft
review:
  score: 86
  date: 2026-12-15
  scores:
    answer: 14
    evidence: 18
    originality: 14
    usefulness: 13
    clarity: 9
    honesty: 9
    searchAi: 9
  p0: []
  round: 2
  verdict: publish
  note: Round 1 scored 80 (no P0); Opus revision resolved all fixes.
factcheck:
  date: 2026-12-15
  links: 4
  ok: 4
  dead: 0
  deadLinks: []
  blockedOrPdf: []
  unreachable: []
  unresolved: 0
  unresolvedFigures: []
  unverifiable: 0
  unverifiableFigures: []
---

Voice typing on Mac is free and already built in: it is the Dictation feature in macOS. The pages I read on 15 December 2026 were Apple's own guide and guides from ClickUp, MacPaw, Granola and Raycast. They cover the same basics: open System Settings, switch Dictation on, press a shortcut, and expect it to stop after 30 seconds of silence.

This guide keeps those basics and adds three things. It lists the smaller details on Apple's pages that are easy to miss, a fix-by-symptom table built only from Apple's troubleshooting page, and a short test for deciding whether you need an app at all. For most people writing in English, the free route is enough.

## How do you turn on voice typing on a Mac?

Turn on Dictation in Keyboard settings, then press your shortcut in any text field. There is nothing to install. These steps follow Apple's [Dictation guide in the Mac User Guide](https://support.apple.com/guide/mac-help/use-dictation-mh40584/mac), read on 15 December 2026:

1. Choose Apple menu → **System Settings**, then click **Keyboard** in the sidebar.
2. Go to **Dictation**, turn it on, then click **Enable**. macOS may ask whether to share audio recordings to improve Siri and Dictation. **Not Now** declines.
3. Click the **Shortcut** pop-up menu and pick how to start Dictation. Apple's page names **Press Fn (Function) Key Twice** as one option. To set your own, choose **Customize** and press the keys, for example Option-Z.
4. Click into a text field in any app and press your shortcut. You can also choose **Edit → Start Dictation** from the menu bar, or press the Microphone key if your keyboard has one.
5. Speak when the cursor pulses or you hear the tone. To stop, press Escape, the Microphone key or your shortcut.

Apple's guide says you can dictate text of any length without a timeout. Dictation does stop when it hears no speech for 30 seconds, so a long pause to think ends the session. Press the shortcut again to carry on.

Two details from the same page save time. On a Mac with Apple silicon, you can keep typing while Dictation listens, and it resumes when you stop typing. Words Dictation is unsure of are underlined in blue; click one to pick an alternative.

On my Mac, English Dictation worked with no issues when I tested it on 3 December 2026. That is one test, on one Mac, with one voice, so treat it as a data point rather than a promise.

## Which spoken commands work when you voice type?

Say the name of a punctuation mark, or a formatting command, while you speak. Apple lists them all in its [commands for dictating text](https://support.apple.com/guide/mac-help/commands-for-dictating-text-on-mac-mh40695/mac), which it says are always available while you dictate. The ones you will use most:

| You say | What you get | Type of command |
| --- | --- | --- |
| "comma" | , | Punctuation |
| "period" or "full stop" | . | Punctuation |
| "question mark" | ? | Punctuation |
| "exclamation mark" | ! | Punctuation |
| "new line" | Starts a new line | Formatting |
| "new paragraph" | Starts a new paragraph | Formatting |
| "all caps" | The next word in capitals | Capitalisation |

The Dictation guide adds that "new line" is equivalent to pressing Return once and "new paragraph" to pressing it twice. The line breaks appear when you finish dictating, not as you speak.

In supported languages, Dictation also inserts commas, full stops and question marks for you. You can turn that off with **Auto-punctuation** in Dictation settings. If your text arrives with no punctuation at all, check that setting first.

## Why does voice typing stop working on a Mac?

Usually a setting, the microphone, or Voice Control. Every row in this table comes from Apple's [Dictation troubleshooting page](https://support.apple.com/guide/mac-help/mchlc480652b/mac) or its Dictation guide. Work from the top, because the first rows take seconds to check.

| Symptom | What to check | Apple page |
| --- | --- | --- |
| Dictation seems unavailable | Voice Control is on. When it is, standard Dictation isn't available | Dictation guide |
| The shortcut does nothing | Dictation is on, and you are pressing the shortcut set in the Shortcut pop-up menu | Troubleshooting |
| Your Mac doesn't respond to your voice | In System Settings → Sound → Input, select the microphone and raise its input volume | Troubleshooting |
| It listens to the wrong microphone | In Dictation settings, set **Microphone source** to the one you use | Dictation guide |
| Words come out wrong or are missed | The microphone is not covered by clothing or your body; background noise is low | Troubleshooting |
| Text arrives in the wrong language | The correct language and region are chosen in Dictation settings | Troubleshooting |
| It stops mid-thought | 30 seconds of silence ends the session; press the shortcut again | Troubleshooting |

Apple also suggests a headset microphone in a noisy or echoing room. I have not tested these fixes against a fault on my own Mac, so they are Apple's list, put in symptom order.

## Does voice typing on a Mac work offline?

Sometimes. It depends on your language and your Mac, and your Keyboard settings tell you which. Apple's troubleshooting page says you may need an internet connection. It also says the text under **Dictation** in Keyboard settings shows whether you need one, or whether your voice and transcripts are processed on your device.

So check that line rather than guessing. Apple's [Dictation guide](https://support.apple.com/guide/mac-help/use-dictation-mh40584/mac) adds that with Apple Intelligence in macOS 27, Dictation uses an on-device model to improve spelling, punctuation and capitalisation. That applies in English, on Macs with M3 or later and at least 12GB of unified memory. The page frames this as better accuracy; it does not promise offline use on its own.

## How do you voice type in another language on a Mac?

Add the language in Dictation settings, then switch to it before you speak. Apple's guide says to click **Edit** next to **Languages**, then select a language and region. With more than one language set up, you switch by clicking the language label next to the cursor, or by pressing the Globe key.

Apple also says Dictation is not available in all languages or regions, and features vary. For Hindi and Hinglish, I wrote a separate guide to [Hindi voice typing on a Mac](/blog/hindi-voice-typing-on-mac/), with a 30-second test for mixed-language sentences.

## Is built-in Dictation enough, or do you need an app?

Yes, for most people writing English, built-in Dictation is enough. It is free, it types where your cursor is, and it handles spoken punctuation. An app earns its place only when one of these gaps costs you time.

| You need | Built-in Dictation | Lintel voice typing | Source for Lintel |
| --- | --- | --- | --- |
| Price | Free, built into macOS | In the Pro plan | App Store listing |
| Start | Your chosen shortcut | Hold a key, speak, let go | App Store listing |
| English, Hindi or Bengali in one sentence | Switch languages by hand | Mixed in one sentence | App Store listing |
| Where speech is recognised | Check your Keyboard settings | On your Mac | App Store listing |
| Where the text goes | Types at the cursor | Copied for you; you press ⌘V | Lintel's site and feature list |
| Your own names and phrases | Not covered in Apple's guide | Personal dictionary and snippets | App Store listing |
| macOS needed | Varies by feature and language | macOS 26 or later for voice typing | Lintel's plan notes |

The ⌘V row matters most. Lintel's text lands on the clipboard because pasting straight into other apps is not allowed in the App Store edition. If you are used to text appearing at the cursor, that is one extra keystroke.

Lintel is my app. Its [App Store listing](https://apps.apple.com/us/app/lintel-voice-typing-notch/id6838205282), read on 15 December 2026, says "Pro: voice typing, meeting notes and the teleprompter". It shows Pro at $5.99 and $49.99, which Lintel's own pricing notes give as the monthly and yearly prices, and a 7-day trial with every feature unlocked. The listing says the app needs macOS 14 or later. That covers the rest of the app; voice typing itself needs macOS 26 or later, and Hindi and Bengali need an Apple silicon Mac with macOS 27 or later. The [voice typing section of the Lintel site](/#voice) shows how it works, and the [privacy policy](/privacy.html) covers audio.

:::cta link="https://apps.apple.com/app/id6838205282" button="Try Lintel free for 7 days"
If the checklist below says Dictation is not enough, try Lintel's voice typing for a week before you pay.
:::

## A 5-minute checklist before you pay for anything

Run this once, and you will know whether built-in Dictation is enough for you:

1. Turn Dictation on and pick a shortcut you can press without looking.
2. Dictate one paragraph of what you actually write, with names and numbers in it.
3. Say your punctuation out loud for one sentence, and see whether auto-punctuation handles the rest.
4. Read the Dictation line in Keyboard settings to see whether processing stays on your Mac.
5. Count the words you had to fix. If fixing took longer than typing would have, try an app.

This checklist is mine, not Apple's, and "longer than typing" is a judgement call. The point is to test your own words, not a demo sentence.

## Where this falls short

Apple changes Dictation between macOS releases, and its guide has a page for each version. The steps here come from the macOS 27 version, so check your own Keyboard settings against them. I tested macOS Dictation only in English, on one Mac, with one voice. I have not tested Hindi or Hinglish in macOS Dictation.

Lintel's details come from its App Store listing and its own site on 15 December 2026. Plans can change, so confirm on the App Store page before you buy. The [support page](/support.html) explains what the app does and doesn't do.
