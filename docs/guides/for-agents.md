---
title: "Trabalhar com agentes de IA"
description: "Deixe um agente de IA ler, criar e conferir modelos de certificado e emitir certificados, pela Abilities API do WordPress e pelo MCP."
translatedFrom: 18856eb0d46fc5845e16ddb2bfa44d9ac7958f2c
---

Tudo de que um agente precisa para **trabalhar com modelos** é uma **habilidade** do plugin, então um assistente pode ler um modelo, criar um a partir de um design, conferi-lo e ver o resultado. As habilidades ficam no namespace `events-certificates/` e exigem a capacidade de gerenciamento; a lista completa está em [Habilidades](../../reference/abilities/).

Para usá-las a partir de um assistente (Claude, ChatGPT, Cursor…), exponha-as com o [MCP Adapter](https://github.com/WordPress/mcp-adapter) do WordPress: toda habilidade do plugin é marcada como pública para o MCP. O assistente trabalha como alguém que gerencia o plugin.

## O ciclo para fazer um modelo

Um modelo é **markup de blocos**, do jeito que o WordPress guarda uma página: comentários HTML (`<!-- wp:events-certificates/certificate-text {…} /-->`) com os atributos de cada bloco. É o que o plugin guarda e o que a **Exportação** escreve, e é a única forma que as habilidades leem e escrevem.

1. **`get-design-schema`**: como um design é escrito (o bloco raiz, o bloco de cada elemento, as regras e um exemplo que é um design em si), as chaves de campo que um texto pode usar (`[[name]]`, `[[event]]`…), as fontes, os papéis, os idiomas do site e os limites.
2. **`create-template`**, ou **`import-template`**: cria um modelo, a partir do Básico, de um em branco, como cópia, ou a partir do markup que o agente traz. O markup é **limpo** como o salvar do editor faz: o que não é permitido (um bloco que não é nosso, um atributo que um bloco não tem, uma imagem fora dos envios, um caminho que não é preenchido) é descartado, e a resposta diz o quê e onde.
3. **`validate-design`**: confere o markup do mesmo modo sem mudar nada, para o agente corrigi-lo antes de escrever.
4. **`render-template`**: desenha o modelo como um certificado com os dados de prévia, em um dos idiomas do site, claro ou escuro, frente ou página de declaração, como `html`, `pdf` (um assistente consegue ler um PDF) ou `png` (só onde o servidor tem Imagick com Ghostscript).
5. **`update-template`**: muda o título, os papéis ou o markup inteiro. `dry_run` mostra o resultado sem gravar, e `if_modified` impede de sobrescrever uma mudança feita nesse meio-tempo, por exemplo por alguém com o editor aberto.
   Para uma mudança pequena, **`patch-template`** muda elementos pelo id (`set`, `insert`, `remove`, `move`) sem enviar o design inteiro: tudo ou nada, com o mesmo `dry_run` e `if_modified`, e um erro que diz qual operação falhou e por quê.
6. **`export-template`** e **`get-template`** devolvem o markup: o que sai é o que entrou, byte a byte.

Depois, **`get-templates`**, **`set-template-use`**, **`move-template`**, **`trash-template`**, **`restore-template`** e **`delete-template`** (pede `confirm`) são o que a tela Modelos faz.

## Exemplo: um modelo a partir de um design do Figma

Com o servidor MCP do Figma e as habilidades deste plugin (pelo MCP Adapter) conectados, este é o pedido inteiro:

> Leia o certificado deste link do Figma e crie o modelo dele no meu site.

ou, mais curto:

> Faça um modelo de certificado a partir deste quadro do Figma: `<link>`.

O que o assistente faz: lê o quadro e a captura de tela dele com o Figma (`get_design_context`, `get_screenshot`), lê `get-design-schema`, escreve o markup de um design (tamanho da página a partir do quadro, cada texto como um bloco de texto com seus campos, cada forma como um bloco de retângulo ou elipse, as cores como as cores do bloco raiz), o cria com `create-template`, olha o resultado com `render-template`, compara com a captura de tela e o corrige com `update-template` até os dois combinarem.

O que ele não consegue trazer sozinho: imagens (elas precisam estar nos envios do site) e fontes que o site não tem (ele usa a mais próxima e avisa).

## Outros pedidos
- "Adicione o modelo dos voluntários: o mesmo do padrão, com a palavra *Voluntário*, para o papel de voluntário." (`create-template` como cópia, depois `update-template`).
- "Mostre como o modelo padrão fica em espanhol." (`render-template` com `locale`).
- "Emita certificados para todo mundo que esteve presente no evento." (`issue-certificates`).
