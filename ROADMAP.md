# Roadmap: agentic-ai

**Goal:** Build AI agents in Java with Spring AI. **Duration:** Weeks 20 to 26 (start after SQL, Spring Boot and basic React)

**Rule:** never commit API keys. Use `.env` locally and commit only `.env.example`.

## 01-hello-llm
- [ ] Spring Boot + Spring AI setup
- [ ] `/chat` endpoint
- [ ] system prompts and prompt templates
- [ ] structured JSON output
- [ ] streaming responses

## 02-tool-calling-demo
- [ ] expose Java methods as tools
- [ ] calculator and weather tools
- [ ] database lookup tool
- [ ] handle tool errors safely

## 03-resume-rag
- [ ] embeddings concept
- [ ] pgvector setup in PostgreSQL
- [ ] chunking resume and project docs
- [ ] similarity search
- [ ] answer questions with retrieved context
- [ ] show sources in the answer

## 04-research-agent
- [ ] conversation memory
- [ ] multi-step planning loop
- [ ] multiple tools in one agent
- [ ] guardrails and cost limits

## Later
- [ ] MCP (Model Context Protocol)
- [ ] LangChain4j comparison
- [ ] multi-agent workflows
- [ ] evaluating answer quality

## Used in
- [ ] portfolio: "Ask AI about me"
- [ ] renovation-hub: renovation planner agent