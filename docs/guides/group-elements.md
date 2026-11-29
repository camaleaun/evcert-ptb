---
title: "Agrupar elementos"
description: "Guarde elementos em uma caixa que os coloca em uma linha, uma pilha ou uma grade, no editor de modelos."
translatedFrom: 2649d225d21ab3e6527831148b3f9c7f18fccf73
---

Um **grupo** é uma caixa que guarda outros elementos e decide onde eles ficam, como o bloco Grupo do WordPress com as variações Linha, Pilha e Grade. É útil quando algumas coisas andam juntas (um logotipo e um nome, três colunas de assinaturas): mova ou redimensione o grupo e o que está dentro acompanha.

## Faça um

![O editor de modelos com vários elementos selecionados: a barra para agrupá-los, a Lista e as opções.](../../../assets/screenshots/editor-selection.webp)

Selecione dois ou mais elementos (clique, depois **Shift**+clique para um intervalo ou **Cmd**/**Ctrl**+clique para adicionar um; ou arraste um retângulo na página vazia) e escolha um layout na barra que aparece sobre eles, ou pressione **Cmd+G**. **Shift+Cmd+G** desagrupa. O grupo é tão grande quanto os elementos juntos e eles ficam onde estavam.

Os layouts, na ordem do WordPress:

| Layout | O que faz |
|---|---|
| **Grupo** | Mantém os elementos onde você os colocou. |
| **Linha** | Coloca-os um após o outro, lado a lado. |
| **Pilha** | Coloca-os um após o outro, de cima para baixo. |
| **Grade** | Coloca-os em colunas de uma largura só. |

## Configurações do layout

O painel **Layout** tem o tipo, o **espaçamento**, o **preenchimento interno**, como os elementos são **justificados** ao longo da linha (início, centro, fim, entre) e **alinhados** no sentido transversal, o número de **colunas** de uma grade e **Cortar o conteúdo** (desativado por padrão: o que sai da caixa é mostrado). Um elemento definido para *crescer* divide o espaço que sobra.

O que uma linha, uma pilha ou uma grade coloca não pode ser arrastado nem redimensionado à mão: mude as configurações.

## Regras

- O que está em um grupo é posicionado a partir do canto superior esquerdo do grupo, e as porcentagens são da caixa do grupo, não da página.
- Até **3 grupos de profundidade** e **300 elementos** no total.
- O código de autenticidade e a parte de verificação pertencem ao certificado e não podem estar em um grupo. Uma assinatura pode.
- No painel **Lista**, um grupo é um nó com seus filhos; arraste um elemento para dentro ou para fora dele e ele mantém o lugar dele na página.

O arquivo de um grupo é o bloco `certificate-group`: veja [Arquivos de modelo e blocos](../template-files/).
