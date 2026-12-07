---
title: "Restringir a exportação e a importação"
description: "Para administradores de rede: desligue o que leva arquivos e desenhos para dentro e para fora do plugin, sem tela nas configurações."
translatedFrom: ee6d6950706da34652d7a65051d6367bf7328007
---

A Exportação e a Importação podem levar fontes, imagens e desenhos vetoriais (caminhos SVG) de um site para outro. Em uma rede (multisite do WordPress) você pode querer restringir isso por segurança. **Não há tela nas configurações** para isso: é uma constante, uma opção e filtros, para quem administra a rede.

## Os recursos

| Recurso | O que permite |
|---|---|
| `export` | A tela Exportar e o download. |
| `import` | O assistente de importação. |
| `zip` | Pacotes ZIP (fazê-los e lê-los), que levam as fontes e as imagens. |
| `fonts` | Receber fontes em um pacote e instalá-las (precisa de `zip`). |
| `pictures` | Receber imagens da Biblioteca de mídia em um pacote e criá-las (precisa de `zip`). |
| `vectors` | Os desenhos vetoriais (caminhos SVG) dentro de um pacote. |

Em um **site único** sem plugin de eventos, tudo é permitido; com o **GatherPress ou o CampTix** ativo, `export` e `import` ficam desativados por padrão (um único modelo ainda pode ser exportado pelo editor). Em uma **rede**, `zip`, `fonts`, `pictures` e `vectors` são permitidos só para **super administradores**; `export` e `import` seguem a regra acima.

## Como configurá-los

No `wp-config.php` ou em um plugin de uso obrigatório:

```php
define( 'EVCERT_RESTRICTIONS', array( 'zip' => false, 'vectors' => false ) );
```

Com o WP-CLI (uma opção, guardada no banco de dados):

```bash
wp option update evcert_restrictions '{"zip":false,"vectors":false}' --format=json
```

Ou com filtros, que têm a última palavra (o primeiro recebe a lista inteira, o segundo um único recurso):

```php
add_filter( 'evcert_restrictions', function ( $features ) {
	$features['pictures'] = false;
	return $features;
} );

add_filter( 'evcert_allow_vectors', function ( $allowed, $user_id ) {
	return user_can( $user_id, 'manage_network' );
}, 10, 2 );
```

Ordem: os padrões, a opção, a constante e depois os filtros.

## O que um site restrito faz

- A **Exportação** é só um arquivo JSON, **sem** desenhos vetoriais e **sem** imagens: os lugares ficam (posição, tamanho e nome) e vazios.
- A **Importação** deixa de fora o que o arquivo tem de um recurso desativado e diz isso no registro. Um ZIP é recusado onde `zip` está desativado. Um modelo entra com **lugares vazios** (um retângulo tracejado com o nome) para que a pessoa desenhe o SVG de novo ou escolha a imagem à mão.
- A assinatura do próprio site não é apagada por uma importação que deixa a assinatura de fora.
- Com `export` ou `import` desativado, os botões e as telas somem, e as requisições respondem **403**.
