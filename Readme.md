# Google Cloud AI Newsletter & Base de Conhecimento

Repositório central de documentação técnica e boletins informativos periódicos sobre as atualizações, lançamentos e anúncios da stack de inteligência artificial do Google (Gemini Enterprise Agent Platform, Model Garden, Agent Development Kit - ADK, Gemini Enterprise App, Segurança & Governança e FinOps).

🔗 **Repositório Remoto no GitHub:** [https://github.com/ricdealm/google-cloud-ai-news-letter.git](https://github.com/ricdealm/google-cloud-ai-news-letter.git)

---

## 🏛️ Estrutura e Arquitetura do Repositório

O projeto foi estruturado para suportar publicação contínua em formato Markdown (pronto para exportação para Confluence, GitHub Wiki, Notion ou e-mails corporativos) aliado a um visualizador interativo em HTML/Tailwind com suporte a filtros dinâmicos e busca instantânea:

```
google-cloud-ai-news-letter/
├── novidades_google_ai_18-12-2026.md  # Edição de 18/12/2026 (15 a 18/dez/2026) - 13 itens (Mais recente)
├── novidades_google_ai_14-12-2026.md  # Edição de 14/12/2026 (09 a 14/dez/2026) - 11 itens
├── novidades_google_ai_08-12-2026.md  # Edição de 08/12/2026 (01 a 08/dez/2026) - 16 itens
├── novidades_google_ai_30-11-2026.md  # Edição de 30/11/2026 (22 a 30/nov/2026) - 6 itens
├── novidades_google_ai_21-11-2026.md  # Edição de 21/11/2026 (10 a 21/nov/2026) - 34 itens
├── novidades_google_ai_09-11-2026.md  # Edição de 09/11/2026 (02 a 09/nov/2026) - 19 itens
├── novidades_google_ai_02-11-2026.md  # Edição de 02/11/2026 (26/out a 02/nov/2026) - 13 itens
├── novidades_google_ai_26-10-2026.md  # Edição de 26/10/2026 (20 a 26/out/2026) - 12 itens
├── novidades_google_ai_19-10-2026.md  # Edição de 19/10/2026 (13 a 19/out/2026) - 11 itens
├── novidades_google_ai_12-10-2026.md  # Edição de 12/10/2026 (05 a 12/out/2026) - 9 itens
├── novidades_google_ai_04_10_2026.md  # Edição de 04/10/2026 (22/set a 03/out/2026) - 15 itens
├── novidades_google_ai_22-09-2026.md  # Edição de 22/09/2026 (14 a 21/set/2026) - 14 itens
├── novidades_google_ai_13-09-2026.md  # Edição de 13/09/2026 (19/ago a 12/set/2026) - 21 itens
├── novidades_google_ai_18-08-2026.md  # Edição de 18/08/2026 (09 a 17/ago/2026) - 13 itens
├── novidades_google_ai_08-08-2026.md  # Edição de 08/08/2026 (02 a 08/ago/2026) - 15 itens
├── novidades_google_ai_01-08-2026.md  # Edição de 01/08/2026 (21 a 31/jul/2026) - 16 itens
├── novidades_google_ai_20-07-2026.md  # Edição de 20/07/2026 (02 a 20/jul/2026) - 11 itens
├── novidades_google_ai_01-07-2026.md  # Edição de 01/07/2026 (16 a 30/jun/2026) - 22 itens
├── wiki_preview.html                  # Visualizador interativo em layout Wiki com filtros por semana e categoria (271 novidades)
└── Readme.md                          # Este documento (arquitetura, funcionalidades e histórico de edições)
```

---

## 📦 Acervo e Funcionalidades (`wiki_preview.html` & Edições `.md`)

1. **Cobertura Temporal por Semana (18 Edições Catalogadas):**
   - **Acervo Completo:** **271 lançamentos** documentados entre 01/07/2026 e 18/12/2026.
   - **Filtro Rápido no Topo e Dropdown (`wiki_preview.html`):** Seleção direta entre qualquer uma das 18 semanas (01/07/2026 até 18/12/2026) e busca combinada.
   - **Sidebar com Navegação e Contadores:** Menu lateral esquerdo com links âncora e contagem individual de novidades por edição.

2. **Distribuição por Categorias Técnicas (271 lançamentos no acervo):**
   - 🧠 **Modelos de IA (83 lançamentos):** Gemini Helium em GA (`gemini-helium` para alta volumetria e subagentes paralelos), Gemini Titanium e Fairwind Beacon para defesa cibernética de fronteira, Gemini Decision 2 e Decisions API (Preview, 0 tokens de saída), Gemini Embedding 2 com Provisioned Throughput (GA), Gemini 4 Live Translate, Gemini Robotics ER 2 Streaming, Meta Muse Ember 1.1, Claude Fable 5.2 e xAI Grok 4.20 (MaaS), Gemini Transcribe 1 e Live 1 (GA em pt-BR), Modelos OpenAI e GPT-6.3 Astra (Limited GA), Nano Banana 3, Gemini 4 Neon, Hydrogen, Carbon e Argon.
   - 🛠️ **Plataforma de Agentes, Dados & Infra (88 lançamentos):** GKE Agent Substrate e pilha open-source `env-rl` (1M de sandboxes RL em 28s), Otimização de RL no GKE com aceleração de 2,7x nas mesmas GPUs H100, Modelo Semântico Unificado (BigQuery + Looker) com validação pré-execução de ações transacionais, Agentes Geoespaciais no BigQuery com ADK Skills e Google Maps Platform, Avaliação de Agentes em Sandboxes Harbor, Managed Lustre no GKE (GA), BigQuery AI Semantic Reranking (`AI.SEARCH` / `AI.RANK` em GA), Antigravity Enterprise Orchestrator e `/swarm` (GA), Protocolo A2UI 1.0 (GA) e AlloyDB Express.
   - 🛡️ **Segurança & Governança (23 lançamentos):** Modo Dry Run individual para Políticas Semânticas (`dryRun: true`) e Data Residency na página de Segurança (GA), CodeMender v0.28.0 (`cm report` interativo em HTML) e atualizações de segurança no Agent Gateway Cross-Cloud, Enterprise Frontier Safeguards (EFS) para modelos Claude (Private Preview), End-User Safety Identifier Labels (`safety_identifier` em GA), Governança Semântica Cross-Project Hub-and-Spoke (`AGENT_MANAGEMENT`), Model Armor e VPC Service Controls.
   - 📱 **Gemini Enterprise App & Conectores (61 lançamentos):** Gemini Notebook for Business com customizações de formato para áudio, vídeo, slides e relatórios interativos, Conector Wrike Data Store em GA e novos conectores de ação (Lovable em Preview, Airtable, Freshservice e Zoho), Workflow Builder com criação de Skills, Conector Microsoft 365 com 37 novas ações automatizadas (GA), Antigravity Enterprise Pre-Login MDM e Plugin Oficial do Looker (GA), Gemini Nano Banana 3 no App e sessões móveis de até 90 dias (GA).
   - ⚙️ **FinOps & Gestão de Modelos (16 lançamentos):** Painel de Métricas de AI Developer Tools no Gemini Enterprise (GA), Telemetria de Custos por Usuário (User Spend Analytics em Public Preview), Limites de Quota por Usuário Único, Quota Pool Compartilhado e Multiplier Cap no Antigravity Enterprise (GA), Créditos Pré-Pagos para Pay-as-you-go e Excedentes (GA), Cronograma de Transição do Gemini Code Assist e Previsão Orçamentária / Hard Spend Caps.

3. **Busca Textual em Tempo Real:**
   - Pesquisa instantânea inteligente por nome de modelo, tecnologia, autoroute, tag de estágio (GA, Preview, Open Source) ou resumo de negócio.

4. **Painel de Métricas e KPIs Globais:**
   - **271 novidades** catalogadas no repositório, **124 em GA (Produção)**, **83 lançamentos de modelos de IA** e **18 edições semanais** publicadas.

---

## 🚀 Como Executar e Visualizar Localmente

### 1. Visualização em Markdown
Você pode visualizar diretamente os arquivos `.md` na sua IDE (como Antigravity, VS Code, Cursor) usando a pré-visualização integrada de Markdown:
- Atalho padrão: `Ctrl + Shift + V` ou `Ctrl + K V`

### 2. Abertura Direta no Navegador
Você pode abrir o arquivo `wiki_preview.html` diretamente no seu navegador padrão:

```bash
xdg-open "/home/ricdealm/Novidades AI/wiki_preview.html"
# ou diretamente via Google Chrome:
google-chrome "/home/ricdealm/Novidades AI/wiki_preview.html"
```

Ou cole a URL direta no navegador:
```
file:///home/ricdealm/Novidades%20AI/wiki_preview.html
```

### 3. Servidor Local HTTP em Python (Recomendado)
Para servir a aplicação e navegar como em uma intranet corporativa:

```bash
cd "/home/ricdealm/Novidades AI"
python3 -m http.server 8080
```

Em seguida, acesse no navegador: [http://localhost:8080/wiki_preview.html](http://localhost:8080/wiki_preview.html)

---

## 🔄 Histórico de Atualizações

- **18/12/2026 (Edição 18/12/2026 - 13 novos lançamentos e Consolidação de 18 Semanas no `wiki_preview.html`):**
  - Adição do arquivo `novidades_google_ai_18-12-2026.md` com 13 novidades e atualização do `wiki_preview.html` (totalizando **271 novidades** em **18 semanas** e **124 itens em GA**):
    - **Modelos de IA, Raciocínio, Tradução, Robótica e Cibersegurança (5 itens):** Gemini Helium em GA (`gemini-helium` para alta volumetria e subagentes paralelos), Gemini Titanium e Fairwind Beacon para defesa cibernética de fronteira, Gemini Decision 2 e Decisions API em Preview (`0 output tokens`), Gemini Embedding 2 com Provisioned Throughput (GA) + Gemini 4 Live Translate + Gemini Omni 1.2 Flash + Robotics ER 2 Streaming, e novos modelos de parceiros no Model Garden (Meta Muse Ember 1.1, Anthropic Claude Fable 5.2 e xAI Grok 4.20);
    - **Infraestrutura, Segurança e Governança de Agentes (4 itens):** GKE Agent Substrate e pilha open-source `env-rl` (1M de sandboxes de RL em 28s), Modo Dry Run individual para Políticas Semânticas e Data Residency na página de Segurança (GA), CodeMender v0.28.0 (`cm report` interativo) + atualizações de segurança no Agent Gateway Cross-Cloud e Otimização de Aprendizado por Reforço (RL) no GKE com aceleração de 2,7x nas mesmas GPUs H100;
    - **Dados, BigQuery AI, Looker e Gemini Enterprise App (4 itens):** Modelo Semântico Unificado (BigQuery + Looker) para insights e validação pré-execução de ações transacionais de agentes, Agentes Geoespaciais no BigQuery com ADK Skills e Google Maps Platform, customizações de formato para áudio, vídeo, slides e relatórios interativos no Gemini Notebook for Business e Conector Wrike Data Store em GA + novos conectores de ação (Lovable em Preview, Airtable, Freshservice e Zoho).
- **14/12/2026 (Edição 14/12/2026 - 11 novos lançamentos e Consolidação de 17 Semanas no `wiki_preview.html`):**
  - Adição do arquivo `novidades_google_ai_14-12-2026.md` com 11 novidades e atualização do `wiki_preview.html` (totalizando **258 novidades** em **17 semanas** e **120 itens em GA**):
    - **Modelos de IA e Raciocínio (4 itens):** Gemini Transcribe 1 e Gemini Transcribe Live 1 em GA com suporte nativo a Português do Brasil (pt-BR), Modelos OpenAI no Gemini Platform e GPT-6.3 Astra (Limited GA com faturamento em BRL), Provisioned Throughput com suporte a Context Caching durável (GA) e Verify AI API para detecção de conteúdo sintético e validação C2PA (Allowlisted GA);
    - **Infraestrutura, Dados e Plataforma de Agentes (3 itens):** Avaliação de Agentes em Sandboxes Harbor (Public Preview), Google Cloud Managed Lustre no GKE para treinamento de IA e cache KV distribuído (GA) e BigQuery AI Semantic Reranking nativo em SQL (`AI.SEARCH` com `rerank => TRUE` e `AI.RANK` em GA);
    - **Gemini Enterprise App, Conectores e Governança (4 itens):** Adição e criação de Skills em etapas de agentes no Workflow Builder, 37 novas ações automatizadas no Conector Microsoft 365 Data Store (GA), Pre-Login MDM (`admin_settings.json`) + Plugin Oficial do Looker no Google Antigravity Enterprise (GA) e Gemini Nano Banana 3 no App com sessões móveis estendidas para até 90 dias via WIF (GA).
- **08/12/2026 (Edição 08/12/2026 - 16 novos lançamentos e Consolidação de 16 Semanas no `wiki_preview.html`):**
  - Adição do arquivo `novidades_google_ai_08-12-2026.md` com 16 novidades e atualização do `wiki_preview.html` (totalizando **247 novidades** em **16 semanas** e **111 itens em GA**):
    - **Modelos de IA e Raciocínio (6 itens):** Vigência da tabela padrão para Gemini 4 Carbon e Argon (e guia de right-sizing com Neon e Hydrogen), Processamento Agêntico de Vídeo em GA (até 90% de redução de tokens), Gemini 3.8 Flash Supervised Fine-Tuning em GA (inferência a 1,0x do modelo base), instruções de sistema e ferramentas dinâmicas mid-conversation na Interactions API (Preview), Gemini 4 Carbon e Neon no AlphaEvolve (GA) e lançamento do Nano Banana 3 (edição por camadas, transparência nativa e SVG/HEX);
    - **Infraestrutura, Segurança e Plataforma de Agentes (6 itens):** Application Load Balancer (ALB) como Agent Gateway (Preview), Agent Learning Platform para aprendizado contínuo em produção (Private Preview), Enterprise Frontier Safeguards (EFS) para modelos Claude (Private Preview), Neo4j Agent Knowledge Graphs no Gemini Enterprise, Managed Lustre no GKE com KV Cache distribuído (GA) e CodeMender v0.25.0/v0.26.0 (rastreamento `cm find --deep` e isolamento de sandbox);
    - **Dados, BigQuery & FinOps (3 itens):** Painel de Métricas de AI Developer Tools no Gemini Enterprise (GA), Document Intelligence nativo em SQL no BigQuery (`AI.PARSE_DOCUMENT` e `AI.CHUNK_DOCUMENT` em GA) e agregação semântica `AI.AGG()` em GA com `output_schema` e controle de orçamento de tokens;
    - **Gemini Enterprise App & Conectores (1 item):** Expansão massiva de conectores corporativos em GA (Gusto, Datadog, Mermaid Chart, Notion, Syntheia, Canvas LMS, Apollo.io, Mailchimp, Semrush, Bitly e CourtListener).
- **30/11/2026 (Edição 30/11/2026 - 6 novos lançamentos e Consolidação de 15 Semanas no `wiki_preview.html`):**
  - Adição do arquivo `novidades_google_ai_30-11-2026.md` com 6 novidades e atualização do `wiki_preview.html` (totalizando **231 novidades** em **15 semanas** e **103 itens em GA**):
    - **Modelos de IA:** Consolidação do Gemini 4 Neon no Top 3 do BenchLM (32% menor custo por tarefa e TTFT 50% mais rápido que o Carbon) e oficialização da variante Gemini 4 Neon for Cyber (`gemini-4-neon-cyber-permissive`) em GA via Fairwind Program;
    - **Infraestrutura e Plataforma de Agentes:** Modo Orchestrator (`gemini-pro-orchestrator`) e comando `/swarm` em GA no Google Antigravity Enterprise (alternância dinâmica Carbon + Neon/Hydrogen com 24% menos consumo de quota), CodeMender com suporte ao Gemini 4 Neon (`--model gemini-4-neon` em Public Preview) e Agentic Data Cloud com LMCache no Cloud Bigtable e Spanner Queues;
    - **FinOps:** Telemetria de Custos por Usuário (User Spend Analytics em Public Preview) no Console Google Cloud;
    - **Gemini Enterprise App & Conectores:** Workspace MCP Servers gerenciados, Workspace CLI e integração com Google Cloud Agent Gateway em GA (com DLP, VPC-SC e Principal Access Boundaries por chamada).
- **21/11/2026 (Edição 21/11/2026 - 34 novos lançamentos e Consolidação de 14 Semanas no `wiki_preview.html`):**
  - Adição do arquivo `novidades_google_ai_21-11-2026.md` com 34 novidades e atualização completa do `wiki_preview.html` (consolidando as edições de 26/10, 02/11, 09/11 e 21/11, totalizando **225 novidades** em **14 semanas** e **100 itens em GA**):
    - **Modelos de IA e Raciocínio (9 itens):** Gemini 4 Neon e Gemini 4 Neon for Cyber em GA (`gemini-4-neon`), Gemini 4 Hydrogen em GA (`gemini-4-hydrogen`, velocidade 2,5x e flat pricing), Gemini 4 Carbon e Carbon for Cyber em GA, Claude Fable 5.2 e Mythos 5.2, AlphaGenome sem allowlist no Model Garden (GA), AlphaGenome 2 (análise de DNA Single-Cell em Private Preview), DeepSeek-V4.1-Flash-1017 em Public Preview (MaaS, 1M context), Gemini 4 Hydrogen no AlphaEvolve (GA) e Gemini Decisions API (`gemini-decision-1`);
    - **Infraestrutura e Plataforma de Agentes (10 itens):** Gemini 4 Neon e Hydrogen em GA no Google Antigravity Enterprise (e status de governança do Orchestrator), governança unificada dos comandos `/teamwork` e `/swarm` no Console (GA), Deferred Tier para Autonomous Agent Scheduling (GA) e na Interactions API (GA) com 50% de desconto, Agent Gateway para GKE (Preview), Agent Gateway para Cloud Run zero-code (Preview), Agent Gateway Cross-Cloud (Public Preview), Memory Bank como recurso Top-Level (Public Preview), Skills no Agent Registry (GA) e protocolo A2UI 1.0 Open-Source Generative UI & SDKs (GA);
    - **Segurança e Governança (3 itens):** End-User Safety Identifier Labels (`safety_identifier` em GA), Governança Semântica Cross-Project Hub-and-Spoke (`AGENT_MANAGEMENT`) e Gemini 4 Hydrogen no CodeMender (Preview) + CodeMender v0.22.0 / v0.23.0 (GA);
    - **Gemini Enterprise App, Conectores e FinOps (9 itens):** Gemini 4 Neon e Hydrogen no App, Workflow Builder e AI Developer Tools (GA), criação de aplicações web interativas no Canvas (GA), Google Labs Stitch (Modo Live e MCP), Conector Unificado Microsoft 365 (USF em GA), 82 novos conectores corporativos de terceiros em GA, autenticação 3-Legged OAuth (3LO) com Agent Identity Auth Manager (GA), conectores Data Cloud (BigQuery e AlloyDB em Preview), limites de quota por usuário único / Quota Pool / Multiplier Cap no Antigravity (GA) e histórico/restauração de versões de Skills;
    - **Dados, Bancos de Dados e Infraestrutura para Agentes (3 itens):** AlloyDB Express em Public Preview (provisionamento PostgreSQL em <2s com scale-to-zero), Cloud Storage Object Enrichments em Preview e capacidades agênticas no Cloud Composer 3 + Managed Service for Apache Spark 4.0 em GA.
- **09/11/2026 (Edição 09/11/2026 - 19 novos lançamentos):**
  - Adição do arquivo `novidades_google_ai_09-11-2026.md` com 19 novidades:
    - **Modelos de IA:** Gemini Omni 1.2 Flash em GA (`gemini-omni-1.2-flash`), Interactions API com decodificação estendida (Long Decodes de até 1.048.576 tokens) para Gemini 4 Argon (GA) e Tool Retrieval (EAP), AlphaGenome (`alphagenome-004`) com streaming unificado gRPC/HTTP/2 (GA) e implantação de modelos ajustados Gemini 3.x em endpoints globais via `models:copy` (GA);
    - **Infraestrutura e Plataforma de Agentes:** Interface dedicada do Memory Bank no Console Google Cloud, Throughput Provisionado para modelos com ajuste fino supervisionado (GA), CodeMender v0.18.0 com limites de segurança em sessões `cm verify` e benchmark aberto Physical-Engineering's Last Exam (PLE) em parceria com a Mercor;
    - **Dados, Inteligência Documental e Análise Agêntica:** Funções SQL nativas `AI.PARSE_DOCUMENT` e `AI.CHUNK_DOCUMENT` no BigQuery (GA), agregação semântica em escala com `AI.AGG` no BigQuery, previsões zero-shot no Pandas com o acessador `.bigquery` do BigFrames e avanços no Agentic Data Cloud (System of Action com Spanner, AlloyDB e BigQuery);
    - **Conectores e Integrações (Gemini Enterprise App):** Conector de armazenamento de dados Adobe (Public Preview) e Conector Federado para Salesforce CRM em GA;
    - **Gestão de IA, FinOps e Governança:** Controle de disponibilidade de modelos por política organizacional de localização de recursos (`Resource Location Policies`), créditos pré-pagos para assinaturas Pay-as-you-go e excedentes (GA), comutação de equipes no app móvel, atualização do modelo de geração de vídeo para Gemini Omni 1.2 Flash (GA) e cronograma de transição das licenças integradas do Gemini Code Assist (vigência até 31/03/2027).
- **02/11/2026 (Edição 02/11/2026 - 13 novos lançamentos):**
  - Adição do arquivo `novidades_google_ai_02-11-2026.md` com 13 novidades:
    - **Modelos de IA:** Gemini 4 Carbon (Frontier Model para cibersegurança e raciocínio de longo alcance, 1º lugar no Artificial Analysis Intelligence Index v5.0), Gemini Robotics ER 2 (Preview), xAI Grok 4.7 (GA) e Gemini 3.8 Flash TTS / Flash-Lite TTS (GA);
    - **Infraestrutura e Plataforma de Agentes:** Antigravity Plugin Marketplace (`plugin.json`) e ferramenta de Computer Use em GA com governança Human-in-the-Loop (`configurableComputerUseToolSafetyPolicies`);
    - **Segurança e Governança:** Ambient Quality Agent (AQuA) para observabilidade contínua e diagnóstico de causa-raiz de agentes em produção;
    - **Gemini Enterprise App, Conectores e FinOps:** Gemini Notebook Enterprise Visual Refresh (GA), parceria estratégica ServiceNow Action Fabric e Google Cloud, Workspace Connectors v2 baseados em rMCP (ações no Docs, Sheets e Slides), conectividade VPC e egress com IP estático para servidores MCP customizados (GA), recursos de FinOps e previsão orçamentária no painel administrativo e confirmação da descontinuação do Gemini 3.6 Flash em 19/11/2026.
- **26/10/2026 (Edição 26/10/2026 - 12 novos lançamentos):**
  - Adição do arquivo `novidades_google_ai_26-10-2026.md` com 12 novidades:
    - **Modelos de IA:** Modelos OpenAI nativos no Google Cloud (`GPT-6 Astra`, `GPT-6.1 Sol` e `GPT-6 Luna` em Private Preview), Claude Models no Google Cloud gerenciados pela Anthropic (`claude.googleapis.com` em GA), Gemini 3.5 Transcribe ASR em tempo real e lote (GA) e Gemini 4 Argon em regiões com Data Residency Zero (DRZ);
    - **Infraestrutura e Plataforma de Agentes:** Virtualização aninhada (`/dev/kvm`) no GKE Autopilot e Custom Compute Classes (GA) e CodeMender v0.16.0 com varredura profunda padrão (`cm find --deep`) e diagnóstico de saúde (`cm health`) em GA;
    - **Gemini Enterprise App, Conectores, Gestão e CX:** Data Cloud Connectors 1P via MCP para BigQuery, Spanner, Cloud SQL e AlloyDB (Preview), BigQuery Conversational Analytics (GA), limites de cota por usuário único (GA), suporte ao Antigravity Enterprise Gateway (GA), Gemini 4 Argon como modelo padrão no AlphaEvolve e evolução do Gemini for Customer Experience (CX Agent Studio).
- **19/10/2026 (Edição 19/10/2026 e Consolidação de 10 Semanas):**
  - Adição do arquivo `novidades_google_ai_19-10-2026.md` com 11 novos lançamentos:
    - Gemini 4 Argon (GA) e Gemini 4 Argon Cyber Permissive (GA);
    - Priority PayGo para Gemini Nano Banana 2.1 (GA);
    - DeepSeek-V4.1-Flash gerenciado no Model Garden (Public Preview);
    - TimesFM 3.0 para previsão multivariada no BigQuery via `AI.FORECAST`;
    - K8s Bridge open source para GKE (integração Slurm Operator + Kueue);
    - Gemini 4 Argon no AlphaEvolve e CodeMender 0.14/0.15 com SARIF 2.1.0;
    - Claude Opus 5.5 e Claude Sonnet 5.5 no seletor web do Gemini Enterprise (GA);
    - Gemini 4 Argon no Web App, Mobile e ferramentas corporativas;
    - Chips de citação para fontes MCP customizadas via REST API;
    - Novos conectores para Confluence/Jira Data Center, Salesforce, MS Teams e Notion;
    - Google Flow for Enterprise no Private Preview.
  - Atualização do visualizador `wiki_preview.html` abrangendo as **10 edições semanais** e **147 novidades catalogadas**.
  - Recálculo dos KPIs: 61 itens em GA, 46 modelos e 10 semanas.
- **12/10/2026 (Consolidação Multi-Edições - 136 Itens):**
  - Incorporação dos arquivos semanais de julho a outubro de 2026.
  - Implementação dos filtros combinados por semana e categorias técnicas.
- **04/10/2026 (Lançamento Inicial):**
  - Criação da interface interativa da Wiki (`wiki_preview.html`).
