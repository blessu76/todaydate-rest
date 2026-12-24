---
title: "La dernière image du rendez-vous"
date: 2026-12-14
time: "15:54"
description: "Quand un rendez-vous se termine dans 오늘 어때, le dernier décor, l’expression de la personne rencontrée et quelques cœurs peuvent se retrouver à l’écran. Voici comment la carte s’anime et ce qui change au moment de se dire au revoir."
category: design
translation_of: en
lang: fr
copy_review: iris
copy_review_date: 2026-12-12
---

Sur l’écran de fin de 오늘 어때, le titre, la dernière réplique et les boutons se trouvent sous une carte illustrée. Flame, le moteur qui dessine aussi les scènes du jeu, anime cette carte. Vous y retrouvez le dernier décor du rendez-vous et l’expression de la personne rencontrée.

## Attendre les images

La carte charge séparément le décor de la dernière scène et le portrait. Le décor peut commencer à apparaître dès que son image est prête. Le portrait et les cœurs attendent la fin des deux tentatives de chargement, puis l’animation se poursuit même si une image manque.

## Le décor, le portrait et les cœurs

Le dernier décor apparaît en fondu en 0,7 seconde. La carte a des coins arrondis et un fin liseré clair, et s’assombrit légèrement vers le bas. Sur un écran large, la carte et l’encadré de la dernière réplique ont une largeur maximale de 340 pixels logiques.

Le portrait apparaît au bas de la carte en 0,6 seconde. Il grandit à partir de la moitié de sa taille, avec un léger rebond. Le décor peut encore être en train d’apparaître. La personne sourit dans les fins amoureuse et amicale et retrouve son expression calme habituelle au moment de l’au revoir. Nous voulions que son visage s’accorde à un adieu paisible.

Dans les fins amoureuse et amicale, des cœurs s’élèvent pendant que le portrait apparaît. Jusqu’à 22 peuvent flotter en même temps dans la fin amoureuse, dans des tons roses et dorés, et jusqu’à 9 dans la fin amicale, en vert menthe et rose. Chaque cœur oscille un peu et s’efface en deux à trois secondes environ. De nouveaux cœurs peuvent apparaître dans les cinq premières secondes après la fin du chargement des deux images. Ensuite, seuls les cœurs déjà en l’air poursuivent leur montée.

## Un au revoir paisible

La fin d’adieu n’a aucun cœur. Elle ne garde que le fondu du décor et l’expression, et l’ensemble se pose en une seconde et demie environ. Une volée de cœurs après un adieu dirait quelque chose que la scène n’a pas dit.

Le son suit la même idée. La fin d’adieu a un son plus calme, et les deux autres fins ont un son plus lumineux, avec une vibration plus forte.

## Puis tout s’arrête

Une fois les cœurs disparus, le moteur se met en pause et la dernière image reste à l’écran pendant que vous lisez la dernière réplique. L’animation est limitée à dix secondes à partir de la fin des deux tentatives de chargement.

La carte s’immobilise et vous laisse le temps de regarder l’image et de lire la dernière réplique.
