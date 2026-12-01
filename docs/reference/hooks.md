---
title: "Hooks"
description: "Filtros e ações para mudar o que o plugin faz."
translatedFrom: 18856eb0d46fc5845e16ddb2bfa44d9ac7958f2c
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
| `evcert_editor_preview_fields` | filtro | As linhas dos **Dados de prévia** do editor (`chave => [ 'label' => …, 'title' => … ]`; recebe o ID do modelo). |
| `evcert_editor_grid` | filtro | Se o editor de modelos oferece **Grade** como layout (o seletor de variações, o menu Opções). Desligado por padrão; a opção `evcert_editor_grid` é o sinalizador de onde o filtro parte. Um design que já tem uma grade continua funcionando e aparecendo. |
| `evcert_bundle_max_bytes` | filtro | O maior arquivo que a importação lê (padrão: 20 MB ou o limite de envio). |

Os Dados de prévia do editor de modelos mostram aquilo com que o modelo é preenchido: Participante, Evento, Local e Carga horária e, no modelo do gerador rápido, Participante, Evento, Signatário e Função do signatário (tudo o que o gerador rápido preenche). Função e Detalhes ficam de fora (os valores de exemplo continuam existindo: os textos e o verso do certificado os usam). O filtro recebe o ID do modelo como segundo argumento. Para trazê-los de volta:

```php
add_filter( 'evcert_editor_preview_fields', function ( $fields, $template_id ) {
	$fields['role']    = array( 'label' => __( 'Função', 'meu-plugin' ) );
	$fields['details'] = array( 'label' => __( 'Detalhes', 'meu-plugin' ) );
	return $fields;
}, 10, 2 );
```

O `title` de um campo é o rótulo do popover quando ele deve dizer mais que a linha (Carga horária / Carga horária (horas)).

A opção `evcert_signature_chooser` faz o mesmo que o filtro dela e não aparece em Configurações: é um interruptor para desenvolvimento.
