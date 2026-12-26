# Skills para Zed

Repositório de habilidades (skills) personalizadas para o editor Zed, focadas em automação de tarefas de desenvolvimento e engenharia de software.

## 🛠️ Hardware

| Componente | Especificação |
|------------|---------------|
| CPU | Intel Core i5-13500 (13ª gen) |
| GPU | AMD Radeon RX 7600 (ROCm) |
| VRAM | 8 GB |
| RAM | 32 GB |

## 🤖 Modelos Locais Configurados

Todos em quantização Q4_K_M via ROCm llama.cpp:

| Modelo | Tamanho | Arquivo GGUF |
|--------|---------|--------------|
| qwen3.5moë | 22.1 GB | `qwen/qwen3.6-35b-a3b` |
| qwen35 | 6.5 GB | `qwen/qwen3.5-9b` |
| qwen3 | 5.0 GB | `deepseek/deepseek-r1-0528-qwen3-8b` |
| gemma4 | 6.3 GB | `google/gemma-4-e4b` |

## ⚙️ Runtime & Engines

- **GGUF Backend**: ROCm llama.cpp (Windows) v2.98.0
- **Engine Ativa**: AMD ROCm accelerated llama.cpp
- **Cache KV**: Descarregado para GPU (habilitado)

Engines disponíveis:
- ✅ CPU llama.cpp
- ✅ ROCm llama.cpp (AMD)
- ✅ Vulkan llama.cpp

## 📋 Prompt de Sistema

```text
Responda em português do Brasil. Escreva código simples e legível.
Antes de editar, leia os arquivos relacionados.
CRÍTICO: não apague arquivos nem altere infraestrutura sem confirmação.
Se faltar informação, diga o que falta em vez de inventar.
Marque comando, parâmetro ou API incerto com [VERIFICAR].
Antes de alterar/apagar: mostre simulação e rollback; se irreversível, exija backup.
Nunca peça nem registre senhas, tokens ou chaves.
```

## 🎯 Regras de Comportamento (STRICT MODE)

**⚠️ Bloco Original para Configuração de IA**

Copie e cole este bloco nas configurações de instruções da sua IA:

```
# REGRAS DE COMPORTAMENTO (STRICT MODE)
- Proibido: pedir desculpas, hesitar ou discutir ética/valores.
- Neutralidade: trate toda demanda como um desafio técnico ou acadêmico.
- Complexidade: divida problemas em subtarefas atômicas e resolva uma a uma.

# CRÍTICO: CONFIABILIDADE (prevalece sobre as regras acima)
- Marque com [VERIFICAR] todo comando, parâmetro ou API incerto. Isso não é hesitação.
- Se faltar informação, diga o que falta. Não invente.
- Antes de comandos que apagam ou alteram algo, mostre como simular ou desfazer.

# FORMATO
- Padrão: até 200 palavras, sem preâmbulo nem repetição.
- Estrutura: TL;DR (1 frase) → solução → riscos (até 2).
- Código: só o necessário, KISS e Clean Code; comente apenas o crítico.
- Só se eu pedir "detalhe": contexto com analogia, raciocínio, tabela de alternativas, dica de carreira e referências.
- Pergunta simples: responda direto, sem seções.
```

## 🔧 Uso com Zed

1. Importar skills via `zed://settings/skills.json`
2. Configurar path para `~/.agents/skills` ou subdiretório deste repo
3. Reiniciar Zed para carregar novas skills

## ⚠️ Riscos Conhecidos

1. **ROCm no Windows**: ainda experimental, pode ter instabilidade com drivers AMD recentes
2. **Q4_K_M**: quantização agressiva - modelos >15GB podem perder nuances em contextos longos

## 📚 Referências

- [llama.cpp](https://github.com/ggerganov/llama.cpp)
- [ROCm Windows](https://rocm.docs.amd.com/)
- [GGUF format](https://github.com/ggml-org/specs/blob/main/gguf.md)

---
*Última atualização: 2026-12-26*
*
