### The Architectural Shift: Amazon Bedrock

In Bedrock, you'll likely use **Claude 3 (Sonnet or Haiku)** for the Chat and **Titan v2** or **Cohere** for the Embeddings.
| **Component** | **Local (Ollama)** | **Cloud (AWS Bedrock)** |
|--|--|--|
| **Model ID** | `llama3` | `anthropic.claze-3-haiku-20240307-v1:0` |
| **Auth** | None (Localhost) | IAM Roles / Access Keys |
| **Payload** | Ollama JSON | Bedrock Converse API JSON |

### Handling the "Hash-Check" Logic in AWS

Your deduplication logic (SHA-256) remains exactly the same! The C# code that calculates the hash doesn't care if the AI is local or in the cloud.

**The workflow remains "Hybrid":**
1.  **Local:** `FileSystemWatcher` detects file.
2.  **Local:** Calculate SHA-256 Hash.
3.  **Local/Cloud:** Check **Qdrant** (which can still be your local Docker container) for the hash.
4.  **Cloud:** If new, send chunks to **Bedrock** for embeddings and save to Qdrant.
    
### The Interaction Workflow
The communication follows a specific sequence depending on whether you are **Ingesting** data or **Querying** it.
#### A. Ingestion Workflow (The "Write" Path)
This is triggered by the `FileSystemWatcher` when a file is dropped into the bucket.
1.  **File System → C# App**: OS triggers a "File Created" event.
2.  **C# App → Local File**: The App reads the file and calculates the **SHA-256 Hash**.
3.  **C# App → Qdrant**: A "Scroll" request checks if the Hash already exists in the metadata.
4.  **C# App → AWS Bedrock (Titan)**: If the hash is new, text chunks are sent to the **Titan Embedding Model** via the AWS SDK.
5.  **AWS → C# App**: Bedrock returns a 1024 or 1536-dimensional vector for each chunk.
6.  **C# App → Qdrant**: The App pushes the Vector + Text + Filename + Hash into a Qdrant collection.
    

#### B. RAG Query Workflow (The "Read" Path)

This is triggered when you type a question in your console.
1.  **User → C# App**: User asks "What is Error E405?".
2.  **C# App → AWS Bedrock (Titan)**: The question itself is converted into a vector (Embedding).
3.  **C# App → Qdrant**: The question vector is sent to Qdrant for a **Similarity Search**.
4.  **Qdrant → C# App**: Qdrant returns the Top 3 most relevant text chunks (The Context).
5.  **C# App → AWS Bedrock (Claude 3)**: The App constructs a "Grounded Prompt" (Context + Question) and sends it to the **Claude 3 Model**.
6.  **AWS → C# App**: Claude returns a natural language response with citations.