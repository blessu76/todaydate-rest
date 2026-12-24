---
title: "Das letzte Bild des Dates"
date: 2026-12-14
time: "15:54"
description: "Wenn ein Date in 오늘 어때 endet, können die letzte Szene, der Gesichtsausdruck deines Gegenübers und schwebende Herzen auf demselben Bild erscheinen. So bewegt sich die Karte und so verändert sie sich beim Abschied."
category: design
translation_of: en
lang: de
copy_review: iris
copy_review_date: 2026-12-12
---

Auf dem Endbildschirm von 오늘 어때 stehen der Titel, die letzte Dialogzeile und die Schaltflächen unter einer illustrierten Karte. Flame, die Spiel-Engine, die auch die Szenen im Spiel zeichnet, animiert diese Karte. Darauf siehst du die letzte Szene des Dates und den Gesichtsausdruck deines Gegenübers.

## Warten auf die Bilder

Die Karte lädt den Hintergrund der letzten Szene und das Porträt getrennt. Der Hintergrund kann eingeblendet werden, sobald sein Bild bereit ist. Porträt und Herzen warten, bis beide Ladeversuche abgeschlossen sind. Die Animation kann dann auch weiterlaufen, wenn eine Datei nicht geladen werden konnte.

## Hintergrund, Porträt und Herzen

Der Hintergrund der letzten Szene wird in 0,7 Sekunden eingeblendet. Die Karte hat runde Ecken und einen schmalen hellen Rand. Nach unten wird sie etwas dunkler. Auf einem breiten Bildschirm sind die Karte und das Feld für die letzte Zeile höchstens 340 logische Pixel breit.

Dein Gegenüber erscheint unten auf der Karte in 0,6 Sekunden. Das Porträt wächst mit einem leichten Federn von halber auf volle Größe, was sich mit dem Einblenden des Hintergrunds überschneiden kann. Beim Liebes- und beim Freundschaftsende lächelt dein Gegenüber. Beim Abschied wirkt das Gesicht ruhig und vertraut. So passt der Ausdruck zu einem stillen Lebewohl.

Beim Liebes- und beim Freundschaftsende steigen Herzen auf, während das Porträt erscheint. Beim Liebesende schweben bis zu 22 Herzen gleichzeitig in Rosa- und Goldtönen, beim Freundschaftsende bis zu 9 in Mintgrün und Rosa. Jedes Herz schwingt leicht hin und her und verblasst nach etwa zwei bis drei Sekunden. Neue Herzen können in den ersten fünf Sekunden nach dem Laden der beiden Bilder erscheinen. Danach steigen nur noch die Herzen weiter, die schon in der Luft sind.

## Ein stiller Abschied

Das Abschiedsende hat überhaupt keine Herzen. Es behält nur das Einblenden des Hintergrunds und den Ausdruck, und alles kommt nach etwa anderthalb Sekunden zur Ruhe. Ein Schwarm schwebender Herzen nach einem Abschied würde etwas sagen, das die Szene nicht gesagt hat.

Der Ton folgt derselben Idee. Das Abschiedsende bekommt einen leiseren Klang, die beiden anderen Enden einen helleren mit einer stärkeren Vibration.

## Dann hält es an

Sind die Herzen verblasst, pausiert die Engine und das letzte Bild bleibt beim Lesen der letzten Zeile stehen. Die Animation dauert höchstens zehn Sekunden, gerechnet ab dem Ende beider Ladeversuche.

Dann ruht die Karte und du kannst das Bild und die letzte Zeile in Ruhe auf dich wirken lassen.
