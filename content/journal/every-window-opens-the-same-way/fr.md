---
title: "Cinq fenêtres qui s’ouvrent de la même façon"
date: 2026-12-22
time: "14:22"
description: "Comment ouvrir et fermer cinq menus de 오늘 어때 et ce que deviennent les voix pendant la lecture de la collection."
category: design
translation_of: en
lang: fr
copy_review: iris
copy_review_date: 2026-12-19
---

Fermez la **Collection de fins** de 오늘 어때 et ouvrez la liste **Langue** dans les **Réglages**. Le contenu change, mais vos doigts connaissent déjà le geste pour fermer la fenêtre. **Points** et **Notes de version** suivent le même modèle.

## Comment une fenêtre arrive

La fenêtre monte du bas de l’écran en 320 millisecondes environ et se referme en 220. L’arrière-plan s’assombrit pour attirer votre regard sur la fenêtre.

La fenêtre a les coins supérieurs arrondis et une petite poignée en haut, le signe habituel qu’on peut la tirer vers le bas. Sur un écran large, comme une tablette ou un téléphone à l’horizontale, elle s’arrête à une largeur de lecture confortable au lieu de s’étirer d’un bord à l’autre.

## Cinq façons de sortir

Vous n’avez jamais à chercher la sortie. Une fenêtre se ferme quand vous :

- touchez le jeu assombri derrière elle,
- la tirez vers le bas par sa poignée,
- utilisez le geste ou le bouton retour sur Android,
- touchez **Fermer**, quand la fenêtre en a un,
- ou choisissez quelque chose, comme une langue dans la liste.

Le son et la vibration de fermeture se règlent séparément. Vous pouvez couper les **Effets sonores** et garder la vibration. Si deux fermetures se suivent à moins de 120 millisecondes d’intervalle, le jeu omet le second son et la seconde vibration.

## La collection et les points, chacun à son tour

La Collection de fins et Points s’ouvrent depuis les écrans principaux du jeu, et une seule des deux peut être ouverte à la fois. Un double toucher rapide n’empile pas deux fenêtres l’une sur l’autre.

Tant que l’une d’elles est ouverte, les personnages se taisent. Vous avez ouvert la fenêtre pour relire vos fins ou consulter vos points ; nous ne laissons donc pas la voix du rendez-vous parler par-dessus.

## Pourquoi un seul type de fenêtre

Les cinq menus partagent le même code d’ouverture. Un contrôle repère certains appels directs à d’autres boîtes de dialogue. Nous testons la position, la durée, la poignée et le fond. Nous vérifions aussi que la fenêtre renvoie le choix effectué et qu’un toucher à l’extérieur la ferme sans rien sélectionner.

C’est un détail discret. Si vous ne l’avez jamais remarqué, c’est qu’il fait bien son travail.
