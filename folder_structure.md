NexusAI/
│
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── config.py
│   ├── dependencies.py
│   │
│   ├── api/
│   │   ├── __init__.py
│   │   ├── routes/
│   │   │   ├── document_routes.py
│   │   │   ├── extraction_routes.py
│   │   │   ├── chat_routes.py
│   │   │   └── health_routes.py
│   │   └── schemas/
│   │       ├── document_schema.py
│   │       ├── extraction_schema.py
│   │       └── chat_schema.py
│   │
│   ├── core/
│   │   ├── __init__.py
│   │   ├── security.py
│   │   ├── logging.py
│   │   ├── exceptions.py
│   │   └── constants.py
│   │
│   ├── ingestion/
│   │   ├── document_loader.py
│   │   ├── pdf_loader.py
│   │   ├── html_loader.py
│   │   ├── document_validator.py
│   │   └── ingestion_pipeline.py
│   │
│   ├── extraction/
│   │   ├── text_extractor.py
│   │   ├── metadata_extractor.py
│   │   ├── entity_extractor.py
│   │   ├── api_extractor.py
│   │   ├── code_extractor.py
│   │   └── structured_extractor.py
│   │
│   ├── processing/
│   │   ├── text_cleaner.py
│   │   ├── chunking.py
│   │   ├── token_counter.py
│   │   └── preprocessing.py
│   │
│   ├── llm/
│   │   ├── llm_factory.py
│   │   ├── prompt_templates.py
│   │   ├── llm_client.py
│   │   ├── output_parser.py
│   │   └── model_config.py
│   │
│   ├── embeddings/
│   │   ├── embedding_model.py
│   │   └── embedding_pipeline.py
│   │
│   ├── vectorstore/
│   │   ├── vector_store.py
│   │   ├── chroma_store.py
│   │   └── retriever.py
│   │
│   ├── rag/
│   │   ├── retrieval.py
│   │   ├── reranker.py
│   │   ├── context_builder.py
│   │   └── rag_pipeline.py
│   │
│   ├── services/
│   │   ├── document_service.py
│   │   ├── extraction_service.py
│   │   ├── chat_service.py
│   │   └── knowledge_service.py
│   │
│   ├── database/
│   │   ├── connection.py
│   │   ├── models.py
│   │   └── repository.py
│   │
│   └── evaluation/
│       ├── retrieval_evaluation.py
│       ├── response_evaluation.py
│       └── metrics.py
│
├── data/
│   ├── raw/
│   ├── processed/
│   ├── extracted/
│   └── embeddings/
│
├── prompts/
│   ├── extraction_prompt.txt
│   ├── summarization_prompt.txt
│   └── rag_prompt.txt
│
├── tests/
│   ├── test_ingestion.py
│   ├── test_extraction.py
│   ├── test_rag.py
│   └── test_api.py
│
├── scripts/
│   ├── ingest_documents.py
│   ├── extract_cuda_data.py
│   └── rebuild_vectorstore.py
│
├── logs/
│
├── .env
├── .env.example
├── .gitignore
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── README.md
└── run.py