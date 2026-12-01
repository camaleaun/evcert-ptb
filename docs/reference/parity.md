---
title: "O que um agente e a palette podem fazer"
description: "Cada ação da interface, com a habilidade e o comando da palette que a fazem."
translatedFrom: 18856eb0d46fc5845e16ddb2bfa44d9ac7958f2c
---

Esta tabela é feita a partir de `docs/parity.json` no plugin: cada coisa que uma pessoa faz em uma tela, a **habilidade** que um agente de IA usa para ela (veja [Habilidades](../abilities/)) e o **comando** da palette (Cmd/Ctrl + K) que leva a ela. Uma ação sem habilidade diz o porquê.

## Modelos

| Ação | Habilidade | Palette | Observação |
|---|---|---|---|
| Ver a lista de modelos | `events-certificates/get-templates` | `evcert/admin-go-templates` |  |
| Criar um modelo novo (Básico, em branco ou uma cópia) | `events-certificates/create-template` | `evcert/admin-new-template` |  |
| Duplicar um modelo | `events-certificates/create-template` |  | start: copy, copy_of: o ID |
| Renomear um modelo | `events-certificates/update-template` |  |  |
| Dizer a quais papéis um modelo se aplica | `events-certificates/update-template` |  |  |
| Fazer de um modelo o padrão | `events-certificates/set-template-use` |  | use: everyone |
| Fazer de um modelo o do Gerador rápido | `events-certificates/set-template-use` |  | use: quick-generator |
| Mover um modelo na lista (arrastar, ou para cima/baixo) | `events-certificates/move-template` |  | after: o modelo depois do qual ele vai (o que um arrasto diz) |
| Mover um modelo para a Lixeira | `events-certificates/trash-template` |  | O padrão fica |
| Restaurar um modelo da Lixeira | `events-certificates/restore-template` |  |  |
| Excluir um modelo de vez | `events-certificates/delete-template` |  | Pede confirm |
| Esvaziar a Lixeira de modelos |  |  | Exclua cada um com delete-template |
| Restaurar os modelos iniciais | `events-certificates/restore-starter-templates` |  |  |
| Abrir um modelo pelo nome | `events-certificates/get-template` |  | Palette: Abrir modelo: <nome> (uma busca, não um comando fixo) |
| Edição rápida de um modelo (nome, slug, papéis) | `events-certificates/update-template` |  | title, slug, roles |

## Editor

| Ação | Habilidade | Palette | Observação |
|---|---|---|---|
| Salvar o modelo | `events-certificates/update-template` | `evcert/editor-save` |  |
| Mudar um elemento de um modelo (uma parte, pelo id) | `events-certificates/patch-template` |  | O jeito de um agente mudar uma parte sem enviar o design inteiro; uma pessoa edita o elemento no editor |
| Desfazer e refazer |  | `evcert/editor-undo` | O histórico da sessão de edição: um agente escreve o design inteiro |
| Refazer |  | `evcert/editor-redo` | O histórico da sessão de edição |
| Adicionar um bloco | `events-certificates/update-template` | `evcert/editor-add` | Os elementos de um design são escritos inteiros; veja get-design-schema |
| Adicionar: Texto | `events-certificates/update-template` | `evcert/editor-add-text` |  |
| Adicionar: Linha | `events-certificates/update-template` | `evcert/editor-add-line` |  |
| Adicionar: Retângulo | `events-certificates/update-template` | `evcert/editor-add-rect` |  |
| Adicionar: Elipse | `events-certificates/update-template` | `evcert/editor-add-ellipse` |  |
| Adicionar: Grupo | `events-certificates/update-template` | `evcert/editor-add-group` |  |
| Adicionar: Imagem | `events-certificates/update-template` | `evcert/editor-add-image` |  |
| Adicionar: SVG | `events-certificates/update-template` | `evcert/editor-add-svg` |  |
| Adicionar: Logo | `events-certificates/update-template` | `evcert/editor-add-logo` |  |
| Adicionar: Data de emissão | `events-certificates/update-template` | `evcert/editor-add-date-of-emission` |  |
| Adicionar: Assinatura | `events-certificates/update-template` | `evcert/editor-add-signature` |  |
| Adicionar: Verificação | `events-certificates/update-template` | `evcert/editor-add-verification` |  |
| Escrever ou mudar um texto, os campos e as marcas dele | `events-certificates/update-template` |  | trechos e campos no design |
| Escrever um texto em outro idioma | `events-certificates/update-template` | `evcert/editor-language-*` | variants[locale]; um comando da palette por idioma |
| Agrupar e desagrupar elementos | `events-certificates/update-template` | `evcert/editor-group` | group, row, stack ou grid (arrange) |
| Desagrupar | `events-certificates/update-template` | `evcert/editor-ungroup` |  |
| Bloquear, desbloquear | `events-certificates/update-template` | `evcert/editor-lock` |  |
| Renomear um bloco | `events-certificates/update-template` | `evcert/editor-rename` |  |
| Renomear o modelo | `events-certificates/update-template` | `evcert/editor-rename-template` |  |
| Adicionar um bloco antes ou depois de outro | `events-certificates/update-template` | `evcert/editor-add-before`, `evcert/editor-add-after` |  |
| Ocultar, mostrar | `events-certificates/update-template` | `evcert/editor-hide` |  |
| Alinhar elementos | `events-certificates/update-template` | `evcert/editor-align-left`, `evcert/editor-align-center`, `evcert/editor-align-right`, `evcert/editor-align-top`, `evcert/editor-align-middle`, `evcert/editor-align-bottom` | Seis alinhamentos |
| Trazer para a frente, enviar para trás | `events-certificates/update-template` | `evcert/editor-front`, `evcert/editor-forward`, `evcert/editor-backward`, `evcert/editor-back` | A ordem da lista é a ordem do design |
| Duplicar a seleção | `events-certificates/update-template` | `evcert/editor-duplicate` |  |
| Excluir a seleção | `events-certificates/update-template` | `evcert/editor-delete` |  |
| Selecionar tudo |  | `evcert/editor-select-all` | A seleção é da sessão de edição |
| Posição (início em linha, início do bloco, alinhar, restrições) e dimensões (largura, altura, altura do texto, rotação, opacidade) | `events-certificates/update-template` | `evcert/editor-tab-block` | inlineStart, blockStart, width, height, layout (âncoras) no arquivo; sem height é Auto |
| Tipografia: fonte, tamanho, altura da linha, espaçamento entre letras, caixa | `events-certificates/update-template` | `evcert/editor-tab-block` |  |
| Cor, borda, raio, contorno | `events-certificates/update-template` | `evcert/editor-tab-block` |  |
| Página: tamanho, margem, fundo | `events-certificates/update-template` | `evcert/editor-tab-design` |  |
| Cores e tema (valores claro e escuro) | `events-certificates/update-template` | `evcert/editor-tab-design` |  |
| Dados de prévia do design | `events-certificates/update-template` | `evcert/editor-tab-design` | sample |
| A quais papéis o modelo se aplica | `events-certificates/update-template` | `evcert/editor-tab-design` | roles |
| Ver o modelo como um certificado | `events-certificates/render-template` | `evcert/editor-preview` | html, pdf ou png; locale, claro ou escuro, frente ou verso |
| Modo escuro | `events-certificates/render-template` | `evcert/editor-dark` | mode: dark, quando as Configurações o oferecem |
| Mostrar a página de declaração | `events-certificates/render-template` | `evcert/editor-side` | side: back |
| Exportar o modelo como um arquivo | `events-certificates/export-template` | `evcert/editor-export` | O markup de blocos; um único modelo não é restrito (ADR 0044) |
| Exportar um modelo com suas imagens e fontes (.zip) | `events-certificates/export-template` | `evcert/editor-export-zip` | format: zip; import-template aceita o zip; missing_fonts diz as famílias que o site não tem (nunca baixadas) |
| Importar um arquivo de modelo | `events-certificates/import-template` | `evcert/editor-import` | Um modelo novo, ou o indicado por id |
| Limpar o design | `events-certificates/update-template` | `evcert/editor-clear` |  |
| Restaurar o design | `events-certificates/restore-starter-templates` | `evcert/editor-restore` |  |
| Zoom e ajuste da tela |  | `evcert/editor-zoom-in`, `evcert/editor-zoom-out`, `evcert/editor-zoom-100`, `evcert/editor-fit-view`, `evcert/editor-fit-horizontal`, `evcert/editor-fit-vertical` | Uma visão da tela: nada a fazer para um agente |
| Mostrar ou ocultar a Lista e as configurações |  | `evcert/editor-layers` | Uma visão do editor |
| Mostrar ou ocultar o painel de configurações |  | `evcert/editor-sidebar` | Uma visão do editor |
| Ir para outra tela |  | `evcert/editor-go-templates`, `evcert/editor-go-certificates`, `evcert/editor-go-events`, `evcert/editor-go-quick`, `evcert/editor-go-settings` | Navegação |

## Configurações

| Ação | Habilidade | Palette | Observação |
|---|---|---|---|
| Abrir a aba: recursos | `events-certificates/get-settings` | `evcert/admin-settings-features` |  |
| Abrir a aba: certificados | `events-certificates/get-settings` | `evcert/admin-settings-certificates` |  |
| Abrir a aba: verificação | `events-certificates/get-settings` | `evcert/admin-settings-verification` |  |
| Abrir a aba: declaração | `events-certificates/get-settings` | `evcert/admin-settings-declaration` |  |
| Abrir a aba: dados | `events-certificates/get-settings` | `evcert/admin-settings-data` |  |
| Abrir a aba: ferramentas | `events-certificates/get-settings` | `evcert/admin-settings-tools` |  |
| Mudar uma configuração | `events-certificates/update-settings` | `evcert/admin-go-settings` | Toda configuração, menos delete_data, que é para uma pessoa |
| Dizer se os dados são apagados quando o plugin é desinstalado |  |  | Só para pessoas: um agente pode lê-la, não mudá-la |
| Mudar a assinatura | `events-certificates/update-settings` |  | signature_svg, remove_signature |

## Eventos

| Ação | Habilidade | Palette | Observação |
|---|---|---|---|
| Ver os eventos | `events-certificates/get-events` | `evcert/admin-go-events` |  |
| Criar um evento | `events-certificates/create-event` |  |  |
| Mudar um evento | `events-certificates/update-event` |  |  |
| Mover um evento para a Lixeira | `events-certificates/trash-event` |  |  |
| Restaurar um evento | `events-certificates/restore-event` |  |  |
| Excluir um evento de vez | `events-certificates/delete-event` |  | Pede confirm |

## Participantes

| Ação | Habilidade | Palette | Observação |
|---|---|---|---|
| Ver os participantes de um evento | `events-certificates/get-participants` |  |  |
| Adicionar participantes (uma lista, texto ou um CSV do Meetup) | `events-certificates/add-participants` |  |  |
| Mudar um participante | `events-certificates/update-participant` |  |  |
| Marcar presente, faltou ou inscrito | `events-certificates/set-participant-status` |  |  |
| Mover participantes para a Lixeira | `events-certificates/remove-participants` |  |  |
| Restaurar participantes | `events-certificates/restore-participants` |  |  |
| Emitir os certificados | `events-certificates/issue-certificates` |  |  |

## Certificados

| Ação | Habilidade | Palette | Observação |
|---|---|---|---|
| Ver e pesquisar os certificados; conferir um código | `events-certificates/get-certificates` | `evcert/admin-go-certificates` |  |
| Revogar um certificado | `events-certificates/revoke-certificate` |  |  |
| Corrigir um certificado | `events-certificates/correct-certificate` |  |  |
| Mover um certificado para a Lixeira | `events-certificates/trash-certificate` |  |  |
| Restaurar um certificado | `events-certificates/restore-certificate` |  |  |
| Excluir um certificado de vez | `events-certificates/delete-certificate` |  | Pede confirm |

## Gerador rápido

| Ação | Habilidade | Palette | Observação |
|---|---|---|---|
| Criar um evento e os certificados dele a partir de uma lista | `events-certificates/quick-issue` | `evcert/admin-go-quick` |  |
| Importar as pessoas de um WordCamp | `events-certificates/import-wordcamp-people` |  | Só onde o CampTix (WordCamp.org) está ativo |
| Importar um evento do GatherPress | `events-certificates/import-gatherpress-event` |  | Só onde o GatherPress está ativo |

## Exportar e importar

| Ação | Habilidade | Palette | Observação |
|---|---|---|---|
| Exportar dados (JSON) | `events-certificates/export-data` | `evcert/admin-go-export` | As imagens e fontes de um ZIP não viajam |
| Importar dados (JSON) | `events-certificates/import-data` | `evcert/admin-go-import` | Reescrever e as configurações pedem confirm |

## Ferramentas

| Ação | Habilidade | Palette | Observação |
|---|---|---|---|
| Refazer as páginas, os modelos iniciais, as tabelas, os endereços, o cache | `events-certificates/run-tool` |  |  |

## Visão geral

| Ação | Habilidade | Palette | Observação |
|---|---|---|---|
| Ver como o site está configurado | `events-certificates/get-overview` |  |  |
| Ver o esquema do design | `events-certificates/get-design-schema` |  |  |
| Conferir um design sem salvar | `events-certificates/validate-design` |  |  |
