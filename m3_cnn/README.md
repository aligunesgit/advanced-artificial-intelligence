# Module 3: Retrieval-Augmented Generation (RAG)

**Course status:** covered in class.

Reference slides: [Retrieval-Augmented Generation masterclass](../Masterclass-Retrieval-augmented-generation.pdf).

## Scope

This module studies the RAG architecture: finding relevant external information and supplying it to a language model so that its response can use a task-specific knowledge base.

## Core topics

- RAG pipeline: document ingestion, chunking, embeddings, indexing, retrieval, prompting, and generation
- Semantic search and vector representations
- Retrieval parameters, context construction, and answer generation
- Grounding, source attribution, and citation checks
- Failure analysis: missed passages, irrelevant context, unsupported answers, and stale data
- Evaluation of retrieval quality and end-to-end answer quality

## Learning outcomes

Students can explain the components of a basic RAG system, trace a question through the pipeline, identify where an error occurred, and propose separate checks for retrieval and generated answers.

## Suggested practical workflow

Use a small, permitted document collection and a set of representative questions. Inspect retrieved passages before judging answers. Record whether the expected evidence was retrieved and whether the response is supported by that evidence.

**Next: [Student project presentations](../pages/project-presentations.md)**
