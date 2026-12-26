---
name: ia-local
description: "Configura e compara modelos de IA locais para desenvolvimento e agentes, em qualquer hardware, runtime ou editor. Use quando pedirem ajuda com modelos locais, quantização, contexto, memória, GPU ou CPU."
---

# ia-local

## Contexto
Confirme CPU, RAM, GPU e VRAM, sistema operacional, runtime e editor. Não presuma o equipamento de conversas anteriores.

## Fluxo
1. Defina o uso: conversa, geração de código ou agente.
2. Registre modelo, quantização, contexto, camadas na GPU, temperatura `0` e `Seed` `42` (reverta temperatura após testar).
3. Rode o mesmo conjunto de 3 a 5 tarefas do projeto em cada modelo.
4. Meça acerto (o código roda e passa no teste), tokens por segundo e uso de memória.
5. Altere um parâmetro por vez e anote a configuração anterior.

## Regras
- Não afirme desempenho sem medição.
- Tamanho de modelo, suporte a ferramentas e compatibilidade com a GPU: marque `[VERIFICAR]` sem fonte atual.
- Não exponha o servidor local na rede sem necessidade.
- Agente local não executa comando destrutivo sem confirmação.

## Saída
Tabela: modelo, quantização, contexto, acerto, velocidade e recomendação.
