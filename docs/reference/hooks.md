---
title: "Hooks"
description: "Filtros e ações para mudar o que o plugin faz."
translatedFrom: d6d5756f47d0223ce1e7e9778508aa14d7f8b445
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
| `evcert_editor_preview_fields` | filtro | As linhas dos **Dados de prévia** do editor: `chave => [ 'label' => …, 'title' => … ]`. |
| `evcert_bundle_max_bytes` | filtro | O maior arquivo que a importação lê (padrão: 20 MB ou o limite de envio). |

Os Dados de prévia do editor de modelos mostram Participante, Evento, Local, Carga horária e Detalhes. Função, Signatário e Função do signatário ficam de fora (os valores de exemplo continuam existindo: os textos e o verso do certificado os usam). Para trazê-los de volta:

```php
add_filter( 'evcert_editor_preview_fields', function ( $fields ) {
	$fields['role']        = array( 'label' => __( 'Função', 'meu-plugin' ) );
	$fields['signer_name'] = array( 'label' => __( 'Signatário', 'meu-plugin' ) );
	$fields['signer_role'] = array( 'label' => __( 'Função do signatário', 'meu-plugin' ) );
	return $fields;
} );
```

O `title` de um campo é o rótulo do popover quando ele deve dizer mais que a linha (Carga horária / Carga horária (horas)).

A opção `evcert_signature_chooser` faz o mesmo que o filtro dela e não aparece em Configurações: é um interruptor para desenvolvimento.
