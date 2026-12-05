# Relatório de ferramentas e desenho do Yuri OS v2

Data: 2026-12-05 · Base: leitura de `routineapp` (50 commits), `Laura-OS` (50 commits, migrações 0001–0048) e `yuri-os` (vazio, sem commits).

---

## 1. Resumo em 30 segundos

| | **routineapp** ("Yuri OS" v1) | **Laura-OS** | **yuri-os** (destino) |
|---|---|---|---|
| Para quem | Só você, vida pessoal + trabalho | Escritório de arquitetura (equipe, vários usuários, white-label) | — |
| Pergunta que responde | "O que eu deveria estar fazendo **agora**?" | "Em que pé está cada projeto, cliente e cobrança?" | — |
| Plataforma | Mobile-first (viewport 380px, bottom nav) | Desktop + celular (PWA) | — |
| Stack | TanStack Start/Router, React 19, Tailwind 4, Radix/shadcn, Geist | Vite SPA, React 19, Tailwind 4, base-ui/shadcn, Work Sans/Carlito, funções Vercel | — |
| Dados | Supabase REST + localStorage + Google Calendar + Intervals.icu | Supabase (RLS, equipe) + Storage + OpenRouter + Apify + Asaas + Resend | — |
| Maturidade de engenharia | Protótipo funcional, sem testes, resquícios de Lovable | Produto: 48 migrações, 13 arquivos de teste, CI, changelog, lixeira, backup | — |
| Força | Contexto temporal, rotina, hábitos, saúde, UX | Projetos/Financeiro/Clientes/Propostas/Cronograma/IA | — |

**Leitura estratégica:** os dois sistemas quase não competem. O routineapp é a camada **"agora / hoje / vida"**; o Laura-OS é a camada **"negócio / projetos / dinheiro / clientes"**. Os pontos de sobreposição (projetos, tarefas, calendário, notas, avisos) são onde mora o trabalho de design da v2.

---

## 2. Inventário: routineapp (Yuri OS v1)

### Módulos / telas
| Módulo | Rota | O que faz | Fonte de dados |
|---|---|---|---|
| **Hoje** | `/` | Atividade em foco agora (anterior / tempo livre / próxima), progresso do dia, meta do dia, hábitos do dia, marcos da semana, botão flutuante de nota | Google Calendar "ROTINA" via `/api/routine/week`, Supabase |
| **Projetos** | `/projetos`, `/projetos/frentes/$frontId`, `/projetos/$projectId` | Hierarquia **Área → Frente → Projeto → Tarefa**; tarefas soltas na frente; status; prazo relativo ("Faltam X dias") | Supabase: `areas`, `fronts`, `projects`, `tasks` |
| **Tarefas (contrato)** | — | `id, title, fatherId (caminho), quick, visibleFrom, recurrence, dueDate` | Supabase |
| **Notas de alívio** | botão flutuante em Hoje | Captura rápida; flag "tarefa rápida (<5 min)" | Supabase / local |
| **Foco da Semana** | `/mais/foco-da-semana` | Foco semanal + marcos | `supabaseWeekFocus` |
| **Hábitos** | `/mais/habitos` | Hábitos diários com streak | `supabaseHabits` |
| **Saúde** | `/saude`, `/saude/imagens` | Passos, sono (10 dias), peso, fotos de progresso corporal, corridas | Intervals.icu (Huawei Watch), `supabaseBodyProgress`, `supabaseRunning` |
| **Financeiro (pessoal)** | `/financeiro` | Resumo mensal gerencial | mock |
| **Objetivos / Mês** | `/objetivos`, `/mes` | Objetivos maiores e visão mensal | mock |
| **Lugares + deslocamento** | `/api/geocode`, `/api/travel-time` | Locais fixos e tempo de trajeto entre blocos | `supabasePlaces`, geocoding |
| **Notas de áudio** | — | Áudios guardados | `supabaseAudio` |
| **Configurações** | `/configuracoes` | Modo demonstração, reset | local |

### Diferenciais de produto a preservar
1. **Contexto temporal** (`schedule.ts` + `store.tsx`): app sabe dia/hora e deduz o bloco atual.
2. **Granularidade do bloco filtra tarefas**: bloco "Michelin" mostra a área inteira; "Michelin · Data-Driven · Dashboard RQE" só aquele projeto.
3. **Regra de visibilidade**: tarefa concluída hoje continua riscada; antes de hoje some das telas operacionais.
4. **Respeitar tempo livre** (não otimizar cada minuto).
5. Contadores priorizam **estoque pendente** (abertas), não "feitas de total".

### Dívidas conhecidas
Sem testes; resquícios do Lovable; mocks ainda em metas/objetivos/financeiro/mês; blocos que cruzam meia-noite não tratados; estado legado `doneTasks`; chamadas Supabase via REST manual (um módulo por tabela, URL duplicada em cada arquivo); repositório **público** com ID de agenda.

---

## 3. Inventário: Laura-OS

Arquitetura **modular e white-label**: `client/modules.config.ts` liga/desliga módulos por cliente; `client/brand/` concentra identidade; PDFs com override por cliente; regras puras em `lib/` com teste.

| Módulo (flag) | Pasta | O que faz |
|---|---|---|
| **Home** (núcleo) | `features/home` | Painel "Esta semana" |
| **Projetos** (núcleo) | `features/projects` (25 arq.) | Lista, ficha, ordem manual, ciclo do projeto, tamanho, pastas |
| **Cronograma** (núcleo) | `features/schedule` (27) | Motor de **dias úteis, feriados, férias**, planejamento de trás pra frente, folga/buffer, versões, simulação, modelos, export `.ics` e PDF |
| **Calendário** (núcleo) | `features/calendar` | Calendário dos projetos |
| **Tarefas** (`tasks`) | `features/tasks` (22) | Tarefas com/sem projeto, vindas de reunião, de modelo ou manuais, listas, extras |
| **Financeiro** (`finance`) | `features/finance` (26) | Valor do projeto, parcelas, saídas, caixa, financeiro do escritório (`studio`), painel de entradas/saídas/saldo |
| **Asaas** (`asaas`) | `features/asaas` + `api/_lib/asaas.ts` | Webhook de cobranças → cria/baixa parcelas automaticamente, fila de conferência |
| **Clientes** (`clients`) | `features/clients` (16) | Ficha, vários clientes por projeto, aniversário e "dias sem contato" |
| **Pré-projetos + Propostas** (`preprojects`) | `features/pre-projects`, `features/proposals` | Funil; proposta versionada; **aprovar = função `approve_proposal`** cria projeto, cronograma, tarefas e financeiro numa transação |
| **Reuniões** (`meetings`) | `features/meetings` (25), `meeting-minutes` | Gravação, transcrição (IA), ata, tarefas extraídas da ata, envio por e-mail (Resend) |
| **Documentos** (`documents`) | `features/documents` (22) + 6 geradores | Termos, ata, entrega, manual do cliente, lista de compras, PDF (Chromium) e PPTX |
| **Posts** (`posts`) | `posts-week` (24), `posts-management` (20) | Instagram: ideias/roteiros por IA, regras, pilares, coleta Apify, calendário e gestão de cards |
| **Equipe** | `features/team`, `accounts`, `auth` | Membros, acessos por item, compartilhamento, comentários |
| **Plataforma** | `notifications`, `search`, `trash`, `backup`, `errors`, `system`, `updates`, `onboarding`, `appearance`, `storage` | Sino de avisos, busca global, lixeira 30 dias, backup, registro de erros, painel de saúde, changelog/versão, checklist de primeiros passos, tema claro/escuro, limpeza de armazenamento/áudio |
| **Infra** | `supabase/`, `api/`, `.github/workflows` | 48 migrações + pacote instalável, 3 funções Vercel (`core.ts` roteador, `pdf.ts`, `split.ts`), CI (tsc, testes, SQL do zero e repetido, build), keepalive e purge via Actions |

### Dívidas / limites registrados no próprio repo
Asaas sem teste com conta real; IA de posts sem aprendizado contínuo; backup só exporta; cronograma sem dependência entre etapas; bundle grande; avisos só no sino (sem e-mail/WhatsApp); `oxlint` com avisos de acessibilidade antigos.

---

## 4. Mapa de sobreposição (onde a v2 precisa decidir)

| Tema | routineapp | Laura-OS | Decisão sugerida |
|---|---|---|---|
| **Projeto** | Área → Frente → Projeto (iniciativa) | Projeto = obra/contrato com cliente, cronograma, finanças | Unificar em **Projeto** com `kind` (pessoal, estudo, interno, **cliente**). Frente continua como agrupador. Só `kind=cliente` ganha cronograma, financeiro, cliente, documentos |
| **Tarefa** | `fatherId` caminho, `quick`, `visibleFrom`, `recurrence`, `dueDate` = **data de conclusão** | `project_tasks` com `project_id` nulo permitido, `step_id` opcional, `source`, prazo | Um contrato só. Sugestão: manter campos do routineapp **e** adicionar `due_on` (prazo real) separado de `done_on` (conclusão). **Atenção:** `dueDate` tem significados opostos nos dois sistemas |
| **Calendário** | Google Calendar "ROTINA" = blocos de tempo | Calendário de projetos / `.ics` / dias úteis | Dois eixos: **blocos de tempo** (rotina) e **datas de entrega** (projetos). A tela Hoje junta os dois |
| **Notas / captura** | Notas de alívio + áudio | Atas de reunião, comentários | Captura única ("inbox") que vira tarefa, nota ou ata |
| **Financeiro** | Resumo pessoal mock | Financeiro de projeto + escritório + Asaas | Um módulo com **duas carteiras**: Pessoal e Miray (PJ). Asaas só na PJ |
| **Avisos** | Nenhum | Sino + leituras | Adotar o sino; futuramente push/e-mail |
| **Auth/dados** | Supabase Auth, RLS `user_id = auth.uid()` | Supabase Auth, equipe, RLS por papel e compartilhamento | RLS multiusuário do Laura-OS como base, `owner` = você |
| **Marca** | Verde-água escuro, Geist, raio 15px | `client/brand` white-label | **Marca do routineapp** (ver §5) |

---

## 5. Identidade visual (fonte: routineapp)

Tokens a extrair de `routineapp/src/styles.css` para o `yuri-os`:

- **Tema:** escuro nativo, base `oklch(0.155 0.003 180)`; cards `0.202`; elevado `0.245`; borda `0.28`.
- **Primária:** verde-água `oklch(0.82 0.145 175)`; destrutivo `oklch(0.62 0.16 25)`; alerta `oklch(0.79 0.12 82)`.
- **Tipografia:** **Geist** 100–900.
- **Raio:** **15px fixo** em blocos/cards (decisão registrada no `instrucoes.md`).
- **Layout:** container `max-w-s25` (380px), espaçamento entre blocos 12px, `--app-top-space`, safe-area.
- **Padrões:** header verde na Hoje, pílulas para status/prazo, bolinha verde = tarefa rápida, bottom nav com 5 itens, "+" discreto, modal para criação detalhada, seta discreta para aprofundar.
- **Componentes `yuri/*`** (BottomNavigation, PageHeader, ProgressBar, StatusBadge, PriorityItem, LongPressButton…) viram o núcleo do design system.

**Conflitos a resolver ao portar telas do Laura-OS (desktop-first, Work Sans, `rounded-md`, tema claro/escuro, controles 36/44px):** todas passam pelos tokens do routineapp. Os padrões úteis do `PADRAO-VISUAL.md` (placeholders, `InfoTip`, toolbar de lista) podem ser mantidos como **regras de conteúdo**, mas não como estilo. O desktop vira "adaptação", como já diz o routineapp, com layout expandido (sidebar + 2 colunas) para telas densas como Financeiro, Cronograma e Propostas.

---

## 6. Proposta da v2

### 6.1 Princípio
> **Um painel operacional da vida e do negócio.** A Hoje continua respondendo "o que fazer agora"; os módulos de negócio alimentam a Hoje com entregas, cobranças e reuniões.

### 6.2 Módulos propostos

**Núcleo (sempre ligado)**
1. **Hoje** — vem do routineapp. Passa a mostrar também: entregas do dia, parcelas a vencer/atrasadas, reuniões, próximos contatos.
2. **Inbox / Captura** — notas de alívio + áudio + tarefa rápida em um só lugar.
3. **Projetos & Tarefas** — contrato unificado (§4), Área → Frente → Projeto → Tarefa, com `kind`.
4. **Agenda** — blocos de rotina (Google) + entregas e feriados.
5. **Avisos, Busca, Lixeira, Configurações** — do Laura-OS.

**Vida pessoal**
6. **Saúde** (Intervals, peso, fotos, corridas) · 7. **Hábitos & Foco da Semana** · 8. **Objetivos & Mês** (hoje mock; passar a derivar de projetos/hábitos) · 9. **Lugares & Deslocamento**.

**Negócio (Miray e clientes)** — módulos desligáveis, portados do Laura-OS
10. **Clientes** · 11. **Funil + Propostas** (com `approve_proposal`) · 12. **Cronograma** (motor de dias úteis) · 13. **Financeiro** (carteira Pessoal + PJ, Asaas) · 14. **Reuniões & Atas** · 15. **Documentos/PDF** · 16. **Posts/Instagram (IA)**.

**Plataforma**
17. Testes + CI, registro de erros, painel de saúde, changelog, backup, onboarding (tudo já existe no Laura-OS).

### 6.3 Navegação (mobile, 5 slots)
`Hoje · Projetos · Financeiro · Saúde · Mais` (a do routineapp) — **mantida**. Módulos de negócio entram dentro de Projetos (Clientes, Funil, Propostas, Cronograma) e de Financeiro (Asaas, Miray). `Mais` guarda Reuniões, Documentos, Posts, Objetivos, Configurações.

### 6.4 Decisões técnicas recomendadas

| Tema | Recomendação | Por quê |
|---|---|---|
| Base do app | **TanStack Start + Tailwind 4 + Radix/shadcn** (stack do routineapp) | Identidade e mobile-first já resolvidos; rotas de servidor já existem (`api.*.ts`) |
| Lógica de negócio | **Portar `lib/` puros do Laura-OS (schedule, finance, proposals, notifications, asaas) com os testes** | É o ativo mais valioso e independente de UI |
| Banco | **Um Supabase novo**, migrações numeradas (padrão Laura-OS), RLS por `owner` + papel | Hoje o schema do routineapp não está versionado no repositório |
| Server | Rotas TanStack em vez de `api/core.ts` da Vercel; webhooks (Asaas) e PDF como rotas separadas | Remove o limite de 12 funções |
| Acesso a dados | `@supabase/supabase-js` + TanStack Query (substitui os 8 arquivos `supabase*.ts` com REST manual) | Menos duplicação, cache e mutações |
| Módulos | `modules.config.ts` do Laura-OS | Permite entregar "versões" (só pessoal / pessoal + Miray) |
| Qualidade | Vitest + CI do Laura-OS desde o dia 1 | O routineapp não tem nenhum teste |
| Hospedagem | Definir (routineapp prepara Cloudflare/Nitro; Laura-OS usa Vercel + Chromium para PDF) | PDF com Chromium é o único item que pesa nessa escolha |

### 6.5 Plano em fases

| Fase | Entrega | Origem |
|---|---|---|
| **0 – Fundação** | Repo, TanStack Start, tokens/Geist/15px, shell mobile + bottom nav, Supabase Auth, `modules.config`, CI + Vitest | routineapp + Laura-OS |
| **1 – Hoje v2** | Hoje com rotina Google, hábitos, meta, inbox; modelo Área/Frente/Projeto/Tarefa e contrato de tarefa unificado | routineapp |
| **2 – Projetos de negócio** | `kind=cliente`, Clientes, cronograma (motor de dias úteis), notificações, busca, lixeira | Laura-OS |
| **3 – Dinheiro** | Financeiro Pessoal + PJ, parcelas, Asaas + conferência | Laura-OS |
| **4 – Funil** | Pré-projetos, propostas, `approve_proposal` | Laura-OS |
| **5 – Vida** | Saúde (Intervals), peso/fotos, corridas, foco da semana, objetivos/mês reais | routineapp |
| **6 – Conteúdo e documentos** | Reuniões/atas, PDFs, posts Instagram | Laura-OS |
| **7 – Migração** | Importar dados do routineapp (areas/fronts/projects/tasks/hábitos) e, se aplicável, do Laura-OS | — |

---

## 7. Riscos e pontos de atenção

1. **`yuri-os` é público.** Laura-OS é privado e contém regras de financeiro, Asaas e dados de cliente. Recomendo **tornar o `yuri-os` privado antes de copiar código** do Laura-OS.
2. **Propriedade do Laura-OS.** Ele foi feito como produto white-label para a Laura. Confirmar que você pode reutilizar o código em ferramenta própria (e não copiar dados/marca/segredos dela).
3. **`dueDate` com semântica oposta** nos dois sistemas (conclusão vs. prazo) — fonte de bugs se migrar sem renomear.
4. **Segredos:** Asaas, Intervals, Google, OpenRouter, Apify, service role nunca vão ao frontend; um projeto Supabase novo evita misturar dados de cliente com os seus.
5. **Escopo:** 17 módulos é muito. O `modules.config` permite entregar por fases sem retrabalho.
6. **IA:** o Laura-OS usa OpenRouter (transcrição, posts, ata). Definir se entra na v2 e com qual orçamento.
7. **Desktop:** o routineapp trata desktop como adaptação; Financeiro/Cronograma/Propostas pedem layout largo. Definir o quanto investir.

---

## 8. Decisões que preciso de você

1. **Quem usa?** Só você, ou você + equipe Miray (muda RLS, papéis e compartilhamento)?
2. **Escopo de negócio:** o lado "negócio" é para a **Miray** (consultoria/agência)? Quais módulos do Laura-OS você realmente quer (arquitetura-específicos como lista de compras, manual do cliente, termo de aprovação provavelmente não)?
3. **Repo privado** e permissão para reutilizar o código do Laura-OS (itens 1 e 2 de §7).
4. **Banco:** Supabase novo (recomendado) ou reaproveitar o do routineapp?
5. **IA:** entra na v2? (posts, atas, transcrição)
6. **Hospedagem:** Cloudflare, Vercel ou outra?
7. **Michelin:** a área Michelin continua só como rótulo de rotina/tarefas, sem dados corporativos no sistema?
