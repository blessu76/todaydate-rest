---
title: "Making room on a small screen"
date: 2026-12-11
time: "15:23"
description: "오늘 어때 runs in 12 languages on phones as narrow as 320 points, with larger text too. Here is how we check the screens and what the text does when space runs out."
category: process
lang: en
copy_review: iris
copy_review_date: 2026-12-04
---

A line that fits neatly in Korean can run a third longer in German or French, and a phone with larger text turned on has less room for any of it. 오늘 어때 ships in 12 languages, so every screen has to hold up on the smallest phones and with bigger text, not just on the device it was designed on.

## A grid of screens to check

Before a release, the main screens are tested automatically across a grid: all 12 languages, at two widths, 320 points, the narrowest phone width, and 375 points, and at two text sizes, the default and 1.3 times larger. The test fails if any text is cut off or runs past the number of lines it is allowed.

That grid has caught real problems. Cards on the home screen used to overlap the mode chip on small phones. The **100 Days** heading in the Collection broke onto a second line. Chapter banners sat too close to the character's face. Each of these was fixed, and the tests now keep watch for them.

## When a line is too long

Dialogue starts at its normal size and only gets smaller, never bigger. If a line does not fit in the dialogue box, the text shrinks one step at a time down to 12 points. The size is measured against the finished line, so it does not jump while the text is still appearing, and bold text is measured as bold. If a line still does not fit at 12 points, as can happen with the largest accessibility text sizes, the box scrolls instead of cutting it off.

Ending titles get similar care. A title starts large and can shrink to fit in two lines. We also check that the second line never holds only one or two characters, and in Korean, words are never split in the middle. These rules are tested with every ending title in all 12 languages, at several widths, using the real font.

## Letting things wrap

Some text is better wrapped than shrunk. With larger text, the release notes titles and the buttons on the ending screen now wrap onto more lines instead of being cut off. On the home screen, if there is not enough height left for the partner cards, the whole page scrolls so the start button and Settings are still within reach.

None of this is visible when it works. That is the point: the screen should simply fit, whichever phone and language you use.
