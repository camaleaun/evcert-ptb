---
title: "Configurações"
description: "O que cada configuração faz."
translatedFrom: f7862ec7806c9f3b9d6c3610f1a8ab74d5cef794
---

As configurações são uma única tela **Certificados** com abas, e onde ela fica depende do seu [caso](../../scenarios/standalone/):

| Caso | Onde |
|---|---|
| Standalone (e os dois juntos) | **Certificados › Configurações** |
| GatherPress | **GatherPress › Configurações › Certificados** |
| WordCamp.org (CampTix) | **Ingressos › Configuração › Certificados** |

As abas são as mesmas em todo lugar:

![As configurações e a assinatura do certificado.](../../../assets/screenshots/settings.webp)

- **Recursos**: ative a **Verificação** (um código e um QR em cada certificado).
- **Emissão**: **Assinado por** (nome e cargo) e a **Assinatura do certificado** (escolha uma imagem ou um SVG; veja abaixo), o local do evento, os idiomas, a data de emissão (o dia em que cada um foi emitido, ou o último dia do evento) e as **Cores do certificado**: **Só claro** (o padrão) ou **Claro e escuro**, que também dá à página que confere um certificado uma versão escura com um botão, e ao editor de modelos as cores escuras. O PDF é sempre claro.
- **Verificação**: a página de conferência e como o participante prova quem é.
- **Declaração**: a página extra para a declaração dos participantes, com o CampTix ([Página de declaração](../declaration-page/)).
- **Dados**: se os dados do plugin são apagados quando ele é desinstalado.
- **Ferramentas**: refaz o que o plugin cria uma vez (a página do gerador, a página de conferência, a página "Obter meu certificado", os modelos iniciais) e repara as tabelas, os endereços e os caches. Uma página que já existe vai antes para a Lixeira; um modelo que já existe permanece. As mesmas ações estão no WP-CLI: veja [Linha de comando](../../reference/cli/).

## A assinatura

**Escolher uma assinatura do certificado** abre a janela de mídia, como o Ícone do site: **Enviar arquivos** ou escolha na **Biblioteca de mídia** (PNG, JPEG, GIF ou WebP, de preferência com fundo transparente e pelo menos 600 por 220 pixels), ou a aba **SVG**: cole o código de um SVG (ou solte um arquivo `.svg` na janela) e ele vira uma lista de caminhos que você pode recolorir e reordenar. Um arquivo SVG nunca é enviado: ele é lido no seu navegador e só os elementos `<path d="…">` preenchidos são mantidos (traços, formas e texto não). Se você copiou código SVG, um aviso oferece colá-lo.

No Standalone, a exportação e a importação das configurações ficam na barra de título da tela. Com o GatherPress ou o CampTix, ficam desativadas.
