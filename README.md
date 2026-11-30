# all-about-gen-ai
Tutorials and samples about Gen AI through my journey of understanding it but not becoming a dependent of Gen AI. 

## Learning path

- [Day 1: Understanding Generative AI](./Day-1/README.md)
- [Day 2: Prompt Engineering and Context Design](./Day-2/README.md)

## Agentic AI roadmap

A strong practical learning plan for agentic AI is **10–12 weeks**, with **1–2 hours of daily study** and hands-on development.

| Week | Focus | Top tool or category | Project outcome |
| --- | --- | --- | --- |
| 1 | AI, LLMs, embeddings, tokens, and inference | Hosted model API | Call a model and understand model responses |
| 2 | Prompt engineering and structured output | JSON mode or Pydantic | Build a reliable support assistant |
| 3 | APIs, tools, function calling, and Python | Pydantic | Define and validate structured tool inputs |
| 4 | Embeddings and semantic search | Qdrant | Build a vector-search prototype |
| 5 | RAG and document grounding | LlamaIndex or LangChain | Create a document-answering application |
| 6 | Agent workflows and state | LangGraph | Build a multi-step, resumable workflow |
| 7 | Tool interoperability | Model Context Protocol (MCP) | Connect models to external tools and data |
| 8 | Memory and persistence | Redis or PostgreSQL | Implement conversation and application state |
| 9 | Evaluation and observability | LangSmith | Measure quality, failures, cost, and latency |
| 10 | Safety, authorization, and prompt injection | Azure AI Content Safety or a provider-independent guardrail | Add guardrails and secure tool execution |
| 11 | Deployment and operations | Docker and a cloud platform | Deploy and monitor a containerized agent |
| 12 | Capstone and documentation | GitHub Actions and cloud hosting | Ship a complete production-style agent |

Tool rankings change quickly, and no option is universally best. Learn one primary tool per category and add alternatives only after understanding the underlying concepts.

### Recommended tool categories

- **Model provider:** OpenAI API or another hosted model API
- **Structured data:** Pydantic
- **Agent orchestration:** LangGraph
- **RAG framework:** LlamaIndex
- **Vector database:** Qdrant
- **Tool protocol:** Model Context Protocol
- **Observability:** LangSmith
- **Memory/state store:** PostgreSQL or Redis
- **Deployment:** Docker
- **CI/CD:** GitHub Actions
- **Safety:** Azure AI Content Safety or a provider-independent guardrail service

### Recommended capstone

Build an internal operations agent that can:

- Search approved documents
- Retrieve records from a database
- Create and update tickets
- Require confirmation before irreversible actions
- Record every tool call and model decision
- Escalate uncertain cases to a human
- Produce citations and confidence
- Include automated evaluation tests
- Provide authentication, logging, rate limits, and monitoring

### Realistic milestones

- **Basic competence:** 4–6 weeks
- **Working agent developer:** 8–12 weeks
- **Production-ready agent engineer:** 4–6 months
- **Deep expertise across models, security, evaluation, and infrastructure:** 1+ year

The fastest path is to study each concept briefly, build a small project, evaluate it, and move to the next category. Prioritize hands-on implementation over extended tutorial watching.
