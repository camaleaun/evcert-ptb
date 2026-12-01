---
title: "Standalone"
description: "Meetups, cursos e oficinas sem plugin de eventos: configurar, adicionar pessoas, desenhar, emitir e compartilhar, com os nomes exatos que aparecem na tela."
translatedFrom: 18856eb0d46fc5845e16ddb2bfa44d9ac7958f2c
---

O **Standalone** é o plugin sozinho, sem GatherPress nem CampTix. Ele guarda os seus **eventos**, **participantes** e **presenças**, e tem tudo: dois geradores, o editor de modelos e, se você quiser, certificados que qualquer pessoa pode conferir.

## 1. Configure

Abra **Certificados › Configurações**. As abas são Recursos, Emissão, Verificação, Declaração, Dados e Ferramentas ([Configurações](../../guides/settings/)).

- Em **Emissão**, preencha **Assinado por** e, se quiser, a **Assinatura do certificado**.
- Em **Recursos**, ative a **Verificação** se cada certificado deve levar um código e um QR que possam ser conferidos. Ela vem desativada e precisa de um site público na internet.

O plugin também cria, na primeira vez que são necessários, os modelos **Básico** e **Meetup WordPress**, uma página **Obter meu certificado**, uma página **Certificado** de conferência e uma página **Certificados de participação** ([o gerador público](../../guides/generators/)).

## 2. Adicione as pessoas

1. **Certificados › Eventos › Adicionar evento**, com um nome e uma data.
2. **Adicionar participantes**: digite ou cole um nome por linha (uma linha pode ser `nome, e-mail, Palestrante`), escolha um **arquivo CSV**, como a exportação de participantes do Meetup ([CSV do Meetup](../../guides/meetup-csv/)), e marque que todos estiveram presentes.
3. Se o plugin *wc-post-types* estiver ativo, **Importar palestrantes, organizadores e voluntários** traz as pessoas da programação com seus papéis.

Os papéis (participante, palestrante, organização, voluntário, patrocinador) dão a cada pessoa o texto e o modelo que combinam: [Papéis e idiomas](../../guides/roles-and-languages/).

## 3. Desenhe

**Certificados › Modelos** abre a lista e o editor: [Modelos e o editor](../../guides/templates/). Comece pelo **Básico** ou pelo **Meetup WordPress**, mude cores, texto e logotipo, e crie um modelo por papel se quiser.

## 4. Emita

Em **Participantes** do evento, use **Marcar presença** e depois **Emitir certificados**. Ou abra **Certificados › Gerador**, escolha o evento, veja a prévia do certificado de cada pessoa e use **Baixar atual**, **Baixar PDF** ou **Baixar ZIP**.

Para algo avulso, sem registros, **Mudar para o Rápido** (o Gerador rápido no admin) ou coloque a página pública `/certificate-generator/` diante dos seus participantes: os dois não guardam nada, por isso esses certificados não têm código.

## 5. Compartilhe e confira

Cada certificado emitido tem a própria página e o próprio PDF, no idioma em que foi emitido, com botões de compartilhamento. As pessoas podem pedir o delas em **Obter meu certificado** com o e-mail com que se inscreveram ([Obter meu certificado](../../guides/get-my-certificate/)) e, com a Verificação ativa, qualquer pessoa pode conferir um código ([Verificação](../../guides/verification/)).

## Também no Standalone

- **Exportação e importação** de listas, para levar tudo para outro site ([Exportar e importar](../../guides/export-and-import/)).
- Todas as **habilidades** e as ferramentas do WP-CLI ([Habilidades](../../reference/abilities/), [Linha de comando](../../reference/cli/)).

## O que ele não faz

Ele não envia certificados por e-mail. Um download de PDF comporta até 400 certificados.

Veja os exemplos: [um meetup de WordPress com página pública](../../use-cases/wordpress-meetup-public-generator/), [um meetup geral com o Gerador rápido](../../use-cases/meetup-quick-generator/) e [um curso com aulas](../../use-cases/course-with-classes/).
