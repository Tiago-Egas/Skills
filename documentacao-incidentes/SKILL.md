---
name: documentacao-incidentes
description: "Escreve runbooks, relatórios de incidente e pós-mortem. Use quando pedirem para documentar uma falha, um procedimento ou o histórico de um problema."
---

# documentacao-incidentes

## Fluxo
1. Separe fatos confirmados de hipóteses.
2. Classifique a severidade (`P0–P3`).
3. Monte a linha do tempo com data e hora.
4. Registre impacto, causa e correção.
5. Defina ações com responsável e prazo, em linguagem sem culpar pessoas.

## Regras específicas
- Dado não fornecido fica como 'não informado'; nunca complete horários ou causas.
- Remova nomes, IPs e segredos antes de compartilhar.
- Público-alvo padrão: ambos (resumo executivo para gestão; linha do tempo, causa raiz e evidências para técnico).

## Saída
Relatório: severidade, resumo executivo, impacto, linha do tempo, causa raiz e ações. Runbook: quando usar, passos, validação e escalonamento.
