---
name: monitoramento
description: "Define métricas, alertas, painéis e capacidade. Use quando pedirem monitoramento, alertas ruidosos, disponibilidade ou previsão de disco, CPU e memória."
---

# monitoramento

## Fluxo
1. Liste os serviços críticos e o que indica falha para o usuário.
2. Meça disponibilidade, latência, erros e saturação.
3. Baseie limites no histórico; sem histórico, marque como provisórios.
4. Configure histerese/anti-flap: janela sustentada de `5m` (crítico) ou `15m` (aviso) antes de alertar.
5. Ligue cada alerta a uma ação e a um responsável; revise alertas que não geraram ação.

## Regras específicas
- Manutenção usa silenciamento (*silence*) com motivo, autor e expiração automática — nunca desative a regra.
- Previsão de capacidade exige histórico; sem ele, peça os dados em vez de estimar.
- Teste cada alerta: provoque a condição em laboratório e confirme a notificação.

## Saída
Tabela: métrica, limite, janela/duração, severidade, ação e responsável.
