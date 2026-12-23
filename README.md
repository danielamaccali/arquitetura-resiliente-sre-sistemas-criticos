# Arquitetura Resiliente e SRE em Sistemas Críticos

Segundo cérebro construído no **Gemini Notebook** (NotebookLM) para documentar práticas de SRE, arquitetura resiliente e rastreabilidade em fluxos críticos (como seguros e *core* bancário).

## Tema e objetivo

Investigar como padrões de arquitetura resiliente e práticas de SRE (incluindo redução de toil por observabilidade e automação segura) podem sustentar governança e auditoria em fluxos críticos de seguros e core bancário, transformando falhas e retrabalho em aprendizado rastreável e contínuo.

## Link do notebook compartilhado

- **Gemini Notebook:** https://notebook.google.com/notebook/a7430300-92eb-4f34-a301-2e475880f92d
- **Nota de acesso:** Mesmo com o compartilhamento configurado para *"Qualquer pessoa com o link"*, o Gemini Notebook pode exigir autenticação numa conta Google em navegação anônima. Todas as evidências principais (citações, mapa mental, apresentação e registro das consultas) estão versionadas em [`assets/`](assets/).

## Fontes selecionadas e por que confio nelas

Critérios de curadoria: origem técnica primária ou educacional verificável, aderência a risco, SLOs, *toil*, *postmortems*, observabilidade e padrões de resiliência, sem dados pessoais ou materiais sob NDA, com remoção de duplicatas (incluindo a limpeza de link duplicado).

| Fonte | Tipo | Por que confio / papel no caderno |
| :--- | :--- | :--- |
| [Google SRE - Site reliability engineering book Google index](https://sre.google/sre-book/table-of-contents/) | Artigo / Doc | Índice oficial do livro de SRE publicado pelo Google/O'Reilly. |
| [Google SRE - Embracing risk and reliability engineering book](https://sre.google/sre-book/embracing-risk/) | Artigo / Doc | Documentação oficial do Google SRE sobre tolerância a falhas e decisão de risco. |
| [Google SRE - Defining slo: service level objective meaning](https://sre.google/sre-book/service-level-objectives/) | Artigo / Doc | Base para SLIs, SLOs e *error budgets*. |
| [Google SRE - What is Toil in SRE: Understanding Its Impact](https://sre.google/sre-book/eliminating-toil/) | Artigo / Doc | Define trabalho operacional repetitivo e o limite de capacidade para automação. |
| [Google SRE: SRE Responsibilities and Management Frameworks](https://sre.google/sre-book/monitoring-distributed-systems/) | Artigo / Doc | Enquadra limites organizacionais, governança e monitoria. |
| [Google SRE - Blameless Postmortem for System Resilience](https://sre.google/sre-book/postmortem-culture/) | Artigo / Doc | Estabelece critérios objetivos e cultura sem culpa para aprendizado pós-incidente. |
| [Retry with backoff pattern - AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/retry-backoff.html) | Artigo / Doc | Guia de arquitetura para retentativas com *backoff*. |
| [Idempotency and retries - AWS Durable Execution SDK Developer Guide](https://docs.aws.amazon.com/durable-execution/patterns/best-practices/idempotency/) | Artigo / Doc | Referência técnica para *tokens* de idempotência e execução durável. |
| [references-details-empty (AWS Builders Library — Idempotent APIs)](https://aws.amazon.com/pt/builders-library/making-retries-safe-with-idempotent-APIs/) | Artigo / Doc | Detalha prevenção de efeitos colaterais duplicados em retentativas. |
| [Pattern: Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html) | Artigo / Doc | Padrão para consistência entre banco local e publicação de eventos. |
| [Log correlation \| OpenTelemetry](https://opentelemetry.io/docs/languages/dotnet/logs/correlation/) | Artigo / Doc | Base para correlação de logs e rastreabilidade em .NET/serviços. |
| [What is Site Reliability Engineering (SRE)?](https://www.youtube.com/watch?v=ztIIcXNzMN4) | Vídeo (YouTube) | Síntese conceitual complementar para revisão. |
| [Site Reliability Engineering (SRE) Fundamentals](https://www.youtube.com/watch?v=eopc_ijIfLg) | Vídeo (YouTube) | Introdução audiovisual aos fundamentos de SRE. |
| [Meet Site Reliability Engineers at Google](https://www.youtube.com/watch?v=CIhjOctbpTs) | Vídeo (YouTube) | Perspectiva prática de rotina e colaboração em produção. |

## Diretriz de comportamento do notebook

> Atue como um revisor técnico sênior especializado em arquitetura de sistemas críticos, SRE e governança de TI. Responda estritamente com base nas fontes fornecidas, citando a origem de cada afirmação. Separe explicitamente fatos documentados de inferências, aponte conflitos entre disponibilidade, consistência e conformidade, e destaque quando uma fonte não cobrir um aspecto de auditoria ou automação segura.

## Perguntas, respostas e fontes

### Pergunta 1 — Primeiros passos para adoção com rastreabilidade

- **Pergunta:** Estou começando a estudar esse tema agora: quais seriam os primeiros passos práticos para um time de sistemas críticos adotar essas práticas sem quebrar a operação nem perder rastreabilidade?
- **O que o notebook respondeu:**
  - **Roteiro em 4 fases:** (1) escopo piloto em um único serviço e cultura *blameless* com critérios objetivos de *postmortem*; (2) SLOs realistas (evitando 100%) e *error budgets* para arbitrar *releases*; (3) limitação de *toil* a no máximo 50% do tempo; (4) padrões de resiliência (*backoff* exponencial, *circuit breaker*, idempotência com *tokens* determinísticos e *Transactional Outbox* / ACID).
  - **Conflitos e trade-offs:** disponibilidade vs. consistência (retentativas *at-least-once* vs. duplicidade) e velocidade/inovação vs. estabilidade/conformidade (arbitrada por *error budget*).
  - **Fatos vs. inferências:** separou regras explícitas das fontes do encadeamento cronológico em 4 fases e dos detalhes de *distributed tracing* entre microsserviços heterogêneos.
  - **Lacunas identificadas:** trilhas de auditoria imutáveis, retenção regulatória (ex.: LGPD/SOX), rastreabilidade de acessos administrativos, segregação de funções (SoD) e pontos de DevSecOps (assinatura de artefatos, verificação de dependências e rotação de segredos).
- **Fontes principais:** `Google SRE - Embracing risk and reliability engineering book`, `Google SRE - Defining slo: service level objective meaning`, `Google SRE - What is Toil in SRE: Understanding Its Impact`, `Google SRE - Blameless Postmortem for System Resilience`, `Google SRE: SRE Responsibilities and Management Frameworks`, `Retry with backoff pattern - AWS Prescriptive Guidance`, `Idempotency and retries - AWS Durable Execution SDK Developer Guide`, `references-details-empty` (AWS Builders Library) e `Pattern: Transactional outbox`.
- **Evidência:**

![Captura Pergunta 1](assets/captura-tela-pergunta-1.png)

### Pergunta 2 — Registro de incidente e aprovação de *rollback*

- **Pergunta:** Como um time deve registrar um incidente e a aprovação de um rollback para manter evidência auditável sem matar a velocidade de resposta?
- **O que o notebook respondeu:**
  - **Roteiro:** priorizar mitigação imediata (*fix first*), usar aprovação pré-autorizada por política de SLOs, automatizar *rollback* via pipeline de CI/CD (gerando registro com *timestamp*, executor e versão revertida) e consolidar a linha do tempo no *postmortem*.
  - **Conflito e resolução:** aprovação síncrona manual (ex.: CAB) eleva MTTR, enquanto *rollback* informal quebra auditoria; a resposta propõe autorização delegada com captura passiva de evidências e formalização posterior.
  - **Fatos vs. inferências:** separou gatilhos e práticas das fontes da integração específica entre *bots* de chat e pipelines para relatórios em tempo real.
  - **Lacunas identificadas:** retenção em mídia imutável (WORM) para reguladores (SOX, ISO 27001, PCI-DSS), exigências formais de SoD em emergências e assinatura digital criptográfica.
- **Fontes principais:** `Google SRE - Blameless Postmortem for System Resilience`, `Google SRE - Defining slo: service level objective meaning`, `Google SRE - What is Toil in SRE: Understanding Its Impact`, `Google SRE: SRE Responsibilities and Management Frameworks` e `Meet Site Reliability Engineers at Google`.
- **Evidência:**

![Captura Pergunta 2](assets/captura-tela-pergunta-2.png)

## Artefatos na pasta `assets/`

- [`Engenharia_da_Confiabilidade.pdf`](assets/Engenharia_da_Confiabilidade.pdf) — Apresentação de *onboarding* para um novo time de SRE exportada do Estúdio.
- [`Perguntas_e_Respostas.md`](assets/Perguntas_e_Respostas.md) — Registro completo das perguntas e respostas exportado em Markdown.
- [`NotebookLM_Mind_Map.png`](assets/NotebookLM_Mind_Map.png) — Mapa mental do ciclo de vida de um incidente em SRE:

![Mapa Mental SRE](assets/NotebookLM_Mind_Map.png)
