---
title: "Documentos de identificação"
description: "Peça o CPF (Brasil) ou um passaporte na página de declaração, guardado como uma senha."
translatedFrom: 6db40a8a0fb74ab9d9954cfa9327821899855aa1
---

Na [página de declaração](../declaration-page/) você pode pedir ao participante um **documento de identificação**. É um costume de alguns países, como o **CPF do Brasil**, e fica desativado até você escolher um país em **Configurações**, em **Recursos**.

- **País:** escolha o país cujo documento você pede (Brasil: o CPF, com os dígitos verificadores), ou nenhum.
- **Não é desse país:** você pode deixar os participantes dizerem isso; eles informam então um passaporte, ou nada.
- **Outros países:** os documentos deles estão no código, mas desativados; quem desenvolve os ativa com o filtro `evcert_more_document_countries`.

## Privacidade

O documento é guardado **como uma senha**: o site guarda só um modo de conferir um número, nunca o número em si. O certificado pode mostrar que o documento foi conferido sem mostrá-lo.
