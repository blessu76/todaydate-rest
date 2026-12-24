---
title: "Abrindo espaço em uma tela pequena"
date: 2026-12-11
time: "15:23"
description: "오늘 어때 funciona em 12 idiomas em celulares com só 320 pontos de largura, e também com texto grande. Veja como testamos as telas e o que o texto faz quando falta espaço."
category: process
translation_of: en
lang: pt-BR
copy_review: iris
copy_review_date: 2026-12-04
---

Uma frase que cabe certinho em coreano pode ficar um terço maior em alemão ou francês, e um celular com texto grande ativado tem menos espaço para qualquer idioma. 오늘 어때 sai em 12 idiomas, então cada tela precisa se sustentar nos menores celulares e com texto maior, não só no aparelho em que foi desenhada.

## Uma grade de telas para conferir

Antes de cada versão, as telas principais são testadas automaticamente em uma grade: os 12 idiomas, em duas larguras, 320 pontos (a largura de celular mais estreita) e 375 pontos, e em dois tamanhos de texto, o padrão e um 1,3 vez maior. O teste falha se algum texto for cortado ou passar do número de linhas permitido.

Essa grade já pegou problemas reais. Em celulares pequenos, os cartões da tela inicial ficavam por cima do chip de modo. O título **100 dias** na coleção quebrava em duas linhas. As faixas de capítulo ficavam perto demais do rosto do personagem. Tudo isso foi corrigido, e agora os testes ficam de olho.

## Quando uma frase é longa demais

O diálogo começa no tamanho normal e só pode diminuir, nunca aumentar. Se uma frase não cabe na caixa de diálogo, o texto diminui um passo de cada vez, até 12 pontos. O tamanho é medido com a frase já completa, então ele não muda enquanto o texto vai aparecendo, e, se o texto em negrito estiver ativado, a medida é feita em negrito. Se mesmo assim a frase não couber em 12 pontos, como pode acontecer nos maiores tamanhos de acessibilidade, a caixa passa a rolar em vez de cortar o texto.

Os títulos dos finais recebem o mesmo cuidado. Um título começa grande e pode diminuir até caber em duas linhas. Também conferimos se a segunda linha nunca fica com só um ou dois caracteres, e, em coreano, as palavras nunca são quebradas no meio. Essas regras são testadas com todos os títulos de finais nos 12 idiomas, em várias larguras e com a fonte real.

## Deixar o texto quebrar a linha

Às vezes é melhor quebrar a linha do que diminuir o texto. Com texto grande, os títulos das notas da versão e os botões da tela de final agora ocupam mais linhas em vez de serem cortados. Na tela inicial, se não sobra altura para os cartões, a página inteira passa a rolar, para que o botão de começar e as configurações continuem ao seu alcance.

Nada disso aparece quando funciona. E essa é a ideia: a tela simplesmente precisa caber, seja qual for o celular e o idioma.
