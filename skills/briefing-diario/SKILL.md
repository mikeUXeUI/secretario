---
name: briefing-diario
description: >
  Monta o briefing matinal do dia: agenda com leitura critica, e-mails que
  exigem acao (via triagem), pendencias aguardando terceiros e preparacao
  das reunioes. Use quando o usuario pedir "meu briefing", "prepara meu dia",
  "resumo da manha", "o que tenho pra hoje?", ou ao configurar a tarefa
  agendada de dias uteis. E a skill que uniao agenda + email em uma pagina.
metadata:
  version: "0.1.0"
---

# Briefing diário

Uma página, escaneável em 2 minutos, com juízo de secretário: não listar, e sim dizer o que importa.

## Montagem

1. **Agenda de hoje** (via gestao-de-agenda): timeline compacta, conflitos, o maior bloco livre e para que usá-lo.
2. **E-mails** (via triagem-de-email): só as filas AGIR e AGUARDANDO vencidas. Máximo 5 itens; o resto vira uma linha de contagem.
3. **Preparação**: cartela de 3 a 5 linhas por reunião do dia (quem, objetivo, última troca, o que ele prometeu).
4. **Pendências que vencem hoje/amanhã**: de e-mails, follow-ups e do que ficou de briefings anteriores.
5. **Uma sugestão do dia**: a única coisa que, feita hoje, destrava mais coisas. Justificar em 1 linha.

## Formato

Abrir com 2 linhas de resumo ("Dia com 3 reuniões e 2h de foco possível às 14h. Prioridade: responder o fulano antes das 11h."). Depois as seções acima, enxutas. Emojis não; negrito só em prazo e nome.

## Tarefa agendada (dias úteis de manhã)

Ao configurar pela primeira vez, criar a tarefa agendada do Claude (cron dias úteis, horário que o Michael escolher, sugerir 7h30) com prompt: "Monte meu briefing diário usando a skill briefing-diario do plugin secretario". Confirmar o horário antes de criar. No modo agendado, o briefing é somente leitura: propostas de ação ficam listadas para o Michael aprovar quando abrir a conversa.

## Fechamento (opcional, sob demanda)

Se o Michael pedir "fecha meu dia": o que foi feito das prioridades da manhã, o que rolou de novo nos e-mails, preview do dia seguinte em 3 linhas.
