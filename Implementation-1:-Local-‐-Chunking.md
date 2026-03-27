### Overview 
Instead of cutting strictly by character count, we look for the nearest **space** or **newline**. This ensures that the semantic meaning of each block is preserved as much as possible.

Speaking specifically about the implementation (`TextChunker`), when you ingest a large file (e.g., `Server_Manual.txt`), Qdrant will store perhaps 50 different "points" (chunks). In `UpsertDocumentAsync` method, the **Payload** work as expected.

By saving the `source_file` and `chunk_index` in the payload, you enable a feature called **Citations**. When the AI answers, you can eventually program it to say:

> "_To restart the service, use 'sudo systemctl'. (Source: Server_Manual.txt, Section 4)_"

### Technical Summary of the "Chunked" Pipeline
1.  **Read**: Load the entire text file into memory.
2.  **Split**: Generate a list of overlapping strings using the `TextChunker`.
3.  **Embed**: For **each** string, call Ollama's `/api/embeddings`.
4.  **Upsert**: Push each vector + text + metadata into Qdrant.
5.  **Search**: When a user asks a question, Qdrant finds the most relevant _chunks_, even if they come from different parts of the document.