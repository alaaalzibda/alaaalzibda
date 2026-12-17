### Hi, I'm Alaa 👋

I'm a software engineer working on **memory for LLM agents**: what an agent should remember, when it should see it again, and how to tell whether it helped.

### What I work on

- **Agent memory:** turning an agent's steps into small, structured, append-only records, and recalling the right ones within a token budget.
- **RAG:** the full path from documents to cited answers, with design choices checked by evaluations.
- **Context engineering:** token budgets, context windows, and deciding what stays in the prompt.
- **Agent harnesses:** action loops, tool use, sandboxed runs in Docker, and failure handling.
- **Evaluation:** controlled comparisons and reproducible runs, so a result comes from the change and not from the setup.

### RAG: a real estate assistant

Built from scratch and running on local models. It answers questions in English and Arabic about apartments, land, employees and contracts, using fictional data.

- **Ingestion:** chunks split by section, each with a header that keeps its context, embedded and stored in Chroma.
- **Retrieval:** vector search, with metadata filters that an LLM extracts from list questions. Multi-hop questions get a second search.
- **Conversation:** follow-up questions are rewritten so they can be searched on their own.
- **Answers:** based only on the retrieved chunks, with the source documents cited, and "I don't know" when the answer is missing.
- **Evaluation:** MRR, nDCG and coverage for retrieval, and an LLM judge for answers, averaged over several runs.

### Public projects

| Project | Question |
| --- | --- |
| [tokenomics-replication](https://github.com/alaaalzibda/tokenomics-replication) | How much of a multi-agent system's input is context it already sent? |
| [slm-cost-vs-capability](https://github.com/alaaalzibda/slm-cost-vs-capability) | Does a cheaper prompt produce worse output on small language models? |
| [flutter-pr-response-latency](https://github.com/alaaalzibda/flutter-pr-response-latency) | Do contributors with several accounts distort models of pull request response time? |

### Tools

Python, LangMem, LangGraph, LangChain, Chroma, Ollama, Pydantic, Gradio, pytest, Docker, GitHub Actions

### Currently studying

[LLM Engineering](https://github.com/ed-donner/llm_engineering) by Ed Donner: LLM APIs, local models and RAG. One of my exercises is [merged in the course repository](https://github.com/ed-donner/llm_engineering/pull/4013).

### Background

5+ years building and shipping mobile apps with Flutter, including one with 2M+ installs.

[LinkedIn](https://www.linkedin.com/in/alaa-alzibda/)
