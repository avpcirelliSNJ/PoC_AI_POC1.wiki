The goal now is to build a system that is reliable, traceable, and handles complex data types (a real-world scenario).

### Technical Summary: Where we are vs. Where we are going

 
| Feature | Status | Next Level |
|--|--|--|
| **Data Input** | Manual/Single File | **Automated Folder Ingestion** |
| **Search**| Pure Semantic| **Filtered/Hybrid Search**|
| **Response**| Plain Text| **Evidence-Based (with Citations)**|


## The "Citations & Sources" UI

Currently, the AI gives you an answer, but you don't know _exactly_ where it found the info. We can modify the retrieval logic so the AI says:

> "According to the **SkyWatch-DB Manual (Chunk 6)**, Error E405 is caused by a full Write-Ahead Log (WAL)."

-   **Concept:** Metadata Injection.
-   **Goal:** Build trust with the user by proving the answer isn't a "hallucination."
-   **Code**: Cfr: _PoC01.Impl01.Query02_
    

### 1. The Strategy: Metadata Injection

To make this work, we need to pass the metadata (Filename and Chunk ID) all the way from Qdrant to the LLM's prompt.

**The flow:**
1.  **Retrieve:** Qdrant returns the top 3 chunks.
2.  **Format:** We build a context string that looks like this:

    `[Source: manual.txt, Chunk 1]: "SkyWatch-DB requires 8GB RAM..."` `[Source: manual.txt, Chunk 4]: "Error E405 means the WAL is full..."`
    
3.  **Instruct:** We tell Llama 3: _"Use the provided sources to answer. Always mention which source you are using."_
    

----------

### 2. Update the Retrieval Logic

In your `GetRAGAnswerAsync`, we need to change how we build the `context` variable. Instead of just joining text, we wrap it in its metadata.

    // Inside your Search/Query method: 
    var retrievedChunks = searchData.Result.Select(r => { var text = r.Payload["text"].GetString(); 
	var source = r.Payload.ContainsKey("source") ? r.Payload["source"].GetString() : "Unknown"; 
	return $"[DOCUMENT: {source}] << {text} >>"; }); 
	string context = string.Join("\n\n", retrievedChunks);
    

### 3. The "System Prompt" Engineering

We need to give Llama 3 a very specific set of instructions (The System Message) to force it to be an honest researcher.

    var systemPrompt = @"You are a professional technical assistant. Answer the user's question using ONLY the provided context. If the answer isn't in the context, say you don't know. When you provide an answer, cite the [DOCUMENT: name] used at the end of the sentence."; 
    var userPrompt = $@"CONTEXT: {context} QUESTION: {query}"; 
    // Now send this to Ollama`

----------

### 4. Let's Test the "Truthfulness"
Once you update your code with this logic, try to "trick" the AI.
**Test A (The Precision Test):**
-   _Question:_ "What is the error code for Heartbeat Timeout and which document says so?"
-   _Expected Result:_ "The error code is E102 [DOCUMENT: manual.txt]."
    
**Test B (The Out-of-Bounds Test):**
-   _Question:_ "What is the capital of France?"
-   _Expected Result:_ "I am sorry, but that information is not available in the provided technical documentation." (This proves your RAG is "Grounded").
    

----------

## The "Multi-Document" Manager

Real companies don't have one `.txt` file; they have folders full of PDFs, Markdown, and Word docs.
-   **Concept:** Directory Watching & File Parsing.
-   **Goal:** Create a service that "watches" a folder. When you drop a new file in, it automatically chunks it and updates Qdrant without you restarting the program.
    

### The Strategy: The "Watcher" Pattern

We will use the .NET `FileSystemWatcher` class. This is a built-in tool that listens to OS-level events (Created, Changed, Deleted) in a specific directory.

**The Workflow:**
1.  **Monitor:** The application "watches" a folder called `./ingest_bucket`.
2.  **Trigger:** When a `.txt` file is dropped in, an event fires.
3.  **Process:** The system reads the file, runs the `TextChunker`, and pushes to Qdrant.
4.  **Archive:** (Optional) The file is moved to a `./processed` folder so it isn't indexed twice.
    
----------

### Implementation: The `DocumentWatcher` Class
Here is how you can set up the listener. This runs on a background thread so your Chat interface stays responsive.

### Critical "Architect" Considerations
-   **The File Lock Issue:** When a file is "Created," the OS might still be writing data to it. If your code tries to read it immediately, it will throw an `IOException`. That's why we added a small `Task.Delay`.
-   **The "Already Indexed" Problem:** If you restart your app, the `FileSystemWatcher` won't "see" old files.    
    -   **Pro Tip:** At startup, your `DocumentManager` should probably do a "Sync" (loop through all existing files in the folder and check if they are already in Qdrant).
-   **Scaling to PDF/Word:** To make this a real product, you'll eventually want to replace `File.ReadAllText` with a library like **PdfPig** or **DocumentFormat.OpenXml**.
    

### The "Fingerprint" (Hashing)
For manage The "Already Indexed" Problem”, instead of just checking the filename (which can change), we calculate a **SHA-256 Hash** of the file's content. This is the file's unique digital fingerprint.

-   **Logic:** Before chunking, you generate a Hash. You store this Hash in Qdrant's payload for every chunk of that file.
-   **Check:** Before ingesting a new file, you ask Qdrant: _"Do you already have any points with this Hash?"_
    
For this check to work, your **Upsert** (where you save the chunks) **must** now include the `file_hash` in the payload.

When you build your JSON for the `PUT /points` call, ensure it looks like this:

    { "points": 
	    [ 
		    { "id": "...", "vector": [...], 
		      "payload": 
			      { "text": "The content of the chunk...", 
			         "source": "manual.txt", 
			          "file_hash": "6f5902ac..." // <-- DO NOT FORGET THIS } 
			      } 
			 ]
		}

----------

## Semantic Filtering (Hybrid Search)

Sometimes semantic search is _too_ smart. If you ask about "Version 4.2," the vector might be similar to "Version 4.1." We can implement **Filters**.

-   **Concept:** Using Qdrant Payload Filters.
-   **Goal:** Allow the user to say: "Search only in the _Security_ manual" or "Only look at documents from _2026_."
_TODO_