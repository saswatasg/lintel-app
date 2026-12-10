---
site: lintel
slug: clipboard-history-mac
title: "Clipboard history Mac: Spotlight, Maccy or Lintel?"
description: "Clipboard history Mac guide: see it with Spotlight in macOS 27, how long it keeps items, and when a free app like Maccy or Lintel suits you better."
date: 2026-12-01
updated: 2026-12-10
pillar: mac-productivity
targetKeyword: clipboard history mac
secondaryKeywords:
  - clipboard history mac shortcut
  - how to see clipboard history on mac
  - clipboard history mac free
answer: To see clipboard history on a Mac, press Command-Space to open Spotlight, then Command-4. Spotlight keeps only what its retention setting allows, so for long, pinned or private history use a clipboard manager such as Maccy.
faq:
  - q: What is the shortcut for clipboard history on a Mac?
    a: In macOS 27 the built-in route is two steps, according to Apple's guide. Press Command-Space to open Spotlight, then Command-4 to show the Clipboard. Apps like Maccy add one-key shortcuts.
  - q: Can I make Spotlight keep my clipboard for longer?
    a: MacRumors reported that macOS Tahoe 26.1 lets you choose 30 minutes, 8 hours or 7 days. Anything you need beyond that belongs in a clipboard manager that can pin items.
  - q: Is there a free clipboard manager for Mac?
    a: Yes. Maccy is open source and free, and Lintel's Free plan on the Mac App Store includes clipboard history. Spotlight's Clipboard also costs nothing.
  - q: Does Mac clipboard history save passwords?
    a: Apple warns that sensitive information may appear on the Clipboard in Spotlight. Maccy says it removes a password if your password manager removes it. Clear the history after copying anything secret.
  - q: How do I delete my clipboard history on a Mac?
    a: In Spotlight, open the Clipboard, click the button to the right of the search field and choose Clear History, as Apple's guide describes. Clipboard apps have their own clear or pause options.
  - q: Why can't I paste straight from my clipboard history?
    a: In Maccy, turn on Paste automatically in Preferences and add Maccy under Privacy & Security → Accessibility. Lintel's App Store edition copies the item and asks you to press Command-V yourself.
status: published
review:
  score: 87
  date: 2026-12-01
  round: 2
  verdict: publish
  p0: []
  fixes: []
backlogId: clipboard-history-mac
factcheck:
  date: 2026-12-10
  links: 6
  ok: 6
  dead: 0
  deadLinks: []
  blockedOrPdf: []
  unreachable: []
  unresolved: 0
  unresolvedFigures: []
  unverifiable: 0
  unverifiableFigures: []
publishedUrl: https://lintel.saswatasg.com/blog/clipboard-history-mac/
publishedAt: 2026-12-01T08:46:08.003Z
pr: https://github.com/saswatasg/lintel-app/pull/2
---

Search for "clipboard history mac" and you will find advice for apps and for Apple's own Spotlight. The free built-in option sits inside Spotlight. This guide shows that built-in route first, says honestly where it stops, and then helps you decide whether you need an app.

## How do you see clipboard history on a Mac?

You see clipboard history on a Mac through Spotlight. These steps follow [Apple's Mac User Guide for macOS 27](https://support.apple.com/guide/mac-help/mchl40d5b86b/mac):

1. Press **Command-Space** to open Spotlight.
2. Press **Command-4**, or click the clipboard button to the right of the search field.
3. The first time, macOS may ask whether to allow search results from the Clipboard. Click **Allow**.
4. Type to search your history. To use an item, click the button to the right of it, or select it and press **Command-C**, then click where you want it and press **Command-V**.

Apple's page also tells you how to wipe it: click the button to the right of the search field and choose **Clear History**.

Apple's guide offers macOS 27 and macOS Tahoe 26 versions. The retention choices covered below arrived in Tahoe 26.1, according to MacRumors.

## How long does Spotlight keep what you copy?

Spotlight keeps copied items only for a time window you choose. [MacRumors reported](https://www.macrumors.com/2025/11/04/more-spotlight-clipboard-settings-macos-26-1/) that macOS Tahoe 26.1 offers 30 minutes, 8 hours or 7 days, and added a button in System Settings → Spotlight to clear the stored clipboard data.

Apple's own guide for macOS 27 doesn't state a retention period or a default, so I don't either. Open System Settings → Spotlight on your Mac and read the option that is selected before you rely on it.

That window is the main difference between Spotlight and a clipboard manager. Spotlight is a search box over your recent copies. A manager is a place where things stay until you remove them.

A practical habit helps here. If you copy something you will need again tomorrow, such as a tracking number or a code snippet, paste it into a note straight away instead of trusting any clipboard window to hold it. Clipboard history is a safety net for mistakes, not a filing system.

## What does Spotlight's clipboard not do?

Spotlight's clipboard history is a search tool, so it leaves four jobs undone. Apple's guide describes none of them:

- Pinning: there is no step for keeping a favourite snippet at the top.
- A one-key shortcut: you need Command-Space, then Command-4.
- Protection for secrets: Apple's note is only that "sensitive information may appear on the Clipboard".
- Excluding apps: the guide lists no setting for ignoring copies from a chosen app, which Lintel's excluded-apps list does. Maccy offers ignore-by-type and Option-click options instead.

The right answer depends on how long you need things to stay and how sensitive your copies are. The table below sorts that out.

## Which clipboard history option should you pick?

Pick the built-in route if you only need to recover something copied in the last few hours or days. Pick an app if you want pins, a faster shortcut or control over what gets recorded.

| You need | Spotlight (macOS 27) | Maccy | Lintel |
|---|---|---|---|
| Cost | Included in macOS | Free, open source | Free plan |
| Open it | Command-Space, Command-4 | ⇧⌘C | ⌃⌥V |
| Filter or search | Search | Search | Filters by type |
| Pin favourites | Not in Apple's guide | Yes (Option-P) | Yes |
| Keeps secrets out | Apple warns they may appear | Drops a password your password manager removes; ignores some confidential copy types by default | Skips password-manager copies |
| Pause or ignore | Not in Apple's guide | Option-click the menu icon to ignore copies | Pause switch and excluded-apps list |
| Minimum macOS | Apple's guide covers 26 and 27 | 14 Sonoma | 14 Sonoma |
| Retention | 30 minutes, 8 hours or 7 days (MacRumors) | Not stated on maccy.app or the README | 20 to 200 items |

Maccy's row comes from [maccy.app](https://maccy.app/) and its [GitHub README](https://github.com/p0deje/Maccy/blob/master/README.md), read on 1 December 2026. Maccy does one job: keep your copy history at hand. Its README lists lightweight, keyboard-first, secure and private, and free. It is also on the Mac App Store, according to maccy.app. If selecting an item doesn't paste it, the README gives two fixes: turn on "Paste automatically" in Preferences, and add Maccy under System Settings → Privacy & Security → Accessibility.

## What does Lintel's clipboard do?

Lintel's clipboard keeps a history of text, links, code, images and files, and shows the app each item came from. It lives in the notch island and opens with ⌃⌥V.

Lintel is on the [Mac App Store](https://apps.apple.com/app/id6838205282), and the clipboard is part of its Free plan, which also includes the notch island, the launcher, music controls and AI usage limits. The paid plans on the [pricing section](/#pricing) add other features, not more clipboard.

What it does:

- Filters the history by type, and lets you pin favourites.
- Never records copies made by password managers.
- Has an excluded-apps list and a pause switch.
- Keeps between 20 and 200 items, which you set.
- Copies the item you pick, then you press ⌘V. Pasting straight into apps isn't allowed in the App Store edition.

Nothing leaves your Mac: Lintel has no accounts, no analytics and no servers of its own. The [privacy page](/privacy.html) says more. Where Lintel falls short: it needs macOS 14 Sonoma or later, and Maccy is open source under the MIT licence, so you can read its code.

## How do you set up Maccy?

Maccy is the quickest free app to try. From its README: download the latest release, or run `brew install maccy` if you use [Homebrew](https://brew.sh/). Then:

1. Press **⇧⌘C** to open Maccy, or click its menu bar icon.
2. Type what you want to find.
3. Press **Enter** to copy the item, or **Option-Enter** to copy and paste it.

If a shortcut clashes with another app, the README's FAQ explains how to reassign it. For Lintel's own setup, see the [support page](/support.html).

## How do you choose without regretting it?

Four questions settle most cases. Answer them in order and stop at the first yes.

1. Do you copy passwords, card numbers or private messages? Choose an app that skips password-manager copies, and clear the history after anything sensitive.
2. Do you reuse the same snippets, such as addresses or code? Choose an app with pinning, such as Maccy or Lintel. Spotlight's window will forget them.
3. Do you only want to undo "I copied over it"? Use Spotlight and set the window to 8 hours or 7 days.
4. Do you want it to open in one keystroke? Choose an app, since Spotlight needs two.

If you answered no four times, you don't need an app.

## Limits of this advice

I haven't tested every macOS release between 26 and 27 myself. The steps, the clear-history control and the Allow prompt come from Apple's macOS 27 page. The retention options come from MacRumors, not Apple. Maccy's behaviour comes from its own pages. Lintel's features come from its own documentation. Check Keyboard and Spotlight in System Settings on your Mac, since menus move between releases. For other questions, see the [Lintel FAQ](/#faq).
