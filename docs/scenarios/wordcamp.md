---
title: "WordCamp.org (CampTix)"
description: "Certificados para um WordCamp no CampTix: a organização marca a presença por dia e cada participante emite o próprio certificado a partir do ingresso."
translatedFrom: 4383706188101011cb38ddc287d0aea4956b0b1e
---

Com o **CampTix** ativo, como o WordCamp.org o executa, **cada participante emite o próprio certificado** a partir do e-mail do ingresso. A organização só marca quem esteve presente. O CampTix não está no diretório de plugins do WordPress.org; a programação (as palestras) vem do plugin *wc-post-types*.

## 1. Configure

As configurações ficam em uma aba **Certificados** de **Ingressos › Configuração**. Além das abas de sempre, ela tem:

- **Participantes obtêm o próprio**: **Quando marcado como presente** (o padrão), **Com qualquer ingresso confirmado** ou **Não**.
- **Dias do evento**: mesas ou sessões. Até você salvá-los, eles são preenchidos pela programação do *wc-post-types*.
- **Declaração**: a página extra que o participante preenche ([Página de declaração](../../guides/declaration-page/)).

Defina um **papel** em cada ingresso, na caixa de papel dele: participante, palestrante, organização, voluntário ou patrocinador.

## 2. Marque quem esteve presente

Em **Ingressos › Participantes**, a coluna **Dias** tem um selo por dia: clique nele para **Marcar presença em** aquele dia (ou em uma mesa do dia de contribuição).

## 3. O participante emite

O e-mail do ingresso leva à página do ingresso, que agora tem uma etapa **Certificado**: o participante escolhe os dias ou a mesa de que participou (e as palestras, com o *wc-post-types*), preenche a declaração se o evento pedir e usa **Emitir certificado**. Um erro se corrige com **Corrigir e reemitir**, e o certificado antigo fica marcado como substituído.

## 4. Desenhe

O botão **Modelos** em **Ingressos › Certificados** abre o editor: [Modelos e o editor](../../guides/templates/). Cada papel pode ter o próprio modelo.

## 5. Obtenha e confira

`/certificates/` encontra ingressos pelo e-mail ([Obter meu certificado](../../guides/get-my-certificate/)). Em **Ingressos › Certificados**, a organização pode **Revogar** ou corrigir um certificado. Um certificado revogado é definitivo.

## O que é diferente aqui

- Não há tela de participantes para a organização, então **não há emissão em massa**: cada participante emite o seu. Com **Participantes obtêm o próprio** em **Não**, ninguém pode emitir.
- Não há tela Eventos, Gerador nem página pública de gerador deste plugin; o WordCamp é o evento.
- A **exportação e importação de listas** fica desativada; um modelo ainda pode ser exportado.
- Só algumas habilidades: visão geral, certificados e configurações.
- Ele não envia certificados por e-mail (só códigos de acesso).

Veja [a emissão pelo próprio participante em um WordCamp](../../use-cases/wordcamp-self-issue/).
