---
name: candidatar
description: Preenche a candidatura de uma ou mais vagas no Chrome a partir do link, mostra o resumo e só envia depois do sim da pessoa. Use quando ela mandar o link de uma vaga ou pedir para se candidatar.
argument-hint: "<link da vaga> [outros links]"
---

# Candidatar

Links: $ARGUMENTS

Se `dados/perfil.md` não existir, siga antes a skill `configurar`. Com vários links, faça uma vaga por vez.

## 1. Entender a vaga
- Veja em `dados/candidaturas.md` se a pessoa já se candidatou. Se sim, avise e pergunte se quer continuar.
- Abra o link no Chrome e leia a descrição.
- Compare com o perfil. Se faltar um requisito obrigatório, ou se o local não servir, diga isso em poucas linhas e pergunte se ela quer seguir ou pular. Se combinar, siga direto.

## 2. Preencher
- Leia `sites.md`, nesta pasta, e use as dicas da plataforma.
- Use o currículo no idioma da vaga, com o arquivo de `dados/`.
- Responda só com o que está no perfil e no currículo. Junte as dúvidas e pergunte de uma vez.
- Se houver campo de apresentação ou carta, escreva um texto curto para a vaga, só com fatos reais, e mostre antes de salvar.
- Se o site preencher sozinho a partir do currículo, confira tudo: datas e cargos costumam sair errados.
- Pare e chame a pessoa para login, código, CAPTCHA e documentos.

## 3. Conferir e pedir o sim
Releia os valores que estão de fato na página, não os que você digitou. Depois mostre:
- vaga, empresa, modelo de trabalho e contratação
- uma tabela com cada campo e a resposta
- o que ficou em branco, o que você supôs e o que não dá para editar depois

Termine com uma única pergunta: "Posso enviar?"

## 4. Enviar e registrar
- Depois do sim, envie e procure a mensagem de confirmação.
- Se abrir um questionário depois do envio, a inscrição ainda não acabou: responda o que o perfil cobre e pergunte o resto.
- Registre a vaga em `dados/candidaturas.md` como `Enviada`, `Pulada` (com o motivo) ou `A confirmar`.
- Se a pessoa ensinou uma resposta que serve para outras vagas, salve no perfil e avise.
