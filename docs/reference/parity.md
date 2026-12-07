---
title: "O que um agente e a palette podem fazer"
description: "Cada ação da interface, com a habilidade e o comando da palette que a fazem."
translatedFrom: ee6d6950706da34652d7a65051d6367bf7328007
---

Esta tabela é feita a partir de `docs/parity.json` no plugin: cada coisa que uma pessoa faz em uma tela, a **habilidade** que um agente de IA usa para ela (veja [Habilidades](../abilities/)) e o **comando** da palette (Cmd/Ctrl + K) que leva a ela. Uma ação sem habilidade diz o porquê.

## Modelos

| Ação | Habilidade | Palette | Observação |
|---|---|---|---|
| Ver a lista de modelos | `evcert/get-templates` | `evcert/admin-go-templates` |  |
| Criar um modelo novo (Básico, em branco ou uma cópia) | `evcert/create-template` | `evcert/admin-new-template` |  |
| Duplicar um modelo | `evcert/create-template` |  | start: copy, copy_of: o ID |
| Renomear um modelo | `evcert/update-template` |  |  |
| Dizer a quais papéis um modelo se aplica | `evcert/update-template` |  |  |
| Fazer de um modelo o padrão | `evcert/set-template-use` |  | use: everyone |
| Fazer de um modelo o do Gerador rápido | `evcert/set-template-use` |  | use: quick-generator |
| Mover um modelo na lista (arrastar, ou para cima/baixo) | `evcert/move-template` |  | after: o modelo depois do qual ele vai (o que um arrasto diz) |
| Mover um modelo para a Lixeira | `evcert/trash-template` |  | O padrão fica |
| Restaurar um modelo da Lixeira | `evcert/restore-template` |  |  |
| Excluir um modelo de vez | `evcert/delete-template` |  | Pede confirm |
| Esvaziar a Lixeira de modelos |  |  | Exclua cada um com delete-template |
| Restaurar os modelos iniciais | `evcert/restore-starter-templates` |  |  |
| Abrir um modelo pelo nome | `evcert/get-template` |  | Palette: Abrir modelo: <nome> (uma busca, não um comando fixo) |
| Edição rápida de um modelo (nome, slug, papéis) | `evcert/update-template` |  | title, slug, roles |

## Editor

| Ação | Habilidade | Palette | Observação |
|---|---|---|---|
| Salvar o modelo | `evcert/update-template` | `evcert/editor-save` |  |
| Mudar um elemento de um modelo (uma parte, pelo id) | `evcert/patch-template` |  | O jeito de um agente mudar uma parte sem enviar o design inteiro; uma pessoa edita o elemento no editor |
| Desfazer e refazer |  | `evcert/editor-undo` | O histórico da sessão de edição: um agente escreve o design inteiro |
| Refazer |  | `evcert/editor-redo` | O histórico da sessão de edição |
| Adicionar um bloco | `evcert/update-template` | `evcert/editor-add` | Os elementos de um design são escritos inteiros; veja get-design-schema |
| Adicionar: Texto | `evcert/update-template` | `evcert/editor-add-text` |  |
| Adicionar: Linha | `evcert/update-template` | `evcert/editor-add-line` |  |
| Adicionar: Retângulo | `evcert/update-template` | `evcert/editor-add-rect` |  |
| Adicionar: Elipse | `evcert/update-template` | `evcert/editor-add-ellipse` |  |
| Adicionar: Grupo | `evcert/update-template` | `evcert/editor-add-group` |  |
| Adicionar: Imagem | `evcert/update-template` | `evcert/editor-add-image` |  |
| Adicionar: SVG | `evcert/update-template` | `evcert/editor-add-svg` |  |
| Adicionar: Logo | `evcert/update-template` | `evcert/editor-add-logo` |  |
| Adicionar: Data de emissão | `evcert/update-template` | `evcert/editor-add-date-of-emission` |  |
| Adicionar: Assinatura | `evcert/update-template` | `evcert/editor-add-signature` |  |
| Adicionar: Verificação | `evcert/update-template` | `evcert/editor-add-verification` |  |
| Escrever ou mudar um texto, os campos e as marcas dele | `evcert/update-template` |  | trechos e campos no design |
| Escrever um texto em outro idioma | `evcert/update-template` | `evcert/editor-language-*` | variants[locale]; um comando da palette por idioma |
| Agrupar e desagrupar elementos | `evcert/update-template` | `evcert/editor-group` | group, row, stack ou grid (arrange) |
| Desagrupar | `evcert/update-template` | `evcert/editor-ungroup` |  |
| Bloquear, desbloquear | `evcert/update-template` | `evcert/editor-lock` |  |
| Renomear um bloco | `evcert/update-template` | `evcert/editor-rename` |  |
| Renomear o modelo | `evcert/update-template` | `evcert/editor-rename-template` |  |
| Adicionar um bloco antes ou depois de outro | `evcert/update-template` | `evcert/editor-add-before`, `evcert/editor-add-after` |  |
| Ocultar, mostrar | `evcert/update-template` | `evcert/editor-hide` |  |
| Alinhar elementos | `evcert/update-template` | `evcert/editor-align-left`, `evcert/editor-align-center`, `evcert/editor-align-right`, `evcert/editor-align-top`, `evcert/editor-align-middle`, `evcert/editor-align-bottom` | Seis alinhamentos |
| Trazer para a frente, enviar para trás | `evcert/update-template` | `evcert/editor-front`, `evcert/editor-forward`, `evcert/editor-backward`, `evcert/editor-back` | A ordem da lista é a ordem do design |
| Duplicar a seleção | `evcert/update-template` | `evcert/editor-duplicate` |  |
| Excluir a seleção | `evcert/update-template` | `evcert/editor-delete` |  |
| Selecionar tudo |  | `evcert/editor-select-all` | A seleção é da sessão de edição |
| Posição (início em linha, início do bloco, alinhar, restrições) e dimensões (largura, altura, altura do texto, rotação, opacidade) | `evcert/update-template` | `evcert/editor-tab-block` | inlineStart, blockStart, width, height, layout (âncoras) no arquivo; sem height é Auto |
| Tipografia: fonte, tamanho, altura da linha, espaçamento entre letras, caixa | `evcert/update-template` | `evcert/editor-tab-block` |  |
| Cor, borda, raio, contorno | `evcert/update-template` | `evcert/editor-tab-block` |  |
| Página: tamanho, margem, fundo | `evcert/update-template` | `evcert/editor-tab-design` |  |
| Cores e tema (valores claro e escuro) | `evcert/update-template` | `evcert/editor-tab-design` |  |
| Dados de prévia do design | `evcert/update-template` | `evcert/editor-tab-design` | sample |
| A quais papéis o modelo se aplica | `evcert/update-template` | `evcert/editor-tab-design` | roles |
| Ver o modelo como um certificado | `evcert/render-template` | `evcert/editor-preview` | html, pdf ou png; locale, claro ou escuro, frente ou verso |
| Modo escuro | `evcert/render-template` | `evcert/editor-dark` | mode: dark, quando as Configurações o oferecem |
| Mostrar a página de declaração | `evcert/render-template` | `evcert/editor-side` | side: back |
| Exportar o modelo como um arquivo | `evcert/export-template` | `evcert/editor-export` | O markup de blocos; um único modelo não é restrito (ADR 0044) |
| Exportar um modelo com suas imagens e fontes (.zip) | `evcert/export-template` | `evcert/editor-export-zip` | format: zip; import-template aceita o zip; missing_fonts diz as famílias que o site não tem (nunca baixadas) |
| Importar um arquivo de modelo | `evcert/import-template` | `evcert/editor-import` | Um modelo novo, ou o indicado por id |
| Limpar o design | `evcert/update-template` | `evcert/editor-clear` |  |
| Restaurar o design | `evcert/restore-starter-templates` | `evcert/editor-restore` |  |
| Zoom e ajuste da tela |  | `evcert/editor-zoom-in`, `evcert/editor-zoom-out`, `evcert/editor-zoom-100`, `evcert/editor-fit-view`, `evcert/editor-fit-horizontal`, `evcert/editor-fit-vertical` | Uma visão da tela: nada a fazer para um agente |
| Mostrar ou ocultar a Lista e as configurações |  | `evcert/editor-layers` | Uma visão do editor |
| Mostrar ou ocultar o painel de configurações |  | `evcert/editor-sidebar` | Uma visão do editor |
| Ir para outra tela |  | `evcert/editor-go-templates`, `evcert/editor-go-certificates`, `evcert/editor-go-events`, `evcert/editor-go-quick`, `evcert/editor-go-settings` | Navegação |

## Configurações

| Ação | Habilidade | Palette | Observação |
|---|---|---|---|
| Abrir a aba: recursos | `evcert/get-settings` | `evcert/admin-settings-features` |  |
| Abrir a aba: certificados | `evcert/get-settings` | `evcert/admin-settings-certificates` |  |
| Abrir a aba: verificação | `evcert/get-settings` | `evcert/admin-settings-verification` |  |
| Abrir a aba: declaração | `evcert/get-settings` | `evcert/admin-settings-declaration` |  |
| Abrir a aba: dados | `evcert/get-settings` | `evcert/admin-settings-data` |  |
| Abrir a aba: ferramentas | `evcert/get-settings` | `evcert/admin-settings-tools` |  |
| Mudar uma configuração | `evcert/update-settings` | `evcert/admin-go-settings` | Toda configuração, menos delete_data, que é para uma pessoa |
| Dizer se os dados são apagados quando o plugin é desinstalado |  |  | Só para pessoas: um agente pode lê-la, não mudá-la |
| Mudar a assinatura | `evcert/update-settings` |  | signature_svg, remove_signature |

## Eventos

| Ação | Habilidade | Palette | Observação |
|---|---|---|---|
| Ver os eventos | `evcert/get-events` | `evcert/admin-go-events` |  |
| Criar um evento | `evcert/create-event` |  |  |
| Mudar um evento | `evcert/update-event` |  |  |
| Mover um evento para a Lixeira | `evcert/trash-event` |  |  |
| Restaurar um evento | `evcert/restore-event` |  |  |
| Excluir um evento de vez | `evcert/delete-event` |  | Pede confirm |

## Participantes

| Ação | Habilidade | Palette | Observação |
|---|---|---|---|
| Ver os participantes de um evento | `evcert/get-participants` |  |  |
| Adicionar participantes (uma lista, texto ou um CSV do Meetup) | `evcert/add-participants` |  |  |
| Mudar um participante | `evcert/update-participant` |  |  |
| Marcar presente, faltou ou inscrito | `evcert/set-participant-status` |  |  |
| Mover participantes para a Lixeira | `evcert/remove-participants` |  |  |
| Restaurar participantes | `evcert/restore-participants` |  |  |
| Emitir os certificados | `evcert/issue-certificates` |  |  |

## Certificados

| Ação | Habilidade | Palette | Observação |
|---|---|---|---|
| Ver e pesquisar os certificados; conferir um código | `evcert/get-certificates` | `evcert/admin-go-certificates` |  |
| Revogar um certificado | `evcert/revoke-certificate` |  |  |
| Corrigir um certificado | `evcert/correct-certificate` |  |  |
| Mover um certificado para a Lixeira | `evcert/trash-certificate` |  |  |
| Restaurar um certificado | `evcert/restore-certificate` |  |  |
| Excluir um certificado de vez | `evcert/delete-certificate` |  | Pede confirm |

## Gerador rápido

| Ação | Habilidade | Palette | Observação |
|---|---|---|---|
| Criar um evento e os certificados dele a partir de uma lista | `evcert/quick-issue` | `evcert/admin-go-quick` |  |
| Importar as pessoas de um WordCamp | `evcert/import-wordcamp-people` |  | Só onde o CampTix (WordCamp.org) está ativo |
| Importar um evento do GatherPress | `evcert/import-gatherpress-event` |  | Só onde o GatherPress está ativo |

## Exportar e importar

| Ação | Habilidade | Palette | Observação |
|---|---|---|---|
| Exportar dados (JSON) | `evcert/export-data` | `evcert/admin-go-export` | As imagens e fontes de um ZIP não viajam |
| Importar dados (JSON) | `evcert/import-data` | `evcert/admin-go-import` | Reescrever e as configurações pedem confirm |

## Ferramentas

| Ação | Habilidade | Palette | Observação |
|---|---|---|---|
| Refazer as páginas, os modelos iniciais, as tabelas, os endereços, o cache | `evcert/run-tool` |  |  |

## Visão geral

| Ação | Habilidade | Palette | Observação |
|---|---|---|---|
| Ver como o site está configurado | `evcert/get-overview` |  |  |
| Ver o esquema do design | `evcert/get-design-schema` |  |  |
| Conferir um design sem salvar | `evcert/validate-design` |  |  |
