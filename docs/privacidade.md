# Privacidade

## O que fica no seu computador

Tudo na pasta `dados`: currículos, `perfil.md` e `candidaturas.md`. O arquivo `.gitignore` impede que ela vá para o GitHub em um commit normal.

## O que sai do seu computador

- **Para o Claude:** o que o agente lê, como currículo, perfil e o conteúdo das páginas abertas. O tratamento segue as configurações de privacidade da sua conta.
- **Para os sites de vagas:** o que você aprovar no envio. Atenção: alguns sites salvam rascunhos e leem o currículo assim que ele é anexado, antes do envio final.

## O que não colocar no perfil

CPF, RG, senhas, dados bancários. Quando um formulário pedir, digite direto no site. Se a página mostrar um documento já cadastrado, o agente pode vê-lo ao ler a tela.

## Diversidade

Raça, gênero, orientação sexual e deficiência são dados sensíveis. Só entram no perfil se você quiser. Sem isso, o agente pergunta ou marca "prefiro não responder".

## Como apagar

Apague os arquivos da pasta `dados`. Para o que já foi enviado, peça a exclusão a cada empresa ou site.

## Se for publicar uma cópia

Antes do commit, rode `git status` e confirme que nada de `dados` aparece. Não use `git add -f` nessa pasta.
