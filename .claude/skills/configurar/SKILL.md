---
name: configurar
description: Monta ou atualiza o perfil de candidatura a partir do currículo e de poucas perguntas. Use na primeira vez, quando dados/perfil.md não existir, ou quando a pessoa quiser mudar respostas, pretensão ou currículo.
argument-hint: "[caminho do currículo]"
---

# Configurar o perfil

Caminho informado, se houver: $ARGUMENTS

1. **Ache o currículo.** Use o caminho informado ou procure PDF e DOCX em `dados/`. Se o arquivo estiver em outra pasta, copie para `dados/`: o envio aos sites só funciona com arquivos daqui. Se não achar, peça para a pessoa colocar o arquivo em `dados/` e pare.
2. **Leia o currículo** e copie `modelos/perfil.md` para `dados/perfil.md`, preenchendo o que ele informa. Se o perfil já existir, atualize só o que mudou. Se não conseguir ler um DOCX, peça a versão em PDF.
3. **Pergunte só o que falta**, em um único bloco curto:
   - modelo de trabalho, regiões e se aceita mudar de cidade
   - pretensão CLT e PJ, e o que responder quando a vaga já informa a faixa
   - disponibilidade para começar
   - datas ou dados do currículo que estejam incompletos ou contraditórios
   - se quer salvar respostas de diversidade (opcional)
4. **Crie `dados/candidaturas.md`** a partir de `modelos/candidaturas.md`, se ainda não existir.
5. **Mostre um resumo** do perfil e peça para conferir as datas, que é onde os formulários mais travam.
6. **Verifique o navegador**: confira se as ferramentas do Claude no Chrome estão disponíveis. Se não estiverem, indique `docs/problemas-comuns.md`.

Termine dizendo: "Pronto! Agora é só mandar `/candidatar` com o link da vaga."

Não peça nem grave CPF, RG, senhas ou dados bancários.
