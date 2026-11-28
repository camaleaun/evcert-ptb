# Events Certificates: tradução para o português do Brasil

Tradução do site de [camaleaun/events-certificates](https://github.com/camaleaun/events-certificates). O texto em português nunca fica no repositório do plugin: o site baixa este repositório na hora de gerar.

- `strings.json`: as páginas do site (funcionalidades e cenários), pelas mesmas chaves do inglês. Lista de itens mistura por posição, mas aqui tudo é por chave.
- `docs/`: as páginas da documentação, nos mesmos caminhos do inglês, com `translatedFrom: <commit>` no cabeçalho.
- `assets/screenshots/`: capturas com a interface em português (feitas por `npm run screenshots -- --locale br=<este repositório>`).
- `GLOSSARIO.md`: os termos; segue o glossário da comunidade WordPress Brasil.

Branches: **`trunk`** traduz a próxima versão; **`site`** é a tradução da versão lançada, a que o site publica. Um push em `site` reconstrói o site (`notify.yml`, com o segredo `DISPATCH_TOKEN`).

Para ver localmente, no plugin: `cd site && npm run translations -- --local br=<caminho deste repositório>`.
