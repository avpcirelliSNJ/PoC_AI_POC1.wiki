# PoC 1: RAG

# Description

**Scenario**: A system that answers technical questions based solely on your personal or company internal documentation (PDF, Wiki, logs).

The solution proposes different implementations in relation to the possibilities of the available resources. So we have one implementation with local resources, others with cloud resources.

Of course, all implementations share a common logical interface and entities.

Schematizing:

- **Local Components**: \* Docker: Container with Qdrant (Vector Database).
- **.NET Code**: An API that reads files, chunks them, and sends them to an embedding model.
- **AWS Components**: \* Amazon Bedrock on Claude 3 Haiku: This is the cheapest and fastest model. It costs fractions of a cent per query.

# Logical Architecture (Blocks)

- The architecture is divided into two pipelines: **Ingestion** (data preparation) and **Retrieval** (querying).
- Abstraction, decoupling and strategy "local-first ": the goal is to define AI service contracts regardless of the supplier or platform. For instance, IN transition to Bedrock, you will only need to inject new implementation without change on Web App or Client Logic (unless some specific configuration is present)

## A. Ingestion Pipeline (One-time or Batch)

**Document Source**: Your PDFs or texts stored locally.

**Chunking (.NET)**: A C# service divides documents into small chunks (e.g., 500 characters with an overlap of 50).

**Embedding Model**: Each chunk is sent to an "Embedding" model (transforms the text into a vector of numbers).

- **Local Option:** Ollama with the mxbai-embed-large model.
- **AWS Option**: Amazon Bedrock with the Titan Text Embeddings v2 model.

**Vector Store (Docker) (local)**: The vectors are stored in a vector database ( Qdrant) along with the original text.

## B. Retrieval Pipeline (Real-time)

**User Query**: The user asks a question (e.g., "How do I configure the gateway for project X?").

**Vector Search**: The query is transformed into a vector, and the database searches for the 3-5 most similar document pieces.

**Augmented Prompt**: Build a prompt for the LLM: "Use this information: \[Pieces found by the DB\] to answer this question: \[User question\]."

**LLM Generation**: The LLM generates the answer based only on the context provided.

# 1\. Implementation: Only Local Resources

**Docker Container:**

- qdrant/qdrant: Lightweight vector database with an excellent web interface (port 6333).
- ollama/ollama: For running models locally.

# 2\. Implementation: AWS Resources (Cloud)

**AWS Resources (Low Cost)**

- **IAM**: A user with an AmazonBedrockFullAccess policy.
- **Bedrock Models** (console enabled):
  - Titan Text Embeddings v2 (for search).
  - Claude 3 Haiku (for generation: it's the cheapest overall, ideal for PoCs).

# Common Elements

**Required Software Components (.NET Stack)**

**IDE**: VS Code or Visual Studio

To implement this PoC in .NET 8,

- **AWS Bedrock Sdk:** the primary sdk used for communicate with AWS resources
- **Microsoft.SemanticKernel**: This is the core SDK. It manages connectors to Bedrock, vector databases, and agent logic.Used for a secondary option for the cloud implementation
- **iTextSharp** / PDFPig: To extract text from PDF files.
