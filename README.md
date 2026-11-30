# Bano Qabil RAG Assistant

An AI assistant that answers questions about Bano Qabil using its website as a knowledge base. The project uses embeddings, Pinecone, and Retrieval-Augmented Generation (RAG) to retrieve relevant information and generate answers.

## Objectives

- Use Bano Qabil website content as the knowledge base.
- Convert text into vector embeddings using an embedding model.
- Store and retrieve embeddings from a Pinecone index.
- Build a RAG application that answers questions using retrieved context.
- Test the assistant and identify hallucinations or unsupported answers.

## How It Works

1. Website content is stored in `banoqabil_kb.json`.
2. The text is converted into embeddings.
3. The embeddings are stored in Pinecone.
4. A user question retrieves relevant knowledge-base content.
5. The retrieved context is used to generate an answer.
6. Test responses are reviewed against the knowledge base.

## Project Files

| File | Description |
|---|---|
| `banoqabil_kb.json` | Bano Qabil website knowledge-base data |
| `banoqabil_rag.py` | Main RAG assistant application |
| `requirements.txt` | Python dependencies |
| `hallucination_test_results.csv` | Hallucination test results |
| `README.md` | Project documentation |

## Setup

1. Clone or download this repository.
2. Create and activate a Python virtual environment.
3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Create a local `.env` file and add the API credentials required by the application.
5. Configure the Pinecone index and embedding model settings.

**Do not upload `.env` or API keys to GitHub.**

## Run

Run the application from the project directory:

```bash
python banoqabil_rag.py
```

## Hallucination Testing

Test questions are used to evaluate the assistant's responses against the available knowledge-base evidence. Responses are reviewed for correctness, relevance, source support, and appropriate uncertainty.

If the knowledge base does not contain enough information to answer a question, the assistant should say that it cannot answer from the available sources rather than inventing details.

Test findings are recorded in `hallucination_test_results.csv`.

## Limitations

The assistant's answers depend on the coverage and quality of the knowledge base, the relevance of retrieved content, and the language model's response. Missing or outdated source information may lead to incomplete answers.

## Project

An educational project for the Bano Qabil assignment on embeddings, Pinecone, RAG, and hallucination analysis.