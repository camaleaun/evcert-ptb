---
title: "GatherPress"
description: "Certificados para eventos do GatherPress: confirmações e check-ins viram participantes, de dentro do GatherPress."
translatedFrom: ee6d6950706da34652d7a65051d6367bf7328007
---

Com o **GatherPress** ativo, seus eventos são eventos do GatherPress. O plugin lê quem disse que vai e quem fez check-in, e dá um certificado a cada pessoa. Ele só **lê** os dados do GatherPress; nunca os altera. Testado com o GatherPress 0.37.0.

## 1. Configure

![As configurações ficam em uma aba Certificados das Configurações do GatherPress.](../../../assets/screenshots/gp-settings.webp)

As configurações ficam em uma aba **Certificados** de **GatherPress › Configurações** (`Eventos › Configurações`). É a mesma tela do Standalone, com as mesmas abas: [Configurações](../../guides/settings/).

## 2. Traga as pessoas

![Eventos do GatherPress: a ação Certificados de um evento traz as confirmações e os check-ins dele.](../../../assets/screenshots/gp-events.webp)

Conduza o seu evento no GatherPress: as pessoas confirmam presença e você faz o **check-in** no dia. Depois, na lista de **Eventos**, use a ação **Certificados** na linha do evento:

- quem confirmou **vou** chega como **inscrito**;
- quem fez **check-in** chega como **presente**;
- as organizações do GatherPress chegam com o papel de **organização**.

Em **Adicionar participantes**, **Sincronizar com o GatherPress** traz as mudanças feitas desde então. Uma sincronização nunca rebaixa ninguém, e quem você mandou para a Lixeira não volta. Você também pode adicionar pessoas por conta própria: digite nomes ou escolha um **arquivo CSV** ([CSV do Meetup](../../guides/meetup-csv/)).

## 3. Desenhe

O botão **Modelos** da tela **Certificados** abre a lista e o editor: [Modelos e o editor](../../guides/templates/).

## 4. Emita

![A tela Certificados fica no menu Eventos do GatherPress.](../../../assets/screenshots/gp-certificates.webp)

Em **Participantes**, use **Emitir certificados** (ou **Emitir os certificados que faltam** depois). Cada certificado tem a própria página e o próprio PDF, e as pessoas podem pedir o delas em **Obter meu certificado** com o e-mail com que se inscreveram.

## O que é diferente aqui

- Os eventos são os do GatherPress: não há tela Eventos deste plugin, nem **Gerador** nem Gerador rápido no admin. A página pública `/certificate-generator/` não é criada; o bloco e o shortcode `[evcert_quick_generator]` continuam existindo.
- A **exportação e importação de listas** fica desativada. Um único modelo ainda pode ser exportado e importado pelo editor.
- Menos habilidades: os eventos são do GatherPress ([Habilidades](../../reference/abilities/)).
- Ele não envia certificados por e-mail.

Veja [um meetup do GatherPress](../../use-cases/gatherpress-meetup/).
