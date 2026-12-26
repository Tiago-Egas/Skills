---
name: infra-scripts
description: "Cria e revisa scripts PowerShell e Bash para administração de infraestrutura. Use para automatizar tarefas repetitivas, rotinas agendadas ou ações em lote."
---

# infra-scripts

## Fluxo
1. Defina entradas, alvos, permissões e resultado esperado.
2. Simulação por padrão: `-WhatIf` no PowerShell (`SupportsShouldProcess`), `--dry-run` no Bash.
3. Valide entradas e interrompa em caso de erro.
4. Em falha parcial, aborte a execução, execute rollback total do que foi alterado e aponte exatamente onde ocorreu o erro.
5. Registre log com data, alvo e resultado; teste em um único alvo antes do lote.

## Regras específicas
- Prefira quarentena a exclusão; recuse alvo vazio ou raiz.
- Registre o resultado real após a ação; destino já existente é falha, nunca sucesso.
- Teste simulação, execução e entrada inválida; informe o que não foi executado.

## Saída
Script, como simular, como executar e como desfazer.
