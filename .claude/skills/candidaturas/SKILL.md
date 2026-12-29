---
name: candidaturas
description: Mostra o histórico e os totais das candidaturas e atualiza a situação delas. Use quando a pessoa perguntar onde já se inscreveu, quantas enviou, o que está pendente, ou contar o retorno de uma empresa.
argument-hint: "[empresa ou novidade]"
---

# Histórico de candidaturas

Pedido: $ARGUMENTS

Leia `dados/candidaturas.md`.

- Sem pedido específico: mostre os totais por situação, as cinco mais recentes e o que está "A confirmar".
- Com o nome de uma empresa: mostre só as vagas dela.
- Com uma novidade ("a empresa X me chamou para entrevista"): atualize a situação e confirme em uma linha.

Se o arquivo não existir, diga que ainda não há candidaturas e indique `/candidatar`.
