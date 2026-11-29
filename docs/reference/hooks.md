---
title: "Hooks"
description: "Filtros e ações para mudar o que o plugin faz."
translatedFrom: 2649d225d21ab3e6527831148b3f9c7f18fccf73
---

Os hooks do plugin têm o prefixo `evcert_`. Os que você mais provavelmente usará:

| Hook | Tipo | O que faz |
|---|---|---|
| `evcert_verification_enabled` | filtro | Ativa ou desativa a verificação no código. |
| `evcert_certificates_title_actions` | ação | Adiciona um link ao lado do título da tela Certificados. |
| `evcert_events_title_actions` | ação | O mesmo para a tela Eventos. |
| `evcert_templates_title_actions` | ação | O mesmo para a tela Modelos. |
| `evcert_settings_group` | filtro | O grupo de configurações do formulário de configurações (para hospedar as configurações em outra tela). |
| `evcert_signature_chooser` | filtro | `media` (padrão) ou `react`: qual janela escolhe a assinatura. |
| `evcert_bundle_max_bytes` | filtro | O maior arquivo que a importação lê (padrão: 20 MB ou o limite de envio). |

A opção `evcert_signature_chooser` faz o mesmo que o filtro dela e não aparece em Configurações: é um interruptor para desenvolvimento.
