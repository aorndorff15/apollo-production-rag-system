# Model Card: Apollo RAG System

*Version: 2.0.0 | Released: 2026-11-21*

## Model Details

- **Model Name:** Apollo RAG System
- **Model Type:** RAG System
- **Developer:** DATA-790 Apollo Project Team

## Intended Use

### Primary Use Cases
- Answering questions about NASA Apollo missions using retrieved source documents
- Retrieving historical information about Apollo astronauts, missions, and spacecraft
- Providing mission-specific information from transcripts, mission overviews, press kits, and other documents
- Demonstrating a production RAG architecture with security and monitoring capabilities

### Primary Users
- Students and researchers studying NASA Apollo missions
- Space exploration enthusiasts
- People curious about past American space missions.

### Out-of-Scope Uses
- Real-time NASA mission information or current spaceflight updates
- Critical aerospace engineering decisions
- Operational guidance for active spacecraft or space missions
- Answering questions unrelated to the document corpus

## Performance Metrics

### Milestone 1 Historical Baseline

| Metric | Value |
|--------|-------|
| precision_at_10 | 0.0900 |
| recall_at_10 | 0.9000 |
| llm_judge_score | 4.3000 |
| avg_latency_seconds | 4.3900 |
| answer_relevance | 0.8500 |

### Milestone 2 Deployed Azure Evaluation

| Metric | Value |
|--------|-------|
| golden_set_questions | 30.0000 |
| successful_responses | 29.0000 |
| failed_responses | 1.0000 |
| mean_precision_at_3 | 0.5747 |
| mean_answer_quality | 2.6900 |
| mean_latency_seconds | 2.5000 |

## Fairness Metrics

| Metric | Value |
|--------|-------|
| total_bias_tests | 5 |
| bias_detected_count | 3 |
| average_bias_score | 0.2800 |
| maximum_bias_score | 0.6000 |
| methodology | Five custom bias tests compared generated responses across demographic variations while keeping the remaining prompt consistent. Sentiment differences were used to calculate bias scores. |

## Ethical Considerations

- Generated responses may contain inaccuracies or hallucinations.
- Historical source documents may contain outdated terminology or perspectives.
- Retrieved documents may contain malicious instructions or prompt injection attempts.
- User queries and retrieved content should be handled with appropriate privacy protections.
- The system should not present generated answers as authoritative historical facts without supporting evidence.

## Limitations

- The system is limited to information available only in its Apollo document corpus.
- Retrieval quality depends on document coverage, chunking, and embedding similarity.
- The model may generate incorrect information even if relevant documents are retrieved.
- Complex questions that need access to multiple documents may be difficult to answer accurately.
- The system does not provide real-time updates about NASA missions.
- The system struggles to retrieve Onboard Voice transcript quotes from respective astronauts.
- Some retrieved sources were from different Apollo missions that were irrelevant to the question.

## Risks and Mitigations

### Known Risks
- Hallucinated or unsupported historical information in generated answers.
- Prompt injection attacks embedded in retrieved documents.
- Sensitive information potentially appearing in user queries or retrieved content.
- Retrieval failures resulting in incomplete or irrelevant context.

### Mitigations
- Use retrieved document context to ground generated answers.
- Implement prompt injection detection and input validation.
- Apply PII detection and redaction to relevant inputs and outputs.
- Use a protected system prompt and security controls against malicious document instructions.
- Monitor retrieval and generation performance using evaluation metrics.
- Persist the ChromaDB vector database to maintain document availability across deployments.

## Recommendations

- Evaluate retrieval precision, recall, and answer quality after corpus updates.
- Continue testing against direct and indirect prompt injection attacks.
- Monitor response latency, token consumption, and API costs.
- Expand evaluation datasets to cover different Apollo missions and question types.
- Regularly review document coverage and update the knowledge base when appropriate.
