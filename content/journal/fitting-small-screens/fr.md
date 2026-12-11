---
title: "Faire de la place sur un petit écran"
date: 2026-12-11
time: "15:23"
description: "오늘 어때 tourne en 12 langues sur des téléphones de 320 points de large, et aussi avec du texte agrandi. Voici comment nous vérifions les écrans et ce que fait le texte quand la place manque."
category: process
translation_of: en
lang: fr
copy_review: iris
copy_review_date: 2026-12-04
---

Une ligne qui tient tout juste en coréen peut s’allonger d’un tiers en allemand ou en français, et un téléphone réglé avec un texte plus grand laisse moins de place, quelle que soit la langue. 오늘 어때 est disponible en 12 langues : chaque écran doit donc tenir sur les plus petits téléphones et avec un texte agrandi, pas seulement sur l’appareil pour lequel il a été dessiné.

## Une grille d’écrans à vérifier

Avant chaque version, les écrans principaux sont testés automatiquement selon une grille : les 12 langues, deux largeurs, 320 points (la largeur de téléphone la plus étroite) et 375 points, et deux tailles de texte, la taille par défaut et une taille 1,3 fois plus grande. Le test échoue si un texte est coupé ou dépasse le nombre de lignes autorisé.

Cette grille a repéré de vrais problèmes. Sur les petits téléphones, les cartes de l’écran d’accueil chevauchaient le bouton de mode. Le titre **100 jours** de la collection passait sur deux lignes. Les bandeaux de chapitre arrivaient trop près du visage du personnage. Tout cela a été corrigé, et les tests veillent désormais à ce que ça ne revienne pas.

## Quand une ligne est trop longue

Les dialogues partent de leur taille normale et ne peuvent que rapetisser, jamais grandir. Si une réplique ne tient pas dans la bulle, le texte diminue d’un cran à la fois, jusqu’à 12 points. La taille est mesurée sur la réplique complète, si bien qu’elle ne change pas pendant que le texte s’affiche, et si le texte en gras est activé, la mesure se fait en gras. Si la réplique ne tient toujours pas à 12 points, comme cela peut arriver avec les plus grandes tailles d’accessibilité, la bulle défile au lieu de couper le texte.

Les titres de fin font l’objet du même soin. Un titre commence en grand et peut rapetisser pour tenir sur deux lignes. Nous vérifions aussi que la seconde ligne ne garde jamais un ou deux caractères isolés, et en coréen, les mots ne sont jamais coupés au milieu. Ces règles sont testées avec tous les titres de fin, dans les 12 langues, à plusieurs largeurs et avec la vraie police.

## Laisser le texte passer à la ligne

Parfois, mieux vaut passer à la ligne que rapetisser. Avec un texte agrandi, les titres des notes de version et les boutons de l’écran de fin s’étendent désormais sur plusieurs lignes au lieu d’être coupés. Sur l’écran d’accueil, si la hauteur manque pour les cartes, toute la page défile afin que le bouton pour commencer et les Réglages restent à portée de doigt.

Rien de tout cela ne se voit quand tout fonctionne. C’est bien l’idée : l’écran doit simplement tenir, quels que soient le téléphone et la langue.
