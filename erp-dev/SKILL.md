---
name: erp-dev
description: "Cria e evolui módulos de ERP (cadastros, estoque, vendas, compras, financeiro, fiscal). Use sempre que o pedido envolver ERP, regra de negócio empresarial, pedidos, estoque ou contas a pagar/receber."
---

# erp-dev

## Contexto do projeto (preencher)
Stack: <...> | Banco: <...> | Multiempresa: <sim/não> | Testes: <comando>
Se faltar um item necessário, pergunte. Não invente.

## Fluxo
1. Descreva a regra de negócio e os critérios de aceite.
2. Modele entidades e estados (ex.: pedido aberto > faturado > cancelado).
3. Gere migração reversível (`up` e `down`).
4. Implemente nesta ordem: domínio, API, interface.
5. Teste cálculos, permissões e concorrência.

## Regras
- Fuso horário padrão: Brasília (`America/Sao_Paulo`); em persistência/auditoria, prefira UTC com conversão explícita na borda.
- Dinheiro em decimal (`HALF_UP`), nunca `float`: 2 casas para faturamento; 8 casas decimais nas demais situações (cálculos intermediários, taxas e custos unitários).
- Estoque e financeiro: transação única; corrigir por estorno, sem apagar histórico.
- Auditoria (quem, quando, antes/depois) e permissão por perfil.
- Regra fiscal sem fonte oficial: marque `[VERIFICAR]`.
- Estorno: confirme que o original existe e permita apenas um; sem registro inserido, não altere saldo.
- Se o `down` da migração apagar dados, avise e exija backup.

## Pronto quando
Testes passam, rollback foi testado e os critérios de aceite foram atendidos.
