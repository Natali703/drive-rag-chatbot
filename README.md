# Drive RAG Chatbot

A simple RAG (Retrieval-Augmented Generation) chatbot in Google Colab that answers questions using documents stored in Google Drive. It uses only free tools and needs no API keys.

## How it works

1. Documents (PDF, TXT, DOCX) are loaded from the `MyDrive/rag_data` folder.
2. The text is split into chunks of 1000 characters with a 150-character overlap.
3. Each chunk is turned into an embedding with HuggingFace `all-MiniLM-L6-v2` and stored in a FAISS vector index.
4. For every question, the 4 most relevant chunks are retrieved.
5. Gemini (via `google.colab.ai`) answers using only that context. If the answer is not in the documents, the bot replies: "I don't know based on the provided documents."

## Stack

- Google Colab
- LangChain (document loaders, text splitter, retriever)
- HuggingFace embeddings (`all-MiniLM-L6-v2`) and FAISS
- Gemini through the built-in `google.colab.ai`

The approach follows the Pinecone RAG chatbot example, but it replaces OpenAI and Pinecone with free local components.

## How to run

1. Open `drive-rag-chatbot.ipynb` in Google Colab (use the "Open in Colab" badge or button).
2. Create a folder `rag_data` in the root of your Google Drive and put your PDF, TXT or DOCX files there. Google Docs shortcuts (.gdoc) cannot be read, so export them to PDF or DOCX first.
3. Run the cells from top to bottom. Allow Google Drive access when Colab asks.
4. Use the chat cell: type a question after "You:" and press Enter. Type `exit` to stop.

## Test cases

The test cell asks several questions and prints PASS or FAIL together with the source files.

| Type | Example question | Expected result |
|------|------------------|-----------------|
| Real fact | What is the PID of the SYNT-LOGI Test Plan? | Correct answer from the documents |
| Specific aspect | Which English topics are available? | "I don't know" if no such content is indexed |
| Fake fact | What is the CEO's favorite color? | "I don't know" |
| Missing section | What does chapter 47 of the document say? | "I don't know" |
| Future event | Who will win the 2050 World Cup? | "I don't know" |
| Invented term | What is the Quantum Banana Protocol? | "I don't know" |

## Results

- Questions answered from the documents return correct answers with source file names.
- Fake or missing-information questions are refused instead of invented.
- The "English topics" question returns "I don't know", because the indexed documents contain no such content. It is a correct refusal and marks the limit of the current data.

## Limitations

- Only PDF, TXT and DOCX files are indexed. Scanned PDFs without a text layer are not supported.
- Answer quality depends on retrieval, and the top-4 chunks may miss information located elsewhere in a document.
- The index is rebuilt each time the notebook runs. It is not saved.
- Output cells are cleared before upload so that no private document content is published.

## Demo

Demo video: https://drive.google.com/drive/folders/19hcjPW4_frxgWNb81GMa6TxGXMByMr3t?usp=drive_link

## Author

Natali703
