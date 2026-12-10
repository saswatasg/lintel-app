---
site: lintel
slug: hindi-voice-typing-on-mac
title: "Hindi voice typing on Mac: what macOS 27 supports"
description: Set up Hindi voice typing on a Mac with Apple's macOS 27 steps, see what Hindi dictation lacks, test Hinglish in 30 seconds and compare apps.
date: 2026-12-03
updated: 2026-12-10
pillar: voice
targetKeyword: hindi voice typing on mac
secondaryKeywords:
  - hindi dictation mac
  - how to do hindi voice typing in laptop
  - hinglish voice typing
answer: Apple lists Hindi (India) for macOS Dictation, so you can type Hindi by voice on a Mac. Add it in System Settings → Keyboard → Dictation → Languages, then press your Dictation shortcut. Apple doesn't list Hindi for on-device dictation or auto-punctuation, and I haven't tested Hindi or Hinglish dictation on my Mac, so run the 30-second test below before you pick an app.
faq:
  - q: Does Mac dictation support Hindi?
    a: Mac dictation supports Hindi (India), according to Apple's macOS feature availability page. Add it in System Settings → Keyboard → Dictation by clicking Edit next to Languages. Then click the language next to the cursor, or press the Globe key, to pick Hindi before you speak.
  - q: Can I voice type in Bengali on a Mac?
    a: Bengali voice typing on a Mac needs something other than built-in Dictation, which doesn't list Bengali. Google Docs voice typing lists Bengali (India) in the browser, and Soniox lists Bengali too. Lintel, on the Mac App Store, includes Bengali in its Pro plan.
  - q: Does Hindi dictation on a Mac work offline?
    a: Hindi dictation on a Mac should be treated as online. Apple's feature list doesn't include Hindi (India) for on-device dictation, and Apple's troubleshooting guide says you may need an internet connection. The Dictation section of your Keyboard settings shows whether dictation is processed on your Mac.
  - q: How do I switch between Hindi and English while dictating on a Mac?
    a: Switching languages in Mac dictation is manual in Apple's guide. Click the language shown next to the cursor, or press the Globe key and choose another. Apple doesn't say whether Hindi (India) dictation keeps English words that come mid-sentence, so test one Hinglish sentence before relying on it.
  - q: Why does my Mac stop dictating in the middle?
    a: Mac dictation stops on its own when it hears no speech for 30 seconds, according to Apple's guide for macOS 27. There is no time limit while you keep talking. Pause briefly rather than going quiet, or press your Dictation shortcut again to restart.
  - q: Is there a free Hindi voice typing app for Mac?
    a: Apple's built-in Dictation is free and types Hindi (India) into any app. Voice In is free for up to 60 minutes of Hindi a day in Chrome and Edge. Soniox starts free with weekly credits, and Superwhisper's free plan includes its Whisper models.
  - q: Is Hindi voice typing on a Mac private?
    a: Privacy depends on the tool you pick. Apple's guide says your Keyboard settings show whether dictation is processed on your Mac. Voice Type, VoiceInk and Superwhisper say their local models run on your Mac. Soniox and Voice In both need an internet connection to work.
status: published
backlogId: hindi-voice-typing-mac
factcheck:
  date: 2026-12-10
  links: 13
  ok: 13
  dead: 0
  deadLinks: []
  blockedOrPdf: []
  unreachable: []
  unresolved: 0
  unresolvedFigures: []
  unverifiable: 0
  unverifiableFigures: []
  accept:
    - figure: $19.99
      url: https://apps.apple.com/app/id6736525125
      seen: "3 Dec 2026, Mac App Store listing 'Voice Type: Offline Dictation': 'Every transcription feature is free for 7 days. Then unlock lifetime access for US $19.99.' In-App Purchase listed at $19.99. The App Store returned 429 to WebFetch; read via curl."
review:
  score: 87
  date: 2026-12-03
  scores:
    answer: 14
    evidence: 18
    originality: 17
    usefulness: 13
    clarity: 8
    honesty: 9
    searchAi: 8
  p0: []
  round: 3
  verdict: publish
  note: Rounds 69 and 71 on 1 Dec (blocked on untested Hinglish claims); 87 on 3 Dec after a supervised rework Saswata asked for, using only tested facts (English Dictation works on Saswata's Mac, 3 Dec 2026) and documented ones. Reviewer honesty fixes applied after round 3.
publishedUrl: https://lintel.saswatasg.com/blog/hindi-voice-typing-on-mac/
publishedAt: 2026-12-03T07:04:04.774Z
pr: https://github.com/saswatasg/lintel-app/pull/4
---

Search for Hindi voice typing on Mac and you get general Mac dictation guides and app makers' own pages. The ones I read didn't check which Dictation features Apple gives Hindi in macOS 27, or explain how to check Hinglish, the mix of Hindi and English many people speak in one sentence.

Most guides treat Hindi as English dictation with a different language picked. Apple's own feature list names Hindi (India) for Dictation but not for on-device processing or auto-punctuation. So the useful order is: set it up, run a 30-second test, and only then pay for an app.

## How do you turn on Hindi voice typing on a Mac?

Hindi voice typing on a Mac uses the Dictation feature built into macOS, so there is nothing to install. These steps follow Apple's [Mac User Guide for macOS 27](https://support.apple.com/guide/mac-help/use-dictation-mh40584/mac), checked on 3 December 2026:

1. Choose Apple menu → **System Settings**, then click **Keyboard** in the sidebar. You may need to scroll down.
2. Go to **Dictation** and turn it on, then click **Enable**. If your Mac asks about improving Siri and Dictation, choose **Share Audio Recordings** or **Not Now**. You can change this later in Privacy & Security → Analytics & Improvements.
3. Click **Edit** next to **Languages**, then select **Hindi (India)**. Keep an English option selected if you dictate in both.
4. Click the **Shortcut** pop-up menu and choose how to start Dictation, or choose **Customize** and press your own keys. A Microphone key, if your keyboard has one, works too.
5. Click into a text field in any app, press your shortcut (or choose **Edit → Start Dictation**) and speak.
6. To change language, click the language shown next to the cursor, or press the Globe key (if available) and choose Hindi.
7. To stop, press Escape, the Microphone key or your Dictation shortcut.

Apple's guide says you can dictate text of any length without a timeout. Dictation does stop by itself when it hears no speech for 30 seconds. The guide also says your Keyboard settings show whether dictation is processed on your Mac, so check that line after you add Hindi.

## What does Hindi dictation on a Mac not get?

Hindi dictation on a Mac gets fewer features than English (India). Apple's [macOS feature availability page](https://www.apple.com/macos/feature-availability/) (titled "macOS Golden Gate", the name of macOS 27) lists every Dictation feature with its languages. These are the rows that matter in India, as listed on 3 December 2026:

| Dictation feature | English (India) | Hindi (India) | Other Indian languages |
| --- | --- | --- | --- |
| Dictation | Listed | Listed | Not listed |
| On-Device and Modeless Dictation | Listed | Not listed | Not listed |
| Auto-Punctuation | Listed | Not listed | Not listed |
| Dictate Emoji | Listed | Not listed | Not listed |
| More advanced Dictation (Apple Intelligence) | Listed | Not listed | Not listed |

Hindi isn't listed for on-device dictation, so plan on a connection. Apple's [Dictation troubleshooting guide](https://support.apple.com/guide/mac-help/mchlc480652b/mac) says you may need an internet connection, and that you can check whether your speech is processed on your device.

Auto-punctuation isn't listed for Hindi either, so read your text back and add commas and full stops yourself. The new Apple Intelligence dictation in macOS 27 improves spelling, punctuation and capitalisation with an on-device model. The Dictation guide linked above says it works in English, on Macs with M3 or later and at least 12GB of unified memory.

No other Indian language appears in the Dictation list at all. Bengali, Tamil, Telugu and Marathi speakers need one of the apps further down.

## Does macOS Dictation handle Hinglish?

I don't know yet, and Apple's guide doesn't say. Apple describes switching languages by hand: you click the language next to the cursor or press the Globe key. It doesn't say whether Hindi (India) dictation keeps an English word like "meeting" when it comes mid-sentence.

On 3 December 2026 I tested macOS Dictation in English on my own Mac, and it worked with no issues. I haven't tested Hindi (India) or Hinglish in macOS Dictation. Rather than guess, run this 30-second test yourself before you pay for an app:

1. Add Hindi (India) as a dictation language (steps above) and open Notes.
2. Start Dictation. If the language next to the cursor isn't Hindi, click it and choose Hindi (India).
3. Say a Hinglish sentence: "kal ki meeting reschedule kar do".
4. Still on Hindi (India), say an English-only sentence: "Please send me the report by Friday."
5. Stop Dictation and read what it typed. Then switch to English and say the Hinglish sentence again.

Here is what to look for in the result:

| Check | What to look for | What it means for you |
| --- | --- | --- |
| Script | Devanagari (कल की मीटिंग) or English letters (kal ki meeting) | Devanagari suits documents; English letters suit WhatsApp and Slack |
| English words in the Hinglish sentence | "meeting" and "reschedule" as English words, in Devanagari, or as wrong words | Wrong words mean fixing every mixed sentence by hand |
| The English-only sentence | Correct English, or English sounds turned into Hindi words | If it's wrong, you switch language by hand for English sentences |
| Punctuation | Any commas or full stops | Hindi isn't listed for auto-punctuation, so expect to add them |

If both sentences come out the way you want, macOS Dictation is free and enough. If the English words break, or you need a different script, the apps below are worth a trial.

## Which apps handle Hindi voice typing on a Mac today?

Several apps type Hindi on a Mac today, some online and some on the device. I checked each one against its own pages on 3 December 2026. What follows is what they say, not my test results.

### Online: Soniox, Voice In and Google Docs

[Soniox](https://soniox.com/soniox-app/voice-typing/hindi) is a Mac and Windows app that types into any app. Its Hindi page lists Hindi among 60+ languages and lists "Handles accents and language switches mid-sentence" as a feature. It needs an internet connection for Hindi, and it is free to start, with free credits added every week. Soniox says it never stores your audio; the page doesn't say which script Hindi comes out in.

[Voice In](https://dictanote.co/voicein/languages/hindi/) is a Chrome and Edge extension with a Hindi (India) dialect. It types into the text box you click on websites such as Gmail and WhatsApp Web, so it won't help in Notes or Mail. Its page says your browser's speech recognition does the work, your audio and text aren't sent to Voice In's servers, and you need an internet connection. It is free for up to 60 minutes of Hindi a day, and the page doesn't mention mixed Hindi and English.

[Google Docs voice typing](https://support.google.com/docs/answer/4492226) works in Chrome, Edge and Safari; start it from **Tools → Voice typing** in a doc. It lists Hindi, Bengali (India), Gujarati, Kannada, Malayalam, Marathi, Nepali, Tamil (India) and Urdu (India), plus English (India). Google says your browser controls the speech-to-text service. It also warns that punctuation may not work in every language and that voice commands are English only.

### On your Mac: Voice Type, VoiceInk and Superwhisper

These three can run speech models on your Mac with no internet connection once a model is downloaded. None of the pages I read says how they handle Hinglish, or which script Hindi comes out in. Run the same 30-second test in the trial or free plan.

[Voice Type: Offline Dictation](https://apps.apple.com/app/id6736525125) runs Whisper and Cohere Transcribe models entirely on your Mac and types into any Mac app. It can detect the spoken language or let you pick it. Every transcription feature is free for 7 days, then lifetime access is US $19.99, and it needs macOS 13.4 or later. The Cohere Transcribe languages on the listing don't include Hindi, and the listing doesn't say which languages its Whisper models cover.

[VoiceInk](https://tryvoiceink.com/) transcribes on your Mac without an internet connection once you download a local model such as Whisper or Parakeet. It pastes the text at your cursor in any app. Its [local models guide](https://tryvoiceink.com/docs/local-models) names Hindi for one model, Nemotron Multilingual. VoiceInk is open source, costs $25 once for one Mac and needs macOS 15 or later; local models work best on Apple silicon.

[Superwhisper](https://superwhisper.com/) says it works offline, types anywhere you can type, and supports 100+ languages and dialects; its homepage doesn't name Hindi. Its [language detection guide](https://superwhisper.com/docs/common-issues/language-detection) says to use the Automatic language setting only when you mix languages inside one dictation. It also says Automatic sometimes defaults to English because it can't predict the language. The free plan includes unlimited use of Whisper models, and offline models run best on Apple silicon.

## Where does Lintel fit for Hinglish?

Lintel is my app, available on the [Mac App Store](https://apps.apple.com/app/id6838205282), and its voice typing writes Hinglish in English letters on your Mac. I also tested the speech engine Apple gives app developers in macOS 27. That engine is not the Dictation feature in System Settings, so these notes don't tell you how Dictation behaves. On my Mac on 25 November 2026:

- It offered 14 Indian languages, including Hindi, Bengali, Tamil and Telugu, plus a "Multiple languages (India)" model. One download of about 325 MB installed them all.
- The combined model followed me between English, Hindi and Bengali in one stream, switching by itself.
- It wrote the Indian languages in English letters (romanised), the way people type them in chats.

Lintel's voice typing is built on that model: 14 Indian languages and English share one Apple model that follows the speaker between them, even mid-sentence. For Hindi you can also download an optional on-device Hinglish model, a 1.5 GB download. Hindi comes out in English letters. That suits WhatsApp and Slack, and it is the wrong choice for a Devanagari document.

Recognition runs on your Mac for languages macOS has an on-device model for, and audio is never saved or sent. Hindi and Bengali need an Apple silicon Mac with macOS 27 or later. You hold a key, speak, and the text is copied for you to paste with ⌘V. Voice typing is free for 2,000 words a week and unlimited with Pro ($5.99 a month, 7 days free), and the [privacy policy](/privacy.html) covers how Lintel handles audio.

:::cta link="https://apps.apple.com/app/id6838205282" button="Download on the Mac App Store"
Lintel puts voice typing in English, Hindi and Bengali in your Mac's notch: hold a key, speak, press ⌘V.
:::

## Which Hindi voice typing option should you use?

Pick by where the text has to go, whether you mix languages, and whether audio may leave your Mac. This summary comes from Apple's pages and each tool's own pages, read on 3 December 2026:

| Option | Where it types | Hindi | Mixed Hindi and English | Where speech is processed | Cost |
| --- | --- | --- | --- | --- | --- |
| macOS Dictation | Any app | Hindi (India) | Manual switching in Apple's guide; untested here | Hindi not listed for on-device | Built in |
| Google Docs voice typing | Google Docs, Slides speaker notes | Yes | Not stated | Your browser's speech service | Included with Docs |
| Soniox | Any app | Yes | Says it handles switches mid-sentence | Online (needs internet) | Free to start, weekly credits |
| Voice In | Websites in Chrome and Edge | Hindi (India) | Not stated | Browser speech service, online | Free for 60 minutes a day |
| Voice Type: Offline Dictation | Any Mac app | Not stated on the listing | Detects the spoken language; mixing not stated | On your Mac | 7 days free, then one purchase |
| VoiceInk | Any app | Named for one local model | Not stated | On your Mac with local models | One-time licence |
| Superwhisper | Any app | Not named on its homepage | Use Automatic when mixing | On your Mac with local models | Free plan; paid Pro |
| Lintel | Copies text to paste with ⌘V | Yes, in English letters | Followed language switches in my test of Apple's developer engine | On your Mac, for languages with an on-device model | Free for 2,000 words a week; unlimited with Pro |

Some quick rules:

| If you need to... | Try |
| --- | --- |
| Type Hindi into Mail, Notes or WhatsApp today, free | macOS Dictation with Hindi (India), after the 30-second test |
| Dictate into a Google Doc, including Bengali, Marathi or Tamil | Google Docs voice typing |
| Mix Hindi and English, and online is fine | Soniox, which claims mid-sentence switching |
| Keep audio on your Mac today | Voice Type, VoiceInk or Superwhisper, after testing Hindi in the trial or free plan |
| Hinglish in English letters, on your Mac | Lintel |
| Dictate Telugu or Punjabi | Not in macOS Dictation or Google Docs; Soniox lists both |

## Can you type Hindi on a Mac without voice?

Typing Hindi with a keyboard works on any Mac, and it is the fallback when dictation mishears names. [Apple's guide to writing in another language](https://support.apple.com/guide/mac-help/write-in-another-language-on-mac-mchlp1406/mac) gives the macOS 27 steps. Open System Settings → Keyboard, go to **Text Input** and click **Edit**, click the Add button, search for Hindi, select an input source and click **Add**.

Switch input sources from the Input menu in the menu bar, or press Control-Space bar to go back to the last one you used. Dictate first, then fix names with the keyboard. If you paste dictated text a lot, the guide to [clipboard history on a Mac](/blog/clipboard-history-mac/) shows how to get older copies back.

## Where this falls short

Apple changes its language lists with each macOS release. The tables above reflect Apple's pages on 3 December 2026, so check your own Keyboard settings.

I have tested macOS Dictation only in English. Hindi (India) and Hinglish in macOS Dictation are untested here, which is why the 30-second test is in this guide. Claims about Soniox, Voice In, Google Docs, Voice Type, VoiceInk and Superwhisper come from their own pages, not my tests.

My notes on Apple's developer speech engine come from one Mac and one voice, and your accent and microphone will change the results. The [support page](/support.html) has more on how Lintel works.
