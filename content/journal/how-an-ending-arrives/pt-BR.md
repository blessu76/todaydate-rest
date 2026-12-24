---
title: "A última cena do encontro"
date: 2026-12-14
time: "15:54"
description: "Quando um encontro termina em 오늘 어때, a última cena, a expressão do seu par e alguns corações podem dividir a tela. Veja como o cartão ganha vida e o que muda na despedida."
category: design
translation_of: en
lang: pt-BR
copy_review: iris
copy_review_date: 2026-12-12
---

Na tela final de 오늘 어때, o título, a última fala e os botões ficam abaixo de um cartão ilustrado. O Flame, o mesmo motor que desenha as cenas durante o jogo, anima esse cartão. Nele, você revê a última cena do encontro e vê a expressão do seu par.

## Esperando as imagens

O cartão carrega separadamente o fundo da última cena e a imagem com a expressão do seu par. O fundo pode começar a aparecer assim que a imagem de fundo estiver pronta. O retrato e os corações esperam as duas tentativas de carregamento terminarem e podem seguir mesmo se uma das imagens não carregar.

## O fundo, o retrato e os corações

O fundo da última cena aparece aos poucos em 0,7 segundo. O cartão tem cantos arredondados e uma borda clara e fina, e fica um pouco mais escuro na parte de baixo. Em telas largas, tanto o cartão quanto o quadro da última fala têm largura máxima de 340 pixels lógicos.

Seu par aparece na parte de baixo do cartão em 0,6 segundo, crescendo a partir de metade do tamanho com um leve salto. Isso pode acontecer enquanto o fundo ainda está aparecendo. Nos finais de namoro e amizade, seu par sorri. Na despedida, fica com a expressão tranquila de sempre. Queríamos que o rosto combinasse com um adeus sereno.

Nos finais de namoro e amizade, os corações sobem enquanto o retrato aparece. No final de namoro, podem ficar até 22 corações no ar ao mesmo tempo, em tons de rosa e dourado. No final de amizade, são até 9, em verde-menta e rosa. Cada coração balança um pouco e some em cerca de dois a três segundos. Novos corações podem aparecer nos primeiros cinco segundos após o carregamento das duas imagens. Depois disso, só os que já estão no ar terminam de subir.

## Uma despedida tranquila

O final de despedida não tem nenhum coração. Ele mantém só a entrada do fundo e a expressão, e tudo se acomoda em cerca de um segundo e meio. Uma chuva de corações depois de uma despedida diria algo que a cena não disse.

O som segue a mesma ideia. O final de despedida ganha um som mais calmo, e os outros dois finais ganham um mais alegre, com uma vibração mais forte.

## E então para

Quando os corações somem, o motor pausa e deixa o último quadro na tela enquanto você lê a última fala. A animação tem um limite de dez segundos, contado a partir do fim das duas tentativas de carregar as imagens.

Então o cartão fica quieto e você pode apreciar a imagem e ler a última fala com calma.
