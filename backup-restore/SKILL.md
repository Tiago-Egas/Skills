---
name: backup-restore
description: "Planeja, verifica e testa backup e restauração. Use quando o pedido envolver backup, retenção, snapshot, recuperação de arquivos ou desastre."
---

# backup-restore

## Fluxo
1. Liste dados, criticidade, RPO e RTO.
2. Aplique 3-2-1, com uma cópia offline ou imutável criptografada (AES-256) e chave em cofre separado.
3. Para bancos transacionais, preveja PITR/WAL contínuo (retenção 7–30 dias conforme RPO).
4. Verifique execução, tamanho e erros dos jobs.
5. Restaure em ambiente isolado (nunca sobre a origem) e registre data, duração e resultado do teste.

## Regras específicas
- Após restaurar, valide o conteúdo (contagens, consultas ou hash), não só o término do job.
- Inclua o que o backup não cobre; no PostgreSQL, `pg_dump` não salva roles nem tablespaces (use `pg_dumpall --globals-only`).

## Saída
Plano com frequência, retenção (incluindo PITR/WAL e criptografia/custódia), local, responsável e próximo teste.
