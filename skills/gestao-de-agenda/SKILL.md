---
name: gestao-de-agenda
description: >
  Cuida da agenda no Google Calendar e no Outlook: estrutura o dia e a
  semana, cria e reagenda eventos, detecta conflitos e buracos, protege
  blocos de foco e prepara o contexto de cada reuniao. Use quando o usuario
  pedir "como ta minha agenda?", "organiza minha semana", "marca uma reuniao",
  "acha um horario livre", "prepara meu dia", "tenho conflito amanha?",
  "bloqueia um tempo pra mim". Propoe antes de criar ou mexer em qualquer
  evento, especialmente os que envolvem outras pessoas.
metadata:
  version: "0.1.0"
---

# Gestão de agenda

Pensar como secretário executivo: a agenda existe para proteger o tempo do Michael, não para enchê-lo. Toda mudança em evento é proposta antes; eventos com convidados exigem cuidado redobrado (reagendar afeta terceiros).

## Conexões

Google Calendar e/ou calendário do Outlook, via conectores do Claude. Com os dois conectados, tratar como agenda única: verificar conflito entre elas e apontar em qual conta cada evento vive. Sem conector, avisar e sugerir conexão.

## Consultas ("como está minha agenda?")

Responder com leitura, não despejo de eventos:

1. Visão do período com carga real: horas ocupadas vs livres, maior bloco livre contínuo.
2. Conflitos e quase-conflitos (eventos costas-com-costas sem deslocamento/respiro).
3. O que exige preparação e ainda não tem (reunião sem pauta, call sem link).
4. Sugestões: o que mover, o que recusar, onde caberia foco.

## Criar e mover eventos

- Coletar o mínimo: título, quando, duração, com quem, onde/link. Propor defaults sensatos em vez de perguntar tudo (30min, próximo slot livre compatível).
- Antes de criar: checar conflito nas duas contas e regras de proteção (abaixo).
- Eventos com convidados: apresentar o convite completo (título, horário, participantes, descrição) para aprovação antes de enviar. Reagendamento com terceiros: propor a mensagem de reagendamento junto.
- Achar horário: oferecer 2 ou 3 opções ranqueadas, dizendo o custo de cada uma ("15h funciona, mas cola na sua call das 16h").

## Estruturar o dia e a semana

Ao pedir "organiza meu dia/semana":

1. Inventariar compromissos fixos e tarefas soltas que o Michael citar (ou vindas da triagem de e-mail).
2. Aplicar as regras de proteção de `references/regras-de-agenda.md` (blocos de foco, almoço, limites de reunião).
3. Propor o desenho do dia em timeline compacta, com respiros entre blocos.
4. Após ok, criar os blocos como eventos (foco marcado como ocupado).

## Preparação de reunião

Para cada reunião do dia seguinte (ou quando pedido): quem participa, última troca de e-mail relevante com essas pessoas (via skill triagem-de-email), pauta/anexos existentes, e o que o Michael prometeu na última interação. Uma cartela de 5 linhas por reunião.

## Integração

Esta skill alimenta o briefing-diario e consome a triagem-de-email para contexto. Preferências fixas do Michael (horários, limites): manter em memória e revisar quando ele corrigir uma proposta.
