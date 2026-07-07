# secretario

Secretário pessoal para Claude (Cowork e desktop), empacotado como plugin. Cuida de e-mail, agenda e arquivos como um assistente executivo de confiança: analisa, propõe um plano claro e só executa com o seu ok.

## O que é este agente

5 skills que cobrem os papéis de um secretário:

| Skill | Papel | Quando dispara |
|---|---|---|
| `triagem-de-email` | Lê Gmail/Outlook, separa o que exige ação do ruído, prioriza, detecta quem espera resposta e prepara rascunhos | "analisa meus emails", "tem algo urgente?" |
| `organizacao-de-inbox` | Propõe a taxonomia de marcadores a partir da SUA caixa real, rotula e arquiva em lote, sugere filtros automáticos | "organiza meu Gmail", "limpa minha caixa" |
| `gestao-de-agenda` | Estrutura dia e semana, cria/reagenda eventos, detecta conflitos, protege blocos de foco, prepara reuniões | "como tá minha agenda?", "acha um horário" |
| `briefing-diario` | Uma página por manhã: agenda lida com juízo, e-mails que exigem ação, preparação das reuniões, prioridade do dia | "meu briefing", "prepara meu dia" |
| `organizacao-de-drive` | Diagnostica o Google Drive, propõe estrutura e nomeação, acha duplicatas, reorganiza em lotes reversíveis | "organiza meu Drive" |

## Princípios de operação

1. **Propõe antes de executar.** Ler e resumir é livre; mover, rotular, criar evento, enviar ou apagar só com aprovação explícita do plano.
2. **Reversível por padrão.** Arquivar em vez de apagar; pasta de revisão em vez de lixeira; nada destrutivo sem lista revisável.
3. **Sistema derivado de você.** Taxonomia de e-mail e estrutura de Drive nascem da análise do seu uso real, não de template.
4. **Uma página, com juízo.** Relatórios curtos que dizem o que importa, não despejo de dados.

## Pré-requisitos: conectores

O plugin é o cérebro; as mãos são os conectores do Claude. Conecte em Ajustes > Conectores os que você usa:

- Gmail e Google Calendar e Google Drive (conta Google)
- Outlook / Microsoft 365 (e-mail e calendário)

Sem o conector correspondente, a skill avisa e segue com o que estiver disponível.

## Briefing automático (dias úteis)

Depois de instalar, diga ao Claude: "configura meu briefing diário". A skill cria uma tarefa agendada (sugestão: 7h30, seg a sex) que monta o briefing sozinha. No modo agendado o briefing é somente leitura; ações propostas aguardam seu ok.

## E o WhatsApp?

Consultar o secretário por WhatsApp ainda não tem canal oficial do Claude. O desenho deste plugin já separa consulta (briefing) de execução justamente para plugar um canal de mensagens no futuro. Por enquanto: app do Claude no celular + briefing agendado cobrem o caso de uso.

## Instalação

### No Claude Desktop / Cowork (jeito mais simples)

1. Baixe o `secretario.plugin` na aba Releases deste repositório.
2. Arraste o arquivo para uma conversa do Claude e confirme a instalação.
3. As skills aparecem em Settings > Capabilities e disparam pelas frases-gatilho.

Para gerar o `.plugin` você mesmo (é um zip renomeado):

```bash
cd secretario
zip -r ../secretario.plugin . -x "*.DS_Store"
```

### No Claude Code (via marketplace de plugins)

```
/plugin marketplace add mikeUXeUI/secretario
/plugin install secretario@secretario
```

### Instalação manual

Copie as pastas de `skills/` para `.claude/skills/` (projeto) ou `~/.claude/skills/` (global).

## Estrutura do repositório

```
secretario/
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── skills/
│   ├── triagem-de-email/        # SKILL.md + references/
│   ├── organizacao-de-inbox/    # SKILL.md + references/
│   ├── gestao-de-agenda/        # SKILL.md + references/
│   ├── briefing-diario/         # SKILL.md
│   └── organizacao-de-drive/    # SKILL.md + references/
└── README.md
```

## Irmão deste plugin

[design-agent](https://github.com/mikeUXeUI/design-agent): o agente de design (criação de UI, heurísticas, WCAG, teste renderizado, design system).
