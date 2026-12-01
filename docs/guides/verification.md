---
title: "Verificação"
description: "Códigos, QR codes e a página de conferência."
translatedFrom: 6db40a8a0fb74ab9d9954cfa9327821899855aa1
---

Quando a **Verificação** está ativa (Configurações › Recursos), cada certificado leva um **código**, como `2611-ABCD-EFGH-JKLM`, e um QR code. Qualquer pessoa pode digitar o código na página de conferência, ou ler o QR, e vê se ele está registrado.

![A tela Certificados: emitidos, substituídos e a Lixeira.](../../../assets/screenshots/certificates.webp)

## O que a conferência diz

- **Certificado registrado**: o código existe. Diz *registrado*, não *autêntico*: compare uma cópia impressa com a página.
- **Substituído por um certificado corrigido**: o código antigo leva ao novo.
- **Revogado**: com o motivo que você deu.
- Um certificado na **Lixeira** está fora do registro: o código dele responde como se não existisse.

## Corrigir e revogar

**Corrigir e reemitir** cria um novo certificado e marca o antigo como substituído, então nunca há dois válidos para a mesma pessoa e o mesmo papel. **Revogar** é definitivo e continua dizendo isso. Mover um certificado para a **Lixeira** serve para desfazer um engano: ele pode ser restaurado, a menos que um mais novo e válido tenha sido emitido nesse meio-tempo.

## Sem verificação

Com a Verificação desativada, os certificados não levam código nem QR e não podem ser conferidos; a lista não tem a coluna Código nem Revogar.
