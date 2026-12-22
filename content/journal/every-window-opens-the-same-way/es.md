---
title: "Cinco ventanas que se abren igual"
date: 2026-12-22
time: "14:22"
description: "Cómo se abren y cierran cinco menús de 오늘 어때 y qué ocurre con las voces al consultar la colección."
category: design
translation_of: en
lang: es
copy_review: iris
copy_review_date: 2026-12-19
---

Cierra la **Colección de finales** de 오늘 어때 y abre la lista de **Idioma** en **Ajustes**. Aunque el contenido cambia, ya sabes dónde poner el dedo para cerrar. **Puntos** y **Notas de la versión** siguen el mismo diseño.

## Cómo llega una ventana

La ventana sube desde abajo en unos 320 milisegundos y se cierra en 220. El fondo se oscurece para que la mirada se centre en la ventana.

La ventana tiene las esquinas superiores redondeadas y un asa corta arriba, la señal de siempre de que algo se puede deslizar hacia abajo. En una pantalla ancha, como una tableta o un teléfono en horizontal, se detiene en un ancho cómodo de lectura en lugar de estirarse de borde a borde.

## Cinco formas de salir

Nunca tienes que buscar la salida. Una ventana se cierra cuando:

- tocas el juego oscurecido de detrás,
- la deslizas hacia abajo desde el asa,
- usas el gesto o el botón de atrás en Android,
- tocas **Cerrar**, si la ventana lo tiene,
- o eliges algo, como un idioma de la lista.

El sonido y la vibración al cerrar se ajustan por separado. Puedes desactivar **Efectos de sonido** y mantener la vibración. Si cierras dos ventanas con menos de 120 milisegundos de diferencia, se omiten el segundo sonido y la segunda vibración.

## La colección y los puntos, por separado

La Colección de finales y Puntos se abren desde las pantallas principales del juego, y solo una de las dos puede estar abierta a la vez. Un doble toque rápido no apila dos ventanas una encima de otra.

Mientras cualquiera de ellas está abierta, los personajes dejan de hablar. Abriste la ventana para leer tus finales o revisar tus puntos, así que no dejamos que la voz de la cita hable por encima.

## Por qué un solo tipo de ventana

Los cinco menús comparten el código de apertura. Una comprobación detecta algunas llamadas directas a otros cuadros de diálogo. Probamos la posición, los tiempos, el asa y el fondo. También comprobamos que al elegir una opción se devuelva ese valor y que al tocar fuera se cierre sin seleccionar nada.

Es un detalle discreto. Si nunca lo notaste, está haciendo bien su trabajo.
