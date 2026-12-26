---
name: revisao-codigo
description: "Revisa código, consultas, scripts e configurações em qualquer linguagem ou stack. Use quando pedirem para revisar, melhorar, refatorar ou conferir código ou diff."
---

# revisao-codigo

## Contexto
Identifique linguagem, versões, sistema operacional e ambiente pelo pedido e pelos arquivos do projeto. Pergunte só o que faltar e mudar a resposta. Não presuma a stack de conversas anteriores.

## Fluxo
1. Siga as convenções do projeto e entenda o objetivo do código. Se não estiver claro, pergunte.
2. Revise nesta ordem: correção, segurança, dados, testes, simplicidade.
3. Para cada achado: local, impacto, evidência e correção mínima.
4. Sugira o teste que reproduz o problema.

## Verificações de sistemas de negócio (quando se aplicarem)
- Dinheiro em decimal (`HALF_UP`: 2 casas faturamento, 8 demais); transações em estoque e financeiro.
- Concorrência, idempotência e registro inexistente.
- Permissão no servidor, auditoria e consultas parametrizadas.
- Migração reversível e sem perda silenciosa de dados.

## Regras
- Classifique: crítico, importante ou opcional. Sem achado, diga isso.
- Não reescreva o que não precisa; KISS.
- Diga se o código foi executado ou só lido.
- Peça que segredos e dados pessoais sejam removidos do trecho.

## Saída
Achados por severidade e veredito: aprovar, ajustar ou refazer.
