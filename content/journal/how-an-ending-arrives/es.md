---
title: "La última escena de la cita"
date: 2026-12-14
time: "15:54"
description: "Cuando termina una cita en 오늘 어때, la última escena, la expresión de tu acompañante y algunos corazones pueden compartir pantalla. Así cobra vida la tarjeta y así cambia en una despedida."
category: design
translation_of: en
lang: es
copy_review: iris
copy_review_date: 2026-12-12
---

En la pantalla final de 오늘 어때, el título, la última réplica y los botones están debajo de una tarjeta ilustrada. Flame, el motor que dibuja las escenas del juego, también anima esa tarjeta. Allí vuelves a ver la última escena de la cita y la expresión de tu acompañante.

## Esperar a las imágenes

La tarjeta carga por separado el fondo de la última escena y la imagen de la expresión de tu acompañante. El fondo puede empezar a aparecer en cuanto se carga su imagen. La animación del retrato y los corazones espera a que terminen ambos intentos de carga, así que puede seguir aunque falle alguno.

## El fondo, el retrato y los corazones

El fondo de la última escena aparece poco a poco en 0,7 segundos. La tarjeta tiene esquinas redondeadas y un borde claro y fino, y se oscurece un poco hacia abajo. En una pantalla ancha, tanto la tarjeta como el recuadro de la última réplica tienen un ancho máximo de 340 píxeles lógicos.

Tu acompañante aparece en la parte inferior de la tarjeta en 0,6 segundos, a partir de la mitad de su tamaño y con un pequeño rebote. Puede aparecer mientras el fondo aún se está revelando. En los finales de pareja y de amistad sonríe. En la despedida muestra su expresión tranquila de siempre. Queríamos una expresión que encajara con un adiós sereno.

En los finales de pareja y de amistad, los corazones empiezan a subir mientras aparece el retrato. En el final de pareja puede haber hasta 22 corazones a la vez, en tonos rosas y dorados. En el de amistad, hasta 9, en verde menta y rosa. Cada corazón se balancea un poco y se desvanece en unos dos o tres segundos. Durante los primeros cinco segundos después de que termine la carga de ambas imágenes, pueden aparecer corazones nuevos. A partir de ahí, solo terminan de subir los que ya estaban en el aire.

## Una despedida tranquila

El final de despedida no tiene ningún corazón. Conserva solo la aparición del fondo y la expresión, y todo se asienta en un segundo y medio, más o menos. Una lluvia de corazones después de una despedida diría algo que la escena no dijo.

El sonido sigue la misma idea. El final de despedida tiene un sonido más tranquilo, y los otros dos finales tienen uno más alegre con una vibración más fuerte.

## Y luego se detiene

Cuando desaparecen los corazones, el motor se pausa y deja el último fotograma en pantalla mientras lees la última réplica. La animación tiene un límite de diez segundos, contado desde que terminan los dos intentos de cargar las imágenes.

Entonces la tarjeta queda quieta y puedes detenerte en la imagen y en la última réplica.
