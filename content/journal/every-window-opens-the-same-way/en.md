---
title: "Five windows that open the same way"
date: 2026-12-22
time: "14:22"
description: "How five menus in 오늘 어때 slide into view, how to close them and what happens to a character’s voice while you read."
category: design
lang: en
copy_review: iris
copy_review_date: 2026-12-19
---

Try opening the **Ending Collection** in 오늘 어때. Close it, open **Settings**, then look at the list under **Language**. The text changes, but your hand already knows where to go to close the window. **Points** and **Release notes** use the same design. We wanted the gestures you learn in any one of these five windows to carry over to the other four.

## How a window arrives

Each window slides up from the bottom of the screen. We set the opening animation to 320 milliseconds, about a third of a second. The return trip takes 220 milliseconds, a little faster because you’re already looking for what’s underneath. As the window rises, the game behind it dims. You can still see where you came from.

The window has rounded top corners and a short handle at the top, a hint that you can pull it down. On a wide screen, like a tablet or a phone turned sideways, it stops at a comfortable reading width instead of stretching from edge to edge.

## Five ways out

Depending on the window, you can use one of these gestures or buttons to close it.

- tap the dimmed game behind it,
- pull it down by its handle,
- use the back gesture or button on Android,
- tap **Close** where a window has one,
- or choose a language from the list.

The game uses a soft closing sound and a light vibration, each controlled by its own setting. You can keep the vibration and switch off **Sound effects**, for example. If two windows close less than 120 milliseconds apart, the game skips the second cue so you don’t get two sounds or vibrations in quick succession.

## Collection and Points take turns

The Ending Collection and Points open from the game’s main screens, and only one of them can be open at a time. A quick double tap won’t stack two windows on top of each other.

While either of them is open, the characters stop speaking. You opened the window to read your endings or check your points, so we keep the voice of the date from talking over you.

## How we keep the five windows consistent

All five menus use the same code to open a window. A check flags direct calls to several other ways of opening dialogs in the game. We also test the shared window itself. One test checks its position, timing, handle and dimmed background. Then it selects an item and checks the result. It opens the window again and taps outside to make sure that closing it this way leaves the selection empty.

It’s a quiet detail. If you never noticed it, it’s doing its job.
