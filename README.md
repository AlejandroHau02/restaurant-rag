# 🌿 Restaurant RAG — Agente de IA para Negocios Locales

Un agente conversacional con **RAG (Retrieval-Augmented Generation)** que responde preguntas sobre el menú de un restaurante usando sus propios documentos como fuente de verdad. Sin alucinaciones. Sin API keys de pago. Corre 100% local.

---

## Demo

![Demo del chat](./demo.gif)

> El usuario pregunta sobre precios, horarios o platillos. El agente busca en la base de datos vectorial y responde con información real del menú.

---

## Stack

| Capa | Tecnología |
|---|---|
| Orquestación | [n8n](https://n8n.io) (self-hosted, Docker) |
| Embeddings | [Ollama](https://ollama.com) + `nomic-embed-text` |
| LLM | [Ollama](https://ollama.com) + `llama3.2` |
| Vector DB | [Supabase](https://supabase.com) + `pgvector` |
| Frontend | HTML / CSS / JavaScript vanilla |

Todo corre localmente. Costo de operación: **$0**.

---

## Arquitectura

```
┌─────────────────────────────────────────┐
│           FASE 1 — INGESTA              │
│                                         │
│  Documento (menú)                       │
│       ↓                                 │
│  n8n divide en chunks                   │
│       ↓                                 │
│  Ollama genera embeddings               │
│       ↓                                 │
│  Supabase guarda chunk + vector         │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│           FASE 2 — CHAT                 │
│                                         │
│  Usuario pregunta                       │
│       ↓                                 │
│  Ollama convierte pregunta a vector     │
│       ↓                                 │
│  Supabase busca los 3 chunks más        │
│  similares (búsqueda semántica)         │
│       ↓                                 │
│  Ollama responde con ese contexto       │
│       ↓                                 │
│  Respuesta al frontend                  │
└─────────────────────────────────────────┘
```

---

## Requisitos previos

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Ollama](https://ollama.com/download)
- Cuenta gratuita en [Supabase](https://supabase.com)

---

## Instalación

### 1. Levantar n8n

```bash
docker run -it --rm --name n8n -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  -e NODE_FUNCTION_ALLOW_BUILTIN=https,http \
  -e NODE_FUNCTION_ALLOW_EXTERNAL=* \
  n8nio/n8n
```

Accede en `http://localhost:5678`

### 2. Descargar modelos de Ollama

```bash
ollama pull nomic-embed-text   # embeddings
ollama pull llama3.2           # chat
```

Verifica que Ollama esté corriendo en `http://localhost:11434`

### 3. Configurar Supabase

En **SQL Editor** de tu proyecto Supabase, corre:

```sql
create extension if not exists vector;

create table documents (
  id bigserial primary key,
  content text,
  embedding vector(768),
  metadata jsonb
);

create or replace function match_documents (
  query_embedding vector(768),
  match_count int default 5
)
returns table (
  id bigint,
  content text,
  metadata jsonb,
  similarity float
)
language plpgsql
as $$
begin
  return query
  select
    documents.id,
    documents.content,
    documents.metadata,
    1 - (documents.embedding <=> query_embedding) as similarity
  from documents
  order by documents.embedding <=> query_embedding
  limit match_count;
end;
$$;

alter table documents disable row level security;
```

---

## Workflows en n8n

> ⚠️ Los workflows exportados usan placeholders.
> Reemplaza TU_SUPABASE_URL y TU_SUPABASE_ANON_KEY
> con tus credenciales antes de importar en n8n.

### Workflow 1 — Ingesta de menú

Recibe un `POST /webhook/ingest` con el siguiente body:

```json
{
  "menu": "ENTRADAS: Ensalada caprese $85. Sopa del día $70..."
}
```

**Nodos:**
1. `Webhook` — recibe el menú vía POST
2. `Code` — divide el texto en chunks de 500 caracteres
3. `HTTP Request` — genera embeddings con Ollama (`nomic-embed-text`)
4. `Code` — guarda chunk + embedding en Supabase vía HTTPS

### Workflow 2 — Chat RAG

Recibe un `POST /webhook/chat` con:

```json
{
  "question": "¿Cuánto cuesta el café americano?"
}
```

**Nodos:**
1. `Webhook` — recibe la pregunta
2. `Code` — extrae el campo `question`
3. `Code` — genera embedding, busca en Supabase y llama a Ollama
4. Responde con `{ "answer": "El café americano cuesta $35." }`

---

## Uso

### Ingestar el menú

```powershell
Invoke-WebRequest -Uri "http://localhost:5678/webhook/ingest" `
  -Method POST `
  -ContentType "application/json" `
  -Body '{"menu": "tu menú aquí"}' `
  -UseBasicParsing
```

### Abrir el frontend

Abre `index.html` directamente en el navegador. El chat se conecta automáticamente al webhook de n8n.

---

## Estructura del proyecto

```
restaurant-rag/
├── index.html          # Frontend del chat
├── README.md           # Este archivo
└── workflows/
    ├── 01-ingesta.json # Exportar desde n8n
    └── 02-chat.json    # Exportar desde n8n
```

---

## Ideas de expansión

- [ ] Convertir el frontend a React + Vite
- [ ] Subir el frontend a Vercel
- [ ] Conectar con WhatsApp Business API
- [ ] Panel de administración para subir documentos en PDF
- [ ] Soporte multi-negocio (un agente por restaurante)
- [ ] Historial de conversación con memoria

---

## Lo que aprendí construyendo esto

- Cómo funciona RAG a nivel técnico: embeddings, búsqueda vectorial, construcción de prompts con contexto
- Orquestación de flujos de IA con n8n sin servidor propio
- Uso de pgvector en Supabase para búsqueda semántica
- Modelos locales con Ollama como alternativa gratuita a OpenAI

---

## Autor

**Jose Alejandro Hau Cervantes**  
Fullstack AI-first Developer  
[GitHub](https://github.com/AlejandroHau02)
