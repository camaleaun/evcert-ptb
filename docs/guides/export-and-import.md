---
title: "Exportar e importar"
description: "Leve ou guarde modelos, eventos, participantes, certificados e configurações."
translatedFrom: 809cfa3cd945e9335a928cd9af690af0cf87a56f
---

No **Standalone**, os botões **Exportar** e **Importar** ficam ao lado do título das telas Certificados, Eventos, Modelos, Participantes e Configurações. Cada um abre a tela dele com aquela parte marcada.

> Com o **GatherPress** ou o **CampTix** ativo, a exportação e a importação de listas ficam **desativadas** (os eventos e as pessoas pertencem a eles). Um modelo ainda pode ser exportado e importado pelo editor de modelos: [Arquivos de modelo e blocos](../template-files/).

![Exportar para um arquivo.](../../../assets/screenshots/export.webp)

## Exportar

Marque o que incluir e escolha o formato:

- **JSON**: tudo o que você marcar, para levar a outro site ou guardar.
- **CSV**: uma tabela (eventos, participantes ou certificados) para uma planilha.

### Fontes e imagens dos modelos

Quando um modelo usa uma fonte instalada no WordPress (Inter, uma fonte da marca) ou uma imagem escolhida na Biblioteca de mídia, aparece uma caixa **Incluir as fontes e imagens que os modelos usam**, **marcada** (a tela lista o que encontrou). Então o arquivo é um **ZIP** com o JSON e as pastas `fonts` e `images`, e os modelos chegam com o que precisam. Sem ela, o arquivo é o mesmo JSON de sempre, e um modelo cuja fonte falta no outro site usa a fonte embutida que a substitui. A caixa precisa da extensão ZipArchive do PHP. Confira se as licenças das fontes permitem compartilhá-las.

Participantes e certificados vêm com os eventos a que pertencem. Com as configurações, o arquivo também leva a **chave secreta** que confere os números de documento: **mantenha o arquivo privado**.

## Importar

Um assistente em quatro etapas: **envie o arquivo**, **revise** o que ele tem (em um CSV, **ligue as colunas** aos campos), **importe** com uma barra de progresso e **pronto**, com as contagens e um registro.

- Um certificado é encontrado pelo **código** e **nunca é sobrescrito**; um código que já está aqui com outro conteúdo é informado.
- Importar o mesmo arquivo duas vezes não muda nada.
- "Atualizar os existentes" reescreve modelos, eventos e participantes que já estão aqui.
- Um CSV pode trazer eventos ou participantes. Os certificados viajam só no arquivo JSON.
- Um **ZIP** (o feito com as fontes e imagens) é importado como o JSON. A revisão tem uma caixa **Instalar as fontes e imagens dos modelos**, marcada: as fontes vão para a **Biblioteca de Fontes** e as imagens para a **Biblioteca de Mídia**, e os modelos importados apontam para elas. Uma fonte ou imagem que já está aqui não é criada de novo. Instalar fontes exige a permissão de editar o tema, e imagens a de enviar arquivos; sem elas, os modelos entram e as fontes e imagens ficam de fora, com um aviso. Só são aceitas as fontes (`ttf`, `otf`, `woff`, `woff2`) e as imagens (`png`, `jpg`, `gif`, `webp`) que o arquivo lista, cada uma conferida (tamanho, SHA-256 e tipo de arquivo); um SVG nunca é aceito.

Tudo em um arquivo é limpo de novo na entrada; o arquivo nunca é considerado confiável.

## Imagens

Os logotipos e as imagens de assinatura são arquivos da Biblioteca de mídia. Uma exportação que os inclui é um ZIP: cada imagem é um arquivo em `images/` e o
JSON só se refere a ela (`picture:<sha256>`), então nada é guardado como texto dentro dos dados. Na importação, cada arquivo vira um anexo (o mesmo
arquivo duas vezes é um anexo só) e os eventos, certificados e a assinatura o usam. Uma exportação JSON simples deixa esses lugares vazios, e um arquivo feito por uma
versão antiga, com as imagens dentro do JSON, não traz imagens: converta-o antes com `bin/move-pictures-to-media.php json old.json new.zip`.
Excluir ou substituir um anexo na Biblioteca de mídia muda os certificados que o usam.
