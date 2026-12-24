---
title: "Cómo suena y se siente una cita"
date: 2026-12-13
time: "13:24"
description: "En 오늘 어때, un sonido breve y una vibración suave acompañan acciones como elegir una respuesta o llegar a un final. Así los hicimos y así puedes desactivarlos."
category: design
translation_of: en
lang: es
copy_review: iris
copy_review_date: 2026-12-12
---

Al tocar la pantalla para avanzar en una cita de 오늘 어때, el teléfono te responde. Pasar a la siguiente réplica, elegir una respuesta y llegar a un final tienen cada uno su sonido y su vibración. Quisimos que ambos fueran discretos para que pudieras seguir pendiente de la escena.

## Hechos con tonos simples

Los sonidos de la pantalla de juego no son grabaciones. Un pequeño script los crea todos a partir de ondas senoidales, así que no se usa material externo, y si se vuelve a ejecutar produce exactamente los mismos archivos. Buscábamos algo suave y con un poco de emoción, como una marimba, una campana o un pop ligero. Ningún sonido llega al punto en que se distorsionaría.

Cada momento tiene también su propio volumen y su propia intensidad de vibración. Pasar a la siguiente línea es el sonido más bajo, con el toque más ligero. Elegir una respuesta es un poco más fuerte. El sonido de final más alegre es el más alto del conjunto, con la vibración más fuerte.

## Siguiendo la historia

Si tocas mientras se escribe una réplica, aparece entera con un sonido suave. Al empezar un capítulo nuevo, oyes otro sonido. Cuando eliges una respuesta, primero suena la selección. Un instante después se oyen notas ascendentes si la respuesta favorece el Afecto, o descendentes si lo perjudica. Una respuesta neutra solo tiene el primer sonido.

El final de despedida tiene un sonido más suave. Los demás finales tienen uno más vivo. Al pasar a la pantalla final, el juego reproduce ese sonido en lugar del que normalmente acompaña el avance del diálogo.

Tocar rápido podría convertirse fácilmente en ruido, así que cada sonido tiene una breve pausa. Si el mismo momento vuelve a ocurrir dentro de ella, no suena nada ni vibra. Para un toque, esa pausa es de 70 milisegundos. Para un final, es un segundo entero.

## Sin estorbar

Mientras se oye la voz de Ian, los efectos de sonido que se activan en el juego suenan al 40 % de su volumen habitual, tanto en iPhone como en Android. En iPhone, estos efectos pueden sonar junto a la música que estés escuchando y respetan el modo silencio.

Si los efectos de sonido están activados, el juego empieza a cargarlos al entrar en la pantalla de juego. Así se reduce la espera entre el primer toque y su sonido.

## Tú eliges en Ajustes

En Ajustes, **Efectos de sonido** y **Vibración** están activados de forma predeterminada. Ambos ajustes se aplican a los menús y a la pantalla de juego. Al cambiar cualquiera de los dos, la app responde con el sonido o la vibración que sigan activos. Por ejemplo, al desactivar los efectos todavía puedes sentir una vibración leve.

Con los efectos de sonido desactivados y la vibración activada, aún puedes sentir un toque leve al elegir una respuesta.
