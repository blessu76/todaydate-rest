---
title: "Como seus pontos são contados"
date: 2026-12-31
time: "17:38"
description: "Os pontos ficam como uma lista de registros, e o saldo é só a soma deles. Cada registro é escrito uma vez."
category: product
lang: pt-BR
copy_review: iris
copy_review_date: 2026-12-30
---

Os pontos no 오늘 어때 não são um único número que sobe e desce. São uma lista de registros, cada um uma linha que soma ou gasta pontos. O que o aplicativo mostra como seu saldo é simplesmente a soma dessa lista.

## Cada registro é escrito uma vez

Cada registro carrega o próprio nome, e um nome é usado só uma vez. Uma compra da loja chega com um nome que a loja dá a ela, então se a mesma compra for reportada de novo — uma falha de rede, um aplicativo reiniciado no meio da compra — o jogo reconhece o nome como um que já escreveu e o pula. Se o mesmo identificador de transação já está neste aparelho, a compra não é creditada duas vezes.

Abrir um pacote de cenas ou uma história de personagem escreve um registro do mesmo jeito, sob um nome que marca o que era. Depois que um pacote ou uma história tem um registro de abertura, não é cobrado de novo. O saldo nunca fica abaixo de zero, e pontos nunca são gastos sem um registro que comprove.

## Quando o arquivo está danificado

Os registros ficam guardados no aparelho. Se o conteúdo do arquivo estiver danificado e não puder ser lido, ele é renomeado e posto de lado. Se uma leitura falhar de forma passageira, é tentada de novo antes de escrever o próximo registro.

Os pontos são o único lugar onde um erro custaria algo a você, então tratamos o registro como a fonte da verdade e deixamos o saldo seguir a partir dele.
