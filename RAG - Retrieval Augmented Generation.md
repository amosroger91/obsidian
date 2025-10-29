
Recently Brendan noticed that even after he provided his LLM with a large PDF, the answers seemed hallucinated, and it often resorted to citing other sources. He asked if I could set him up with a "chat with a document" bot that was only given access to the PDF. I initially attempted to just upload the raw PDF file to OpenWebUI, but upon testing, even the largest most capable LLMs were only scoring 50% at data retrieval, and smaller LLMs were marginally worst. 

This project led me down the path of learning proper RAG and data chunking

Abstracts:
https://cs.stanford.edu/~nfliu/papers/lost-in-the-middle.arxiv2023.pdf
https://arxiv.org/abs/2307.03172

## 🧐 Why LLMs Struggle with Very Long Documents

While modern LLMs boast impressive context windows (sometimes $100,000$ tokens or more), simply inputting a massive, unstructured document has two main drawbacks:

- **"Lost in the Middle" Phenomenon:** Studies have shown that an LLM's ability to recall specific facts often degrades as the input length approaches the context window limit.1 The most critical information may get "lost" in the middle of a massive block of text, especially if it's placed far from the beginning or end of the prompt.
    
- **Inefficiency and Cost:** Passing a 500-page document's worth of tokens for _every single query_ is **extremely inefficient** and **costly**. LLM costs and latency scale with the number of input tokens.2 Retrieval-Augmented Generation (RAG) is designed to be more resource-friendly.3

## ✅ Solution: Preparsing + Logical Chunking

The best approach is parsing the document and chunking it by logical sections (chapters) with an index. This is an excellent and **highly recommended** strategy known as **Retrieval-Augmented Generation (RAG)**.

### RAG Steps and Benefits

1. **Parsing and Chunking (What you did):** You converted the PDF into structured text and broke it into meaningful sections (chapters). This is a form of **semantic chunking**, which is better than arbitrary token-based splitting because it keeps related information together.
    
2. **Indexing:** Your "index file" is an effective way to quickly look up where the information is. In a more advanced RAG system, each text chunk would be converted into a **vector embedding** and stored in a vector database, which serves as the "smart index."
    
3. **Retrieval:** When you ask a question, the system first determines the most relevant chunk(s) using the index (or vector search) instead of reading the whole document.
    
4. **Generation:** The LLM is then given the original query **plus** only the few highly relevant retrieved chunks (e.g., the text from one or two chapters), which is far smaller and more focused than the full 500-page document.
   
This approach takes more time but once the data is ingested you can achieve extremely fast and accurate data retrieval.  