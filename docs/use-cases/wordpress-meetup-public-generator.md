---
title: "Um meetup de WordPress com uma página pública"
description: "Os participantes digitam o nome em uma página do seu site e baixam o próprio certificado, no navegador."
translatedFrom: 18856eb0d46fc5845e16ddb2bfa44d9ac7958f2c
---

## O cenário

Um meetup de WordPress tem quarenta pessoas na sala e ninguém quer fazer quarenta PDFs. A organização coloca uma página no site e pede que todo mundo a abra.

## Os passos

![A página pública em que os participantes digitam o nome e baixam o certificado.](../../../assets/screenshots/public-generator.webp)

1. No **Standalone**, a página **Certificados de participação** (`/certificate-generator/`) é criada para você na primeira vez que uma administradora ou um administrador abre o admin.
2. Preencha o evento na página, como no Gerador rápido.
3. Compartilhe o endereço. Cada participante digita o nome e baixa o PDF; ele é desenhado **no navegador dele**, sem nada enviado ao site.
4. A organização também pode colar a lista inteira, ou enviar o CSV do Meetup ([Traga uma lista do Meetup](../../guides/meetup-csv/)), e baixar um ZIP.

## O que ele não faz

A página **não guarda nada**: nenhum evento, nenhum registro e nenhum código, então esses certificados não podem ser conferidos no site. Para registros e certificados que podem ser conferidos, use [o Gerador](../course-with-classes/).
