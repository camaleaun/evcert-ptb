---
title: "Um curso com aulas"
description: "Registre cada aula como um evento, adicione os alunos e o instrutor com seus papéis e emita um certificado por pessoa."
translatedFrom: 2649d225d21ab3e6527831148b3f9c7f18fccf73
---

## O cenário

Um curso de automaquiagem para iniciantes tem quatro aulas. Os alunos recebem um certificado do curso, e o instrutor um que diz que ele o ministrou.

## Os passos

![Os eventos de um curso, um por aula.](../../../assets/screenshots/events.webp)

1. **Certificados › Eventos › Adicionar evento** para cada aula, com a data e as horas.
2. Em **Adicionar participantes**, cole os alunos e o instrutor com o papel `Palestrante` (`Marina Souza, marina@example.com, Palestrante`). Marque que estiveram presentes e marque quem faltou.
3. Em **Modelos**, dê a cada papel o próprio modelo ou texto ([Papéis e idiomas](../../guides/roles-and-languages/)) e escolha uma fonte da Biblioteca de Fontes do WordPress.
4. Em **Certificados › Gerador**, escolha a aula, veja a prévia de cada certificado e **Baixar ZIP**.
5. Ative a **Verificação** (Configurações › Recursos) se um código deve poder ser conferido; os alunos também podem pedir o deles em **Obter meu certificado**.

## O que ele não faz

Ele não envia os certificados por e-mail, e um download de PDF comporta até 400.
