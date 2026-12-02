# Apollo Production RAG System
Data 790 Advanced AI Frameworks in Production | Fall 2026 

Addison Orndorff

## Project Overview
The Apollo Production RAG System is a retrieval-augmented generation (RAG) application that was built to answer questions about NASA Apollo Missions from the 1960s and 70s. The system retrieves relevant sources from a document corpus with content on the Apollo missions. Answers are generated and supported with relevant retrieved sources.

The project was developed across 4 milestones. Milestone 1 included the creation of the RAG pipeline and began evaluating retrieval quality. Milestone 2 expanded the document corpus and added security layers and attack testing. The Cloud Deployment milestone containerized and deployed the system to Azure and added monitoring and observability. And last, for the Final Project milestone, the deployed system was evaluated again with golden questions and the attack suite, bias testing was implemented, and a model card was created.

## Components
- Documents: NASA Apollo mission documents and press kits
- Vector Database: Chroma
- Embedding Model: text-embedding-3-small
- LLM: gpt-4.1-mini through UNC AI Gateway
- RAG Pipeline: Retrieval and answer generation
- Self-RAG: Relevance and answer-support checks
- Cost Tracking: Lab 3 CostTracker for cost projection
- Security: Input validation, prompt-injection defenses, PII redaction, retrieved document sanitization, and output filtering.

## System Architecture
![RAG Architecture](docs/m1_architecture.svg)

### Steps of RAG Pipeline
1. Load NASA Apollo documents
2. Chunk documents
   - Documents split into text chunks from `create_chunks()` function and `RecursiveCharacterTextSplitter()`.
   - Chunk size is 1000 characters and chunk overlap is 100 characters
3. Create chunk embeddings
4. Store embeddings in Chroma
5. User submits a query
6. Validate user input
7. Retrieve relevant document chunks
8. Sanitize retrieved content
9. Check retrieval relevance with Self-RAG
10. Generate an answer
11. Self-RAG checks answer support
12. Return result

## Security
- Input validation
- Prompt-injection defense
- Document sanitization
- PII redaction
- System prompt
- Security testing against attack suite

## Evaluation and Performance
### Milestone 1 Historical Baseline

| Metric | Value |
|--------|-------|
| precision_at_10 | 0.09 |
| recall_at_10 | 0.90 |
| llm_judge_score | 4.30 |
| avg_latency_seconds | 4.39 |
| answer_relevance | 0.85 |

### Milestone 2 Deployed Azure Evaluation

| Metric | Value |
|--------|-------|
| golden_set_questions | 30 |
| successful_responses | 29 |
| failed_responses | 1 |
| mean_precision_at_3 | 0.5747 |
| mean_answer_quality | 2.69 |
| mean_latency_seconds | 2.50 |

## Cost Optimization
- Caching: LangChain's in-memory LLM response cache was put in place in generation.py locally, but not in the deployed system. It reuses responses for repeated, identical prompts, which gets rid of redundant API calls, and reduces token usage. This cache is temporary and resets when the application restarts.
- Model selection: The model that the RAG pipeline uses is gpt-4.1-mini through the UNC AI Gateway.

## Local Setup

### Prerequisites
- Python 3.11
- Access to UNC AI Gateway and active UNC AI Gateway API key

### Installation
1. Clone the repository:
`git clone https://github.com/aorndorff15/apollo-production-rag-system.git`
`cd apollo-production-rag-system`
2. Create and activate a Python virtual environment:
`python3.11 -m venv .venv`
`source .venv/bin/activate`
3. Install required dependencies:
`pip install -r requirements.txt`
4. Create a local environment file:
`cp .env.example .env`
5. Add the required UNC AI Gateway configuration and API key to your .env file.
6. Open the project notebook in Jupyter and run the setup and pipeline cells as needed.

## Deployment
The application is deployed to Azure.

### Deployed Application:
Application endpoint: https://rag-aorndor.gentledesert-a6ca04dc.eastus.azurecontainerapps.io  
API Documentation: https://rag-aorndor.gentledesert-a6ca04dc.eastus.azurecontainerapps.io/docs

## Results and Documentation
Additional project materials include:
- `MODEL_CARD.md`
- `results/` - Evaluation outputs and supporting results
- `docs/` - Architecture diagrams and project documentation

## Limitations
- The system is limited to information available only in its Apollo document corpus.
- Retrieval quality depends on document coverage, chunking, and embedding similarity.
- The model may generate incorrect information even if relevant documents are retrieved.
- The system does not provide real-time updates about NASA missions.
- The in-memory cache is temporary and does not persist across application restarts.
- The final golden set evaluation contained one unsuccessful request.



