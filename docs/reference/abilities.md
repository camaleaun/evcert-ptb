---
title: "Habilidades"
description: "As ações da Abilities API do WordPress que o plugin registra."
translatedFrom: ee6d6950706da34652d7a65051d6367bf7328007
---

O plugin registra **habilidades** (a Abilities API do WordPress), para que ferramentas e agentes possam trabalhar com eventos e certificados. Elas exigem a capacidade de gerenciamento.

| Habilidade | O que faz |
|---|---|
| `evcert/get-overview` | Por onde começar: se os certificados podem ser conferidos neste site, quem assina, quantos certificados há por situação, os eventos, os modelos e as integrações ativas. |
| `evcert/get-design-schema` | Comece aqui para trabalhar com um modelo: como um design é escrito como markup de blocos (os blocos, as regras, um exemplo), as chaves de campo, fontes, papéis, idiomas e limites. |
| `evcert/get-templates` | Lista os modelos: papéis, padrão, o do Gerador rápido, certificados desenhados, onde editar. |
| `evcert/get-template` | Lê um modelo inteiro, como markup de blocos (como ele é guardado e como a Exportação o escreve). |
| `evcert/validate-design` | Confere o markup de um design como o salvar faz, sem mudar nada: o markup que seria mantido, o que foi descartado e onde. |
| `evcert/update-template` | Muda o título, os papéis e/ou o design inteiro de um modelo como markup de blocos (limpo como o salvar do editor; `dry_run`, `if_modified`). |
| `evcert/patch-template` | Muda elementos de um modelo pelo id (set, insert, remove, move), tudo ou nada, salvo como o update-template. |
| `evcert/render-template` | Desenha um modelo (ou o markup de um design) como um certificado com os dados de prévia, em um idioma, claro ou escuro, frente ou página de declaração: `html`, `pdf` (base64) ou `png` (base64, onde o servidor tem Imagick com Ghostscript). |
| `evcert/create-template` | Cria um modelo a partir do Básico, em branco, uma cópia, ou o markup de um design que você traz (limpo; partes descartadas são informadas). |
| `evcert/set-template-use` | Faz de um modelo o padrão (para todos os que sobram) ou o do Gerador rápido. |
| `evcert/move-template` | Move um modelo na lista: para cima ou para baixo, ou depois de outro modelo (o lugar que um arrasto dá). |
| `evcert/trash-template`, `evcert/restore-template` | Movem um modelo para a Lixeira (nunca o padrão) e de volta. |
| `evcert/delete-template` | Exclui de vez um modelo da Lixeira (`confirm: true`). |
| `evcert/restore-starter-templates` | Cria os modelos iniciais Básico e Meetup que estiverem faltando. |
| `evcert/trash-event`, `evcert/restore-event` | Movem um evento para a Lixeira (os participantes e certificados ficam) e o trazem de volta. |
| `evcert/delete-event` | Exclui de vez um evento da Lixeira (`confirm: true`); os certificados dele continuam válidos. |
| `evcert/update-participant` | Muda o nome e o e-mail de um participante. |
| `evcert/restore-participants` | Tira participantes da Lixeira do evento. |
| `evcert/correct-certificate` | Corrige um certificado válido (um código novo com a verificação ativa, no próprio lugar sem ela). |
| `evcert/trash-certificate`, `evcert/restore-certificate` | Movem um certificado para a Lixeira (o código dele deixa de responder) e de volta. |
| `evcert/delete-certificate` | Exclui de vez um certificado da Lixeira (`confirm: true`). |
| `evcert/run-tool` | Roda uma ferramenta de Configurações > Ferramentas (páginas, modelos iniciais, tabelas, endereços, cache); o que move uma página para a Lixeira exige `confirm: true`. |
| `evcert/export-data` | Exporta modelos, eventos, pessoas, certificados e/ou configurações como um pacote em JSON (o que Configurações > Exportar escreve, sem as imagens e fontes de um ZIP). |
| `evcert/import-data` | Traz um pacote; o que já existe é ignorado, e `existing: update` e a seção de configurações exigem `confirm: true`. |
| `evcert/export-template` | Entrega um modelo como o arquivo que a Exportação do editor escreve (markup de blocos). |
| `evcert/import-template` | Cria um modelo a partir de um arquivo assim, ou reescreve o indicado por `id`. |
| `evcert/get-events` | Lista eventos. |
| `evcert/create-event`, `evcert/update-event` | Adicionam ou mudam um evento. |
| `evcert/get-participants` | Lista os participantes de um evento (não a Lixeira). |
| `evcert/add-participants` | Adiciona participantes. |
| `evcert/set-participant-status` | Marca presente, faltou ou inscrito. |
| `evcert/remove-participants` | Move participantes para a Lixeira do evento. |
| `evcert/issue-certificates` | Emite os certificados de quem esteve presente. |
| `evcert/get-certificates` | Lista ou pesquisa certificados (não a Lixeira); também responde "este código é válido?". |
| `evcert/revoke-certificate` | Revoga um certificado: a página dele passa a dizer que não é mais válido. |
| `evcert/quick-issue` | Cria um evento, adiciona quem esteve presente e emite os certificados deles de uma vez. |
| `evcert/import-wordcamp-people`, `evcert/import-gatherpress-event` | Trazem as pessoas de um WordCamp, ou um evento do GatherPress (só onde essa integração está ativa). |
| `evcert/get-settings`, `evcert/update-settings` | Lê e muda configurações. |

Abra `wp-json/wp-abilities/v1` no seu site para ver a lista exata e os esquemas.
