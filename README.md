# N8N_Chatbot — RAG AI Chatbot for PC Parts Search

A Retrieval-Augmented Generation (RAG) AI chatbot workflow built in **n8n** that answers customer questions about PC parts using **OpenAI** and a **Supabase Vector Store**, exposed via HTTP Webhook.

---

## 🧩 Workflow Architecture

```mermaid
flowchart LR
    User["Client / Frontend"] -->|HTTP Request| WH["Webhook"]
    WH --> Agent["AI Agent"]
    Agent <--> LLM["OpenAI Chat Model"]
    Agent <--> Mem["Simple Memory (Buffer Window)"]
    Agent <--> VS["Supabase Vector Store (search_pc_parts)"]
    VS <--> Emb["OpenAI Embeddings"]
    Agent --> Resp["Respond to Webhook"]
    Resp -->|JSON Response| User
```

### Nodes Included (`rag-pc-parts-chatbot.json`)
1. **Webhook** — Receives incoming user queries over HTTP.
2. **AI Agent** — Orchestrates tool usage, conversational memory, and LLM responses.
3. **OpenAI Chat Model** — Generates context-aware replies.
4. **Simple Memory (`memoryBufferWindow`)** — Retains recent conversation history.
5. **Supabase Vector Store (`search_pc_parts`)** — Searches PC parts embeddings stored in Supabase (`pgvector`).
6. **Embeddings OpenAI** — Embeds user search queries for semantic similarity lookup.
7. **Respond to Webhook** — Returns the chatbot response back to the calling application.

---

## 🚀 Setup & Import Guide

### Prerequisites
- An **n8n** instance (n8n Cloud or self-hosted)
- **OpenAI API** key
- **Supabase** project with `pgvector` enabled and a PC parts documents/embeddings table & match function configured

### How to Import
1. Download `rag-pc-parts-chatbot.json` from this repository.
2. In n8n, create a new workflow and open the workflow menu → **Import from File...**.
3. Select `rag-pc-parts-chatbot.json`.
4. Configure your credentials on the nodes:
   - **OpenAI API** credentials on `OpenAI Chat Model` and `Embeddings OpenAI1`
   - **Supabase API** credentials on `search_pc_parts` (and verify the table/function name matches your Supabase schema)
5. Activate the workflow and send a request to the generated Webhook URL.

---

## 📄 License
This project is licensed under the [MIT License](LICENSE).
