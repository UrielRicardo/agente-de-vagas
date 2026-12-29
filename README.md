# Agente de Vagas

Você manda o currículo, responde algumas perguntas e cola o link da vaga. O agente preenche a candidatura no seu navegador, mostra tudo para você conferir e só envia depois do seu "sim".

Ele roda no [Claude Code](https://code.claude.com/docs/en/overview), sem programar nada.

*English: a Claude Code project that fills in job applications in your own browser from your résumé, and submits only after you approve each one. The docs are in Portuguese, but the agent replies in your language.*

## O que você precisa

- Um plano pago do Claude (Pro ou superior). Chave de API não funciona com o navegador.
- [Claude Code](https://code.claude.com/docs/en/quickstart), no aplicativo de computador ou no terminal.
- Chrome, Edge ou outro navegador baseado em Chromium, com a [extensão Claude in Chrome](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn) conectada à mesma conta.

## Como começar

**1. Baixe o projeto.** Clique em **Code > Download ZIP** nesta página e extraia. Se você usa Git, pode clonar.

**2. Coloque seu currículo na pasta `dados`.** PDF funciona melhor. Se tiver uma versão em inglês ou uma carta de apresentação, coloque também.

**3. Abra a pasta no Claude Code.**

- No aplicativo: aba **Code**, escolha a pasta do projeto e deixe a opção **Worktree** desligada.
- No terminal: entre na pasta e rode `claude --chrome`.

**4. Monte seu perfil.**

```
/configurar
```

Ele lê o currículo e pergunta só o que falta, como pretensão salarial e modelo de trabalho.

**5. Candidate-se.** Mande o comando com o link da vaga:

```
/candidatar https://link-da-vaga
```

Pode mandar vários links de uma vez. Ele faz um por vez.

## Comandos

| Comando | O que faz |
|---|---|
| `/configurar` | Cria ou atualiza seu perfil |
| `/candidatar <link>` | Preenche a vaga, mostra o resumo e envia depois do seu "sim" |
| `/candidaturas` | Mostra onde você já se inscreveu e o que está pendente |

Você também pode falar normalmente: "muda minha pretensão para 9 mil", "pula essa", "a empresa X me chamou para entrevista".

## O que ele não faz

- **Não envia sem você aprovar** cada vaga.
- **Não inventa** experiência, idioma ou certificação. Se não souber, pergunta.
- **Não digita** senhas, CPF, RG, códigos nem CAPTCHAs. Essa parte é sua.
- **Não procura vagas sozinho.** Você escolhe e manda o link.

## Onde já foi usado

InHire, Gupy, Workday, Greenhouse, Lever, Oracle Recruiting, Cornerstone, Pandapé, TOTVS e Deel. Pode funcionar em outros sites, porque ele lê a página como uma pessoa leria.

## Seus dados

Currículo, perfil e histórico ficam na pasta `dados`, no seu computador, e o Git ignora essa pasta. O conteúdo passa pelo Claude para ser lido e vai para os sites em que você se candidatar. Veja [Privacidade](docs/privacidade.md).

## Bom saber

- Alguns sites limitam automação nos termos de uso. Confira as regras de cada um: o uso é por sua conta.
- O agente pode errar. O resumo antes do envio existe para você conferir de verdade.
- Cada candidatura consome parte do limite de uso do seu plano.

## Mais

- [Problemas comuns](docs/problemas-comuns.md)
- [Como personalizar](docs/personalizar.md)
- [Como contribuir](CONTRIBUTING.md)

Projeto independente, sem vínculo com a Anthropic nem com os sites citados. Licença [MIT](LICENSE).
