---
title: "Arquivos de modelo e blocos"
description: "Um modelo é feito de blocos: como é o arquivo de um modelo e como exportar, importar e limpar um."
translatedFrom: 2649d225d21ab3e6527831148b3f9c7f18fccf73
---

Um **modelo** é guardado como **blocos**, do jeito que o WordPress guarda uma página: um bloco para o certificado e, dentro dele, um bloco para cada retângulo, elipse, linha, forma, imagem, texto, QR code e parte de verificação. O que você vê na tela são esses blocos, e o painel **Lista** é a própria Visão de lista do editor de blocos.

## Exportar, importar e limpar

No editor de modelos, o menu **Opções** (os três pontos) tem:

- **Exportar** baixa o modelo como `certificate.<nome>.html`, um arquivo de blocos. O nome é o título do modelo transformado em slug: *Básico* é `certificate.basico.html`.
- **Importar…** substitui o modelo inteiro por um arquivo de blocos, como um exportado aqui. Um arquivo de qualquer outro tipo é recusado, e nada é salvo até você clicar em **Salvar**.
- **Restaurar o design Básico** traz de volta o modelo Básico.
- **Limpar** esvazia o modelo: a página, as cores Fundo e Texto e a paleta Base e Contraste ficam, e nada mais. Nada em um modelo é obrigatório, nem o nome.

Cada uma dessas ações é um passo do histórico, então **Desfazer** a desfaz.

As telas **Exportar** de Certificados, Eventos e das demais também escrevem cada modelo como blocos, dentro do arquivo (um JSON, ou um ZIP com as fontes e as imagens).

## Como é o arquivo

```html
<!-- wp:events-certificates/certificate {"page":{"width":"297mm","height":"210mm","backgroundColor":"$background","safe":"10mm"}} -->
	<!-- wp:events-certificates/certificate-rect {"inlineStart":"0pt","blockStart":"0pt","width":"841pt","height":"40pt","style":{"color":{"background":"var:preset|color|primary"}}} /-->
	<!-- wp:events-certificates/certificate-text {"inlineStart":"40pt","blockStart":"80pt","width":"300pt","height":"30pt","text":"Dear [[name]], **welcome**","fontFamily":"inter","style":{"typography":{"fontSize":"13pt","fontWeight":"400","textAlign":"center"},"color":{"text":"var:preset|color|text"}}} /-->
	<!-- wp:events-certificates/certificate-svg {"metadata":{"name":"Seal"},"inlineStart":"600pt","blockStart":"480pt","width":"120pt","height":"44pt","viewBox":"0 0 120 44"} -->
		<!-- wp:draw/svg-path {"d":"M0 0L10 10Z","fill":"var:preset|color|text"} /-->
	<!-- /wp:events-certificates/certificate-svg -->
<!-- /wp:events-certificates/certificate -->
```

- A página tem comprimentos com a unidade e não tem versão: o tamanho dela fica na unidade que o deixa redondo (`297mm` por `210mm` para um A4, `11in` por `8.5in` para uma carta), e a margem de segurança fica em milímetros (por padrão).
- Um modelo vazio é só a página dele (`{"page":{"width":"297mm","height":"210mm"}}`): sem cores, sem tema. Um grupo não diz `id` (ele é refeito pela posição quando o arquivo é lido); um bloco que significa algo, como a assinatura, mantém o próprio. Os **dados de prévia** da aba Certificado viajam no atributo `sample` do bloco do certificado.
- Um bloco diz o visual dele com os atributos que um bloco do núcleo diz: `style.typography` (`fontSize`, `fontWeight`, `lineHeight`, `letterSpacing`, `textAlign`, `textTransform`), `style.color` (`text`, `background`), `style.border`, `style.spacing`, `fontFamily` (o slug de uma fonte que este site tem, como `inter`; o nome como está para qualquer outra), `lock` e `metadata.name`. Todo comprimento tem a unidade (`"13pt"`, `"4.4mm"`); um arquivo com números simples (pontos) ainda é lido. O `viewBox` de um desenho está nas unidades dele. Um bloco não tem `anchor` (o id dele), a menos que o id signifique algo (`title`, um rótulo e o valor dele). As cores são uma predefinição do modelo (`var:preset|color|primary`).
- Toda forma é um bloco deste plugin (`certificate-rect`, `certificate-text`, `certificate-svg`, `certificate-group`…). A data de emissão é `certificate-date-of-emission`: sem `text`, ela mostra a data no formato de data do site, e `"text":"d/m/Y"` é o formato em que ela é mostrada (as letras de Configurações → Geral; uma barra invertida é escrita duas vezes no arquivo). Um desenho (SVG) é um bloco com os caminhos preenchidos como blocos internos (`draw/svg-path`, com `d`, `fill` e `rule`): nenhum código SVG é guardado. Só os elementos `<path d="…">` são lidos e só o preenchimento deles é desenhado: traços ainda não são desenhados, e formas, texto e traços precisam ser convertidos em caminhos preenchidos antes.
- O que um arquivo não pode ter é deixado de fora quando ele é salvo ou importado: outros tipos de bloco, atributos que um bloco não tem, imagens que não estão na Biblioteca de mídia deste site, caminhos que não são feitos de comandos e números. É a mesma limpeza de qualquer modelo.

## Onde fica o código

A leitura, a escrita e a limpeza desses blocos são a biblioteca [`camaleaun/draw`](https://github.com/camaleaun/draw) (Composer e TypeScript), e as formas também são um plugin à parte, o *Draw*, que as desenha como SVG em qualquer página. O PDF é só deste plugin: a biblioteca e o plugin Draw fazem SVG e nada mais.

## Um modelo com suas imagens e fontes

O arquivo `.html` leva o nome de uma fonte e o endereço de uma imagem, não os arquivos. Quando o modelo salvo usa imagens da Biblioteca de mídia ou fontes instaladas no WordPress, o menu Opções do editor (e a palette de comandos) também oferece **Exportar com seus arquivos (.zip)**: o ZIP tem o modelo, as imagens e as fontes dele. Importar o ZIP (Certificados › Importar, ou `events-certificates/import-template` com o `zip`) traz as imagens para a Biblioteca de mídia e as fontes para a Biblioteca de Fontes. Uma família de fontes que o site não tem nunca é baixada por você: a importação diz quais faltam, e o certificado é desenhado com a Sem serifa ou a Com serifa até você instalá-las na Biblioteca de Fontes.

## O mesmo na palette de comandos

Tudo o que a tela do editor faz tem um comando na palette (<kbd>⌘K</kbd> ou <kbd>Ctrl K</kbd>): adicionar um bloco, alinhar, ordenar, Exportar, Exportar com seus arquivos, Importar, Limpar, Restaurar, a visualização e os idiomas. Nas outras telas do plugin, a palette vai para uma tela, começa um modelo novo ou abre a busca de modelos.
