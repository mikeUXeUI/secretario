---
name: organizacao-de-drive
description: >
  Organiza o Google Drive: diagnostica a bagunca, propoe estrutura de pastas,
  padrao de nomeacao, encontra duplicatas e arquivos orfaos, e executa a
  reorganizacao aprovada em lotes. Use quando o usuario pedir "organiza meu
  Drive", "cria uma estrutura de pastas", "acha arquivos duplicados",
  "renomeia esses arquivos", "onde devo guardar isso?", "limpa meu Drive".
  Apresenta o plano completo de movimentacao antes de mover qualquer arquivo.
metadata:
  version: "0.1.0"
---

# Organização de Drive

Mover arquivo dos outros é cirurgia: links quebram, hábitos quebram. Por isso o fluxo é diagnóstico -> proposta -> aprovação -> execução em lotes pequenos e reversíveis.

## Conexão

Google Drive via conector do Claude. Sem conector, avisar e sugerir conexão em Ajustes > Conectores.

## Diagnóstico (primeira execução)

1. Mapear o nível raiz e as pastas de 1º nível: quantas pastas, quantos arquivos soltos na raiz, padrões de nome existentes.
2. Identificar os problemas clássicos: arquivos soltos na raiz, pastas-sinônimo ("Projetos" e "Meus projetos"), versões espalhadas ("final", "final2", "FINAL-agora-vai"), duplicatas por nome/tamanho, arquivos órfãos de contexto.
3. Apresentar o raio-x com números antes de propor qualquer coisa.

## Proposta de estrutura

Derivar da vida real do Michael (design de produto, freelas, portfólio, pessoal), não de template genérico. Regras:

- Máximo 7 pastas no primeiro nível; máximo 3 níveis de profundidade.
- Primeiro nível por área estável (Trabalho, Projetos, Financeiro, Pessoal, Arquivo), não por tipo de arquivo.
- Pasta "Arquivo" para o que acabou: projetos encerrados saem da vista, não do Drive.
- Padrão de nomeação: `AAAA-MM assunto-descritivo` para datados; `projeto_entregavel_v2` para versionados. Detalhes em `references/nomeacao.md`.

## Execução

- Plano de movimentação como tabela: arquivo/grupo -> destino -> motivo. Aprovação antes.
- Executar em lotes de até ~50 itens, reportando cada lote concluído.
- Nunca excluir: duplicatas e lixo evidente vão para uma pasta `_Revisar-para-excluir` que o Michael esvazia quando quiser.
- Arquivos compartilhados ou com muitos colaboradores: mover só com confirmação individual (links e atalhos de terceiros podem depender do lugar).

## Manutenção

Nas execuções seguintes: varrer raiz e Downloads do Drive, classificar o que chegou desde a última vez e propor o realoque em uma tabela curta. Sugerir revisão mensal via tarefa agendada se o volume justificar.
