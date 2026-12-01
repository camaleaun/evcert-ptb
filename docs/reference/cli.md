---
title: "Linha de comando"
description: "Comandos do WP-CLI para refazer o que o plugin cria uma vez."
translatedFrom: 18856eb0d46fc5845e16ddb2bfa44d9ac7958f2c
---

Os comandos rodam como administrador: adicione `--user=<login>`. Em uma rede, rode-os uma vez para cada site (`--url=<site>`).

| Comando | O que faz |
|---|---|
| `wp evcert tools list` | As ações e o estado em que cada uma está. `--format=json` para scripts. |
| `wp evcert tools run <id>` | Roda uma ação. |
| `wp evcert tools run all` | Roda as ações que não mexem em páginas (`templates`, `tables`, `addresses`, `cache`). |
| `wp evcert quick-page recreate` | O mesmo que `tools run quick-page`. |

## As ações

| ID | O que faz |
|---|---|
| `quick-page` | Move a página do Gerador rápido para a Lixeira e a cria de novo, no idioma do site. |
| `verify-page` | Cria a página de conferência quando ela está faltando. `--trash-existing` move a que existe para a Lixeira e cria uma nova. |
| `mine-page` | O mesmo para a página "Obter meu certificado". |
| `templates` | Cria o Básico e o Meetup quando faltam e deixa os que você tem como estão. `--make-default` também faz do Básico o modelo padrão e do Meetup o do Gerador rápido. |
| `tables` | Cria ou atualiza as tabelas. Nenhum dado é perdido. |
| `addresses` | Faz o WordPress aprender de novo os endereços dos certificados. |
| `cache` | Esvazia as imagens de compartilhamento, as fontes dos PDFs e os nomes de idiomas. Elas são refeitas quando preciso. |

Uma ação que move uma página para a Lixeira pergunta antes; `--yes` pula a pergunta. O pepper dos documentos nunca é alterado.

```
wp --user=admin evcert tools list
wp --user=admin evcert tools run templates --make-default
wp --user=admin evcert tools run quick-page --yes
```
