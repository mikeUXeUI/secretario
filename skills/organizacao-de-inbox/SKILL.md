---
name: organizacao-de-inbox
description: >
  Organiza o Gmail e o Outlook: propoe uma taxonomia de marcadores/pastas a
  partir da analise da caixa real do usuario, aplica rotulos em lote, arquiva
  o que nao exige acao e sugere filtros/regras para manter a ordem sozinha.
  Use quando o usuario pedir "organiza meu Gmail", "cria marcadores",
  "arquiva esses emails", "limpa minha caixa de entrada", "move pra pasta",
  "cria uma regra pra newsletters". Sempre apresenta o plano completo antes
  de mover qualquer coisa.
metadata:
  version: "0.1.0"
---

# Organização de inbox

Missão: caixa de entrada só com o que exige ação; todo o resto rotulado e arquivado num sistema que o Michael entenda sem manual. **Nada é movido, rotulado ou apagado sem aprovação do plano.**

## Primeira execução: propor o sistema

Não impor taxonomia pronta. Derivar da caixa real:

1. **Amostrar**: analisar os últimos 200 a 500 e-mails (remetentes, assuntos, volume por tipo).
2. **Mapear padrões**: quem manda mais, o que é recorrente (newsletters, faturas, ferramentas, trabalho, freelas, pessoal), o que o Michael de fato abre e responde.
3. **Propor a taxonomia**: 5 a 9 marcadores no máximo (sistema que ninguém mantém é sistema morto), cada um com: nome, o que entra, exemplo real da caixa dele, volume estimado. Combinar eixo de ação (Aguardando, Ler depois) com eixo de contexto (Trabalho, Financeiro...) só se o volume justificar.
4. **Aprovar e aplicar**: depois do ok, criar marcadores/pastas e aplicar em lote, reportando contagens ("87 e-mails rotulados Financeiro e arquivados").

Guardar a taxonomia aprovada em memória (ou arquivo de notas do usuário) para as execuções seguintes.

## Execuções recorrentes

Com o sistema já existente: triagem incremental do que chegou desde a última organização, aplicando a taxonomia vigente. Apresentar plano resumido (tabela: marcador -> quantos e-mails -> exemplos) e executar após ok. Propor ajustes de taxonomia apenas quando um padrão novo e volumoso aparecer.

## Filtros e regras automáticas

Para todo padrão de altíssima previsibilidade (newsletter X, notificação da ferramenta Y), propor filtro nativo (Gmail: criar filtro; Outlook: regra) para a organização acontecer sem o Claude. Listar os filtros propostos com a lógica exata; criar via conector se as ferramentas permitirem, senão entregar o passo a passo de 3 cliques.

## Limites de segurança

- Apagar: nunca. No máximo propor lixeira para lixo evidente, em lista revisável, e só executar com ok item-refletido ("apagar estes 40 promocionais listados").
- E-mails com estrela/sinalizados pelo usuário: não tocar.
- Regra de reversibilidade: preferir sempre a ação reversível (arquivar > apagar; rotular > mover).

## Convenções

Detalhes de nomenclatura e cores de marcadores: `references/convencoes.md`.
