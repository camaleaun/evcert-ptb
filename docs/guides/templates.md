---
title: "Modelos e o editor"
description: "Desenhe o visual de um certificado: blocos, cores, papéis."
translatedFrom: ee6d6950706da34652d7a65051d6367bf7328007
---

Um **modelo** diz como um certificado se parece. **Certificados › Modelos** os lista; um é o **padrão** e vale para todos que não são cobertos por outro. Um site novo começa com dois: o **Básico**, o padrão, e o **Meetup**, que o Gerador rápido usa (o mesmo layout com "WordPress Meetup" na faixa). Um modelo adicionado pelo formulário (a partir do design Básico, de um design em branco ou de outro modelo) abre no editor; duplicar um pela linha dele mantém você na lista.

![O editor de modelos.](../../../assets/screenshots/editor.webp)

## O editor

O editor mostra a página do certificado como você a desenha:

- **Digitar em um texto**: um texto novo ou vazio abre pronto para digitar, com o lápis (**Edit text**) pressionado; aperte o lápis (ou Esc) para mover e redimensionar o texto, e aperte-o de novo, clique no texto ou aperte Enter para digitar. Agrupar (Cmd+G) também funciona enquanto você digita, e apagar o último bloco deixa um texto vazio, como um post mantém um parágrafo vazio. Um texto vazio mostra *Bloco / e Campo [[*. Digite **/** para adicionar um bloco (num texto vazio ele toma o lugar do texto, e depois de um texto com palavras entra logo depois dele) e **[[** para inserir um valor, como o nome do participante; cada lista filtra enquanto você digita, as setas e o Enter escolhem, e o Esc fecha.
- **Blocos**: texto, formas, imagens, um SVG, o **logotipo**, a **assinatura**, o **bloco de verificação** (QR code, código e uma dica), a **data de emissão** e mais. Os textos podem usar valores como o nome do participante, o evento, a data e as horas (escreva um valor como `[[name]]` ou `[[issued_date:long]]`, **negrito** como `**negrito**` e *itálico* como `*itálico*`). A data de emissão mostra a data no formato de Configurações → Geral; edite-a e escreva outro formato (`d/m/Y`, `j \d\e F \d\e Y`) para mudá-lo.
- **Seleção**: clique em um bloco (dentro de um grupo, ele seleciona o grupo; o clique duplo desce um nível). Shift+clique seleciona um intervalo, Cmd/Ctrl+clique adiciona ou remove um, e arrastar uma caixa sobre a página seleciona o que ela toca. Cmd+A seleciona tudo (de novo: o grupo), Esc sobe de volta. Com vários selecionados, Delete, Shift+Cmd+D, as setas e o arrastar agem em todos, e a barra sobre eles os agrupa (Grupo, Linha, Pilha, Grade) ou abre o menu Opções. Cmd+C, Cmd+X e Cmd+V copiam, recortam e colam blocos, inclusive para outro modelo. O menu **Opções** de um bloco (na barra dele e na Lista) é o do editor de posts, com os mesmos atalhos: Copiar, Recortar, Duplicar (Shift+Cmd+D), Adicionar antes e Adicionar depois (Option+Cmd+T e Y, na barra), Agrupar (Cmd+G), Bloquear, Renomear (Option+Cmd+R), Ocultar (Shift+Cmd+H) e Excluir (Ctrl+Option+Z, ou Backspace). No Windows e no Linux use Ctrl no lugar de Cmd, Alt no lugar de Option e Shift+Alt+Z para Excluir. Trazer para a frente e Enviar para trás ficam na paleta de comandos.
- **Posição**: o painel **Posição** começa com uma linha, **Em linha** e **Em bloco**; o botão de menu no canto de cada campo tem a **âncora** do eixo dele (esquerda, centro ou direita em Em linha; topo, meio ou base em Em bloco), e o campo mostra a distância a partir dela (a partir do centro, um número negativo fica à esquerda ou acima). O menu do painel (o +) adiciona **Âncora**. **Âncora** diz de onde um bloco é medido (**Página**, margem **Segura** ou o grupo dele): **Em linha** e **Em bloco** mostram a posição a partir dela (a partir da margem segura, a posição na página menos a margem), e o arquivo guarda a posição na página. **Preencher**, no painel **Layout**, deixa a largura ou a altura em 100% da caixa. Mudar a âncora mantém o bloco onde está e escreve o deslocamento de novo a partir da nova âncora, na unidade que ele tinha (um bloco ancorado à direita continua à direita quando a página muda). **Justificação** e **Alinhamento vertical**, no menu do painel **Layout**, **movem** o bloco para aquele lado da caixa dele e mantêm a âncora. Um bloco que preenche não tem o que alinhar, e um posicionado por uma linha, uma pilha ou uma grade é posicionado pelo grupo. Com vários blocos selecionados, **Alinhar** no menu Opções (⋮) os alinha à caixa que formam juntos. As **Dimensões** começam com **Largura** e **Altura** e a corrente entre elas (**Travar proporção** / **Destravar proporção**, para formas, o QR code, desenhos e assinaturas): travada, mudar uma muda a outra e mantém a proporção; a altura de um texto (Auto, Fixa, Preencher), a Rotação e a Opacidade estão no menu dele. Tipografia e Layout começam vazios, e um texto novo usa a cor de texto do modelo até você adicionar uma cor.
- **Opacidade** e **Rotação** andam por etapas (a opacidade de 20% em 20%, a rotação de 90° em 90°). O botão com o ícone de ajustes ao lado do nome abre o campo e um slider que anda de um em um, para digitar 35% ou 45°; um valor que não é etapa abre os dois sozinho.
- **Tamanho do texto**: escolha um tamanho da lista ou digite o seu em px (aqui um pixel é um ponto), com quantas casas decimais quiser (12,5, 9,75); as setas e o controle deslizante andam de 0,1 em 0,1.
- **Cores** (a seção Cores da barra lateral, sempre aberta) guardam o **Tema** e as cores que o certificado usa. O **Tema** é a lista de cores para escolher, e **Elementos** são as cores que o certificado usa (Texto, Fundo, marca, linhas…). Nenhuma é fixa: cada uma pode ser renomeada (em Mostrar detalhes) e removida; um modelo novo começa com Base e Contraste no Tema e Texto e Fundo em Elementos, e um vazio (Limpar) começa sem nenhuma. O **+** adiciona uma cor (Cor 1, Cor 2…) e abre o nome dela. Um certificado sem cores ainda funciona: o texto é preto e a página branca. Por padrão, um certificado é claro, então cada cor é um círculo e um valor (o PDF é sempre claro). Com **Configurações → Cores do certificado → Claro e escuro**, cada cor mostra dois círculos, Claro e Escuro; clique nela para escolher o valor Claro e o Escuro em duas abas, do tema ou de qualquer cor, ou Limpar (uma cor pode não ter valor). Os valores escuros que você deu a uma cor são mantidos quando você volta para só claro. Uma cor guarda os valores que você deu a ela, então mudar o tema depois não muda nada que já foi definido. Sem um valor Escuro, o Claro é usado no modo escuro. Com Claro e escuro, o botão de lua no cabeçalho da seção (e o da barra superior) mostra a prévia do certificado no modo escuro. Um fundo branco puro fica sem pintura no PDF, para o papel aparecer. Os **Dados de prévia** também ficam sempre abertos: mude os valores de exemplo que o editor mostra (Participante, Evento, Local e Carga horária, ou o que o gerador rápido preenche no modelo dele; um site pode mudar as linhas com o filtro `evcert_editor_preview_fields`).
- **Fontes**: o plugin traz só duas, chamadas Sem serifa e Com serifa. Qualquer outra fonte é instalada no WordPress (Editor do site › Estilos › Tipografia › Fontes) e aparece na lista **Fonte** de um texto. Para o PDF usá-la, instale-a como **TrueType, OpenType ou WOFF** (a aba Enviar): as fontes do Google Fonts são WOFF2, que aparecem na página e no editor mas não no PDF (a lista diz o que o PDF usa no lugar). Um modelo que cita uma fonte que o site não tem continua funcionando, com a fonte embutida que a substitui.
- Uma **palette de comandos** (<kbd>⌘K</kbd>) pesquisa as ações do editor.
- **Atalhos** do cabeçalho, como no editor de posts (as dicas mostram): <kbd>⌘Z</kbd> desfazer, <kbd>⇧⌘Z</kbd> refazer (<kbd>Ctrl Y</kbd> no Windows e no Linux), <kbd>⌘S</kbd> salvar, <kbd>⇧⌘,</kbd> as configurações e <kbd>⌃⌥O</kbd> a Lista (<kbd>Shift Alt O</kbd> no Windows e no Linux).

O bloco **assinatura** desenha a assinatura das Configurações (uma imagem ou um SVG) ou a que o evento traz.

Um **texto** é palavras, valores (etiquetas como o nome ou a data) ou os dois: o título do evento pode ficar entre palavras.

![Um texto que mistura palavras e um valor: o título do evento entre palavras, no modo de edição.](../../../assets/screenshots/editor-text-tags.webp)

![Editando um desenho: o lugar dele na página, as dimensões, a caixa de visualização e os blocos dentro dele (os caminhos).](../../../assets/screenshots/editor-inner-blocks.webp)

Um desenho é seguro: só os caminhos preenchidos são mantidos (são blocos dentro do SVG, listados em **Conteúdo**), e a caixa de código de **Conteúdo** aceita um SVG colado.

![O grupo Conteúdo de um SVG em Colar outro SVG: a caixa aceita um SVG colado e mantém só os caminhos preenchidos.](../../../assets/screenshots/editor-svg-code.webp)

Um bloco **SVG** tem o tamanho em **Dimensões** (um lado vazio fica do tamanho do viewBox), um grupo **Caixa de visualização** (**Tamanho**, a largura e a altura do viewBox, e **Origem**, o Em linha e o Em bloco dela, desligada até o menu do grupo ligar) e um grupo **Conteúdo** com os caminhos. O menu de **Conteúdo** edita como código, baixa o arquivo SVG ou remove tudo. O diálogo Editar SVG tem os mesmos grupos.

Um **texto** com altura (Fixa ou Preencher, não Automática) tem uma **Posição do conteúdo**, a matriz 3 × 3 do bloco Capa, um botão da barra de ferramentas do texto: ela põe o texto no topo, no meio ou na base da caixa dele e à esquerda, no centro ou à direita.

O ícone de um bloco na barra de ferramentas dele abre **Transformar em**: um SVG vira assinatura (e volta, com o ícone padrão), e um texto vira data de emissão (e volta).

## Papéis

Um modelo pode ser limitado a papéis (por exemplo, só *palestrante*), para que os palestrantes tenham outro visual. Vale o primeiro modelo que se aplica, na ordem da lista; o padrão é usado para os demais.

## Levar um modelo

O editor pode **exportar** um modelo como um arquivo e **importar** um. Para levar de uma vez todos os seus modelos, eventos e certificados, use [Exportar e importar](../export-and-import/).
