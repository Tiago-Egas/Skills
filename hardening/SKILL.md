---
name: hardening
description: "Revisa e endurece a configuração de servidores, estações e equipamentos de rede. Use quando o pedido envolver segurança, patches, portas, firewall ou auditoria."
---

# hardening

## Fluxo
1. Identifique a função do ativo e a referência (CIS ou guia do fabricante, com versão).
2. Faça o inventário do estado atual sem alterar.
3. Priorize por risco e exposição.
4. Teste em um ativo piloto.
5. Preserve um acesso administrativo alternativo antes de mexer em firewall ou autenticação.

## Regras específicas
- Não cite número de item CIS de memória: sem o documento, marque `[VERIFICAR]`.
- Informe como validar que o serviço continua funcionando após cada item.
- Exceção para sistema legado exige registro formal: item, motivo, controle compensatório, aprovador, prazo e risco residual.

## Saída
Itens com estado atual, recomendação, impacto, referência, rollback e eventuais exceções formais.
