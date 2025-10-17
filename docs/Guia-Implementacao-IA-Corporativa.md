
# Guia de Implementação — IA Corporativa com Azure OpenAI (RAG) + Power Apps

**Versão:** 1.0  
**Data:** 2025-10-17

Este pacote entrega um caminho prático para criar uma IA corporativa que responde perguntas sobre a empresa, evolui com dados internos e é disponibilizada dentro de um **Power Apps (Canvas)**.

---

## 1. Arquitetura de Referência

- **Orquestração/Modelos:** Azure AI Foundry com **Azure OpenAI** (Chat Completions, Embeddings). [1]
- **RAG (grounding):** **Azure AI Search** (indexação, vetores, busca semântica/híbrida). [3]
- **On Your Data:** Conexão gerenciada entre OpenAI e Search com parâmetros de consulta e citações. [2]
- **Front-end:** Power Apps (Canvas) via **Copilot Studio** *ou* via **Custom Connector/HTTP**. [4][5][6]
- **Identidade & Acesso:** Microsoft Entra ID (SSO, RBAC). [10]

Fluxo resumido: Power Apps → Azure OpenAI (On Your Data) → Azure AI Search → Resposta com citações → Telemetria.

---

## 2. Provisionamento (Resumo)
1. Criar recursos no Azure: **Azure AI Foundry + Azure OpenAI**, **Azure AI Search**, **Storage**, **Key Vault**. [1][3]
2. Organizar grupos e permissões no **Entra ID** (princípio do menor privilégio). [10]
3. Preparar documentos (FAQs, políticas, organograma) em SharePoint/OneDrive/Blob; normalizar em texto/markdown/PDF.

> Dica: Use o *playground* do Foundry para testar seu deployment e exportar o payload de exemplo. [1]

---

## 3. Indexação no Azure AI Search

1. **Modelagem**: crie um índice com campos `content`, `vector`, `source_url`, `area`, `security_tag`, `updated_at`.  
2. **Vetorização**: use *Azure OpenAI Embedding skill* no pipeline de indexação ou Gere embeddings na ingestão. [3]
3. **Híbrido**: habilite consulta híbrida (vetor + semântica) e ajuste `strictness`, `top_n_documents`. [2][3]

Arquivos deste pacote:
- `azure-search/index.schema.json` — Exemplo de esquema de índice (com vetor).  
- `observabilidade/Avaliacao-Checklist.md` — Métricas e avaliação.

---

## 4. Conexão On Your Data (Azure OpenAI)

Use a API **Chat Completions** com `data_sources` → `type = azure_search` apontando para seu serviço/índice. [2]

Neste pacote:
- `payloads/azure-openai-on-your-data-chat.json` — Payload completo.
- `payloads/azure-openai-on-your-data-chat-min.json` — Payload mínimo.

> Atenção às **versões de API**: 2024 introduziu rota e nomes snake_case. Validate antes do Go‑Live. [2]

---

## 5. Colocando no Power Apps

### Opção A — Embutir um **Copilot** (Copilot Studio)
1. Crie e publique o Copilot no **Copilot Studio** no mesmo ambiente do app.  
2. No Canvas App, habilite o **App Copilot** / controle **Copilot** e selecione seu bot. [4]

**Quando usar:** menor esforço, experiência nativa de chat.

### Opção B — **Custom Connector/HTTP**
1. Use o **Azure OpenAI (Preview) Connector** *ou* crie um **Custom Connector** para o endpoint do Azure OpenAI. [5]  
2. No **Power Automate**, crie um flow com **HTTP action** chamando o `chat/completions` e retorne a resposta ao app. [6]
3. No Canvas App, chame o flow via Power Fx. Exemplo em `samples/powerapps-call-flow.fx.txt`.

Arquivos deste pacote:
- `payloads/custom-connector-openapi.json` — Esqueleto OpenAPI para Custom Connector.  
- `payloads/power-automate-http-headers.json` e `payloads/power-automate-http-body.json` — exemplos.

---

## 6. Segurança, Governança e Limites

- **Identidade:** Microsoft Entra ID para SSO/roles, sem mudança de SDKs apesar do rename Azure AD → Entra ID. [10]
- **Power Platform:** observar limites de **requests/dia**, throttling de conectores e limites de flows. [7][8][9]
- **Dataverse (se usar):** roles/buckets, princípio do menor privilégio. [11]
- **Chaves/Segredos:** preferir **Identidade Gerenciada**; segredos no **Key Vault**.

---

## 7. Responsible AI (RAI)
Aplicar o ciclo **Identificar → Medir → Mitigar → Operar**: conteúdo seguro, *prompting* defensivo, avaliações e *red teaming*. [12]

Arquivos deste pacote:
- `samples/prompt-system.txt` — Prompt “sistema” com instruções e estilo da IA.  
- `observabilidade/Avaliacao-Checklist.md` — Itens de teste e métricas.

---

## 8. Deploy Simplificado (Passo a Passo)

1. **Criar índice**: publique `azure-search/index.schema.json` (ajuste nomes/recursos). [3]
2. **Popular índice**: suba documentos para Blob/SharePoint e use indexer (Import/vectorize ou pipeline custom). [3]
3. **Criar deployment** no Azure OpenAI (gpt‑4o‑mini ou similar) e conectar **On Your Data** ao índice. [1][2]
4. **Testar payload**: `payloads/azure-openai-on-your-data-chat.json` via HTTP (Postman/Flow). [2][6]
5. **Escolher front‑end** (A ou B) e publicar o **Power Apps**. [4][5]
6. **Habilitar logs/observabilidade** no Foundry e monitorar custos/latência. [1]

---

## 9. Checklist de Go‑Live
- [ ] DLP no Power Platform e escopo de conectores. [9]
- [ ] RBAC/Grupos no Entra ID, princípio do menor privilégio. [10]
- [ ] PII/privacidade nos logs; retenção definida.  
- [ ] Métricas de qualidade (grounding, alucinação, P95). [12]
- [ ] Runbooks de incidentes e rollback.  

---

## Referências
[1] **Azure AI Foundry** (documentação/portal, endpoints de inferência unificados).  
https://learn.microsoft.com/en-us/azure/ai-foundry/  
https://learn.microsoft.com/en-us/azure/ai-foundry/foundry-models/concepts/endpoints

[2] **Azure OpenAI On Your Data** — API Reference (mudanças 2024/2025).  
https://learn.microsoft.com/en-us/azure/ai-foundry/openai/references/on-your-data

[3] **Azure AI Search** — docs gerais e vetores/índices.  
https://learn.microsoft.com/en-us/azure/search/

[4] **Power Apps** — Adicionar **custom Copilot** ao Canvas App.  
https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/add-custom-copilot

[5] **Azure OpenAI — Conector Power Platform**.  
https://learn.microsoft.com/en-in/connectors/azureopenai/

[6] **Power Automate** — Exemplo prático chamando Azure OpenAI por HTTP.  
https://www.matthewdevaney.com/how-to-use-power-automate-azure-openai-gpt-models/

[7] **Power Platform** — Request limits & allocations.  
https://learn.microsoft.com/en-us/power-platform/admin/api-request-limits-allocations

[8] **Power Automate** — Throttling/limites de plataforma.  
https://learn.microsoft.com/en-us/power-automate/guidance/coding-guidelines/understand-limits

[9] **Flows** — Limites de ações, aninhamento e performance profile.  
https://learn.microsoft.com/en-us/power-automate/limits-and-config

[10] **Microsoft Entra ID** — rename Azure AD e implicações.  
https://learn.microsoft.com/en-us/entra/fundamentals/new-name

[11] **Dataverse** — Segurança baseada em papéis.  
https://learn.microsoft.com/en-us/power-platform/admin/wp-security-cds

[12] **Responsible AI** — Azure OpenAI: identificar, medir, mitigar, operar.  
https://learn.microsoft.com/en-us/azure/ai-foundry/responsible-ai/openai/overview
