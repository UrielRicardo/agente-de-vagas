# Como personalizar

## Mudar suas respostas
Fale com o agente ("minha pretensão PJ agora é 12 mil") ou edite `dados/perfil.md`.

Em "Outras", dentro de "Respostas padrão", cabe qualquer resposta que você repete sempre:

```
- Outras:
  - Último pacote de remuneração: salário fixo, vale-refeição e plano de saúde
  - Pode viajar a trabalho: sim, até uma vez por mês
```

## Mudar o comportamento

| Quero mudar | Arquivo |
|---|---|
| Regras gerais | `CLAUDE.md` |
| Perguntas da configuração | `.claude/skills/configurar/SKILL.md` |
| Etapas da candidatura | `.claude/skills/candidatar/SKILL.md` |
| Dicas de cada site | `.claude/skills/candidatar/sites.md` |

São textos comuns, sem código. Recomendamos manter a aprovação antes do envio: o que é enviado quase nunca pode ser corrigido.
