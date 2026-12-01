---
title: "Modelos para baixar"
description: "Quatro modelos de certificado prontos para baixar e importar: Básico, Meetup WordPress, WordCamp Brasil 2026 e WordPress Campus Connect, com um PDF e imagens de cada um."
translatedFrom: 809cfa3cd945e9335a928cd9af690af0cf87a56f
---

Quatro modelos feitos com o editor e exportados pelo plugin, prontos para importar. O **arquivo do modelo** (`.html`) é um arquivo de blocos (veja [Arquivos de modelo e blocos](../template-files/)): o mesmo arquivo que a **Exportação** do editor escreve. O PDF e as imagens mostram como cada um é desenhado, com os dados de prévia. A imagem aparece no melhor formato que o navegador sabe ler (AVIF, depois WebP, depois PNG).

### Basic

O que um site novo traz: um certificado limpo para qualquer evento, com o bloco de verificação.

<picture>
<source srcset="../../../../templates/certificate.basic.avif" type="image/avif">
<source srcset="../../../../templates/certificate.basic.webp" type="image/webp">
<img src="../../../../templates/certificate.basic.png" alt="O modelo de certificado Básico" width="1170" height="827" loading="lazy">
</picture>

Baixar: [arquivo do modelo (.html)](../../../../templates/certificate.basic.html) · [PDF](../../../../templates/certificate.basic.pdf) · [PNG](../../../../templates/certificate.basic.png) · [JPG](../../../../templates/certificate.basic.jpg) · [WebP](../../../../templates/certificate.basic.webp) · [AVIF](../../../../templates/certificate.basic.avif)

### Meetup WordPress

O modelo inicial do Meetup: uma faixa ao lado e os dados do evento.

<picture>
<source srcset="../../../../templates/certificate.meetup-wordpress.avif" type="image/avif">
<source srcset="../../../../templates/certificate.meetup-wordpress.webp" type="image/webp">
<img src="../../../../templates/certificate.meetup-wordpress.png" alt="O modelo de certificado Meetup WordPress" width="1170" height="827" loading="lazy">
</picture>

Baixar: [arquivo do modelo (.html)](../../../../templates/certificate.meetup-wordpress.html) · [PDF](../../../../templates/certificate.meetup-wordpress.pdf) · [PNG](../../../../templates/certificate.meetup-wordpress.png) · [JPG](../../../../templates/certificate.meetup-wordpress.jpg) · [WebP](../../../../templates/certificate.meetup-wordpress.webp) · [AVIF](../../../../templates/certificate.meetup-wordpress.avif)

### WordCamp Brasil 2026

O modelo do site wcbr26: sem bloco de verificação, com o lugar da assinatura vazio.

<picture>
<source srcset="../../../../templates/certificate.wordcamp-brasil-2026.avif" type="image/avif">
<source srcset="../../../../templates/certificate.wordcamp-brasil-2026.webp" type="image/webp">
<img src="../../../../templates/certificate.wordcamp-brasil-2026.png" alt="O modelo de certificado do WordCamp Brasil 2026" width="1170" height="827" loading="lazy">
</picture>

Baixar: [arquivo do modelo (.html)](../../../../templates/certificate.wordcamp-brasil-2026.html) · [PDF](../../../../templates/certificate.wordcamp-brasil-2026.pdf) · [PNG](../../../../templates/certificate.wordcamp-brasil-2026.png) · [JPG](../../../../templates/certificate.wordcamp-brasil-2026.jpg) · [WebP](../../../../templates/certificate.wordcamp-brasil-2026.webp) · [AVIF](../../../../templates/certificate.wordcamp-brasil-2026.avif)

### WordPress Campus Connect

Com a assinatura desenhada da coordenação.

<picture>
<source srcset="../../../../templates/certificate.wordpress-campus-connect.avif" type="image/avif">
<source srcset="../../../../templates/certificate.wordpress-campus-connect.webp" type="image/webp">
<img src="../../../../templates/certificate.wordpress-campus-connect.png" alt="O modelo de certificado do WordPress Campus Connect" width="1170" height="827" loading="lazy">
</picture>

Baixar: [arquivo do modelo (.html)](../../../../templates/certificate.wordpress-campus-connect.html) · [PDF](../../../../templates/certificate.wordpress-campus-connect.pdf) · [PNG](../../../../templates/certificate.wordpress-campus-connect.png) · [JPG](../../../../templates/certificate.wordpress-campus-connect.jpg) · [WebP](../../../../templates/certificate.wordpress-campus-connect.webp) · [AVIF](../../../../templates/certificate.wordpress-campus-connect.avif)

## Como usar um

1. Baixe o arquivo do modelo (no navegador: clique com o botão direito no link e escolha *Salvar link como*).
2. No editor de modelos, abra **Opções** e escolha **Importar…**, depois escolha o arquivo. O modelo é seu para mudar; salve-o.
3. Ou, para um assistente de IA, entregue o arquivo à habilidade `import-template` (veja [Trabalhar com agentes de IA](../for-agents/)).

## Sobre estes arquivos

- Os logotipos são desenhos (caminhos SVG) dentro do arquivo, então nada precisa ser enviado. As fontes são nomeadas no arquivo (Inter e Lora): um site que não as tem usa a mais próxima.
- Os textos estão em português nos dois últimos, com campos (`[name]`, `[event]`, `[location]`…) que o plugin preenche para cada pessoa.
- Os arquivos são feitos pelo próprio plugin (`bin/gallery.php`) e conferidos pelos testes dele: quando a exportação muda, eles são escritos de novo, e os PDFs e as imagens com eles (`node scripts/templates.mjs`). Um agente que faz cada modelo pelas habilidades, a partir do arquivo, obtém a mesma página, pixel por pixel.
