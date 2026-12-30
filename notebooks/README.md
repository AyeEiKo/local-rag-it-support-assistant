# Local RAG IT Support Assistant

## About This Project

This is my personal learning project to explore Retrieval-Augmented Generation (RAG) using Python and a locally hosted Large Language Model (LLM).

The purpose is to understand how text embeddings, vector databases, semantic search, and LLMs work together to retrieve information from a knowledge base and generate answers.

## Technologies Used

- Python
- Sentence Transformers (all-MiniLM-L6-v2)
- ChromaDB
- Ollama (Llama 3.2 3B)
- Jupyter Notebook

## How It Works

1. I created a sample knowledge base containing IT support articles.
2. I split the knowledge base into individual articles and generated embeddings using Sentence Transformers.
3. I stored the articles and embeddings in ChromaDB.
4. When a user asks a question, the application retrieves the closest matching article using semantic search.
5. Python sends the retrieved article and question to Ollama, where Llama 3.2 generates an answer.

## Testing

I tested different IT support questions using basic and improved prompt instructions.

I also tested a question outside the knowledge base to see how the LLM handles missing information.

These tests helped me understand answer completeness, prompt engineering, and the limitations of semantic retrieval.

## Local LLM and Data Privacy

I chose Ollama to run Llama 3.2 locally instead of using an external LLM API.

My Python application communicates with Ollama through a local API, allowing questions and retrieved information to be processed locally. This helps reduce the need to send data to external LLM services.

## How to Run

1. Install the required Python packages.
2. Install Ollama and download the `llama3.2:3b` model.
3. Download the Sentence Transformers embedding model if it is not already cached.
4. Start Ollama and open the Jupyter Notebook from the `notebooks` folder.
5. Run the notebook cells in order.

## Future Improvements

- Add retrieval relevance checks.
- Experiment with longer documents and different chunking methods.
- Test more questions to evaluate answer quality.
