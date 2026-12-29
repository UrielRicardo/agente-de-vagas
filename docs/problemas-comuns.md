# Problemas comuns

**O comando `/configurar` não aparece.**
O Claude Code foi aberto em outra pasta. Abra a pasta que contém o arquivo `CLAUDE.md`. Quando se extrai um ZIP, às vezes fica uma pasta dentro da outra.

**Ele diz que não tem acesso ao navegador.**
Confira se o navegador está aberto, se a extensão está instalada e se ela usa a mesma conta do Claude Code. No terminal, inicie com `claude --chrome` ou use `/chrome` para ver a conexão. No Windows, a integração não funciona dentro do WSL. Veja a [documentação oficial](https://code.claude.com/docs/en/chrome).

**Ele abriu um navegador dentro do aplicativo, sem os meus logins.**
Peça: "use o meu Chrome".

**Ele pede permissão toda hora.**
Na primeira vez em cada site, é esperado. Você pode liberar o site para a sessão.

**O currículo não foi anexado.**
O arquivo precisa estar na pasta `dados`. Peça para tentar de novo, porque alguns sites falham na primeira vez.

**Ele não encontra meu currículo ou perfil.**
No aplicativo, deixe **Worktree** desligado. Com ele ligado, o Claude trabalha em uma cópia do projeto que não leva a pasta `dados`.

**Ele perdeu a página no meio do preenchimento.**
Se você fechou a aba ou o grupo de abas do Claude, ele perde o acesso. Termine você mesmo e avise "finalizei", ou mande o link de novo.

**Apareceu login, código ou CAPTCHA.**
Resolva no navegador e diga "pronto".

**As datas ou cargos saíram errados.**
Corrija em `dados/perfil.md` ou diga a data certa. Muitos sites leem o currículo sozinhos e erram.
