
# Overview
## Conceptual Map of Components
The system is based on a three-pillar architecture (Client, Vector Store, LLM Engine) that communicate exclusively via standard REST/HTTP protocols.
 
**Orchestrator** : It manages the logical flow, data transformation and coordination between services.
Technical Role: .NET 8 (Console App)

**Vector Database**: It stores corporate knowledge in the form of vectors and metadata. It manages semantic search.
Technical Role: **Qdrant** (Docker)

**AI Engine**: It runs the heavy models: the Embedding one (for vectors) and the Chat one (Llama 3).
Technical Role: **Ollama** (Docker)


## Logic Flow: RAG (Retrieval-Augmented Generation)

RAG's logic breaks the "static knowledge" paradigm of AI. Instead of training the model on your data (expensive and slow), you provide it with the data at the time of the query.

### Fase A: Ingestion (Writing)
1.  **Vectorization**: The raw text is sent to Ollama (_mxbai-embed-large_). A 1024-dimensional vector is returned.
2.  **Storage**: The vector, along with the original text (payload), is stored in Qdrant. The vector is used for searching, and the payload is used for the response.
    

### Fase B: Retrieval & Augmentation (Reading)

1.  **Question**: The user asks a question (e.g., "How do I restart the server?").
2.  **Conversion**: The question is transformed into a vector (same embedding model).
3.  **Lookup**: Qdrant compares the question vector with those in the database using Cosine Similarity and returns the most similar fragments.
4.  **Generation**: The found fragments are inserted into an enriched prompt (Context) and sent to the LLM (Llama 3).
    

----------

# Implementation

## Local Infrastructure Configuration (Docker Desktop)

Create a directory for the project and create file `docker-compose.yml`. We will use **Qdrant** as Vector DB and **Ollama** as inference engine (LLM + Embedding).

**YAML**

`services: qdrant: image: qdrant/qdrant:latest container_name: qdrant_local ports: - "6333:6333" # API REST - "6334:6334" # gRPC volumes: - ./qdrant_data:/qdrant/storage ollama: image: ollama/ollama:latest container_name: ollama_local ports: - "11434:11434" volumes: - ./ollama_data:/root/.ollama`

**Cmd to execute in terminal:**

1.  `docker-compose up -d`
2.  `docker exec -it ollama_local ollama pull llama3` (the "brain" )
3.  `docker exec -it ollama_local ollama pull mxbai-embed-large` (the model to transform the file content to vectors )
    
----------

## Workflow 

### Step A: Ingestion (Upload PDF)
In the MVC controller, you receive the file, read it (with PdfPig), and for each block of text:
1.  Call`_aiService.GenerateEmbeddingAsync(text)`.
2.  save the vector and the text in **Qdrant** using the client Qdrant writed in .NET .
    
### Step B: Il Prompt
When the user writes a question:
1.  Generate the question embedding.
2.  Query Qdrant to find the most similar texts (Vector Search).
3.  Compose the "augmented" prompt (RAG).
4.  call`_aiService.GetAnswerAsync(prompt, context)`.