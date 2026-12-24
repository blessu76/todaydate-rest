---
title: "How an ending arrives on screen"
date: 2026-12-14
time: "15:54"
description: "When a date in 오늘 어때 ends, the last scene, your date’s expression and a few floating hearts can share the screen. Here’s how the card moves and what changes for a farewell."
category: design
lang: en
copy_review: iris
copy_review_date: 2026-12-12
---

On the ending screen in 오늘 어때, the title, final line and buttons sit below an illustrated card. Flame, the game engine that also draws the scenes during play, animates that card. This is where you see the last scene of the date again and get a look at your date’s expression.

## Waiting for the pictures

The card loads the last scene’s background and your date’s expression separately. The background can begin fading in as soon as its own image is ready. The portrait and hearts follow once both loading attempts have finished. If an image fails to load, the animation still moves on.

## The background, the portrait and the hearts

The background fades in over 0.7 seconds. The card has rounded corners and a thin light edge, and it gets slightly darker toward the bottom. On wide screens, the card and the box for the final line below it both have a maximum width of 340 logical pixels.

Your date appears at the bottom of the card over 0.6 seconds, growing from half size with a slight bounce. This can overlap with the background fade. Your date smiles in the romantic and friendship endings and has a calm, familiar expression at a farewell. We wanted the face to suit a quiet goodbye.

In the romantic and friendship endings, hearts float up while the portrait is coming into view. Up to 22 can be in the air at once in the romantic ending, in shades of pink and gold, and up to 9 in the friendship ending, in mint and pink. Each heart sways a little and fades in about two to three seconds. New hearts can appear during the first five seconds after the images finish loading. The ones already in the air then finish their climb.

## A quiet farewell

The goodbye ending has no hearts at all. It keeps only the background fade and the expression, and the whole thing settles in about a second and a half. A burst of floating hearts after a goodbye would say something the scene did not.

The sound follows the same idea. The goodbye ending gets a quieter cue, and the other two endings get a brighter one with a stronger vibration.

## Then it stops

The engine pauses once the hearts have faded and the last frame stays on screen while you read the final line. The ten-second limit starts when the two attempts to load the images end.

Then the card is still, with time to take in the picture and the last line.
