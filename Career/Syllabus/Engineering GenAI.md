> Note: What "Applied GenAI Engineering" actually teaches, and the difference between using GenAI and building GenAI systems.

## Using GenAI vs Engineering GenAI

- **Using GenAI**: Typing a question into a chat tool and getting a text answer. You are a user, not a builder.
- **GenAI engineering**: Building software that uses AI models as one part of a larger system. Closer to backend development than to "prompting."

A course covering embeddings, RAG, and agentic AI (with real implementation) should be teaching the second one — writing code, calling AI model APIs, building pipelines, connecting tools.

---

## 1. Embeddings (Semantic search)

- Turning text (or images) into lists of numbers that capture meaning.
- Similar ideas end up as similar numbers.
- Lets software search by meaning instead of exact keyword match.
- Example: searching "how to cancel my order" can also find a document titled "return policy," even though the words don't match.

---

## 2. RAG (Retrieval-Augmented Generation)

- A system design pattern, not a single tool.
- Instead of relying only on what the AI model already knows, you connect it to your own documents or database.
- Flow:
    1. User asks a question.
    2. System retrieves the most relevant pieces of your data (using embeddings).
    3. Those pieces + the question are given to the AI model.
    4. The model answers, grounded in your actual content.
- Example use case: a chatbot that answers questions about a company's own product documentation.

---

## 3. Agentic AI

- Different from a normal chat conversation.
- Chat: AI gives one text reply and stops.
- Agent: AI can take multiple steps on its own:
    1. Decide to call a tool (search function, calculator, database query, etc.)
    2. Look at the result.
    3. Decide what to do next.
    4. Repeat until the task is done — without a human guiding each step.
- Example: "Book me a flight to Pune next week" → agent searches flights, compares prices, makes the booking, calling several tools in sequence.

---

## Summary Table

| Concept    | What it does                             | Analogy                                |
| ---------- | ---------------------------------------- | -------------------------------------- |
| Embeddings | Converts meaning into numbers for search | A meaning-based search index           |
| RAG        | Grounds AI answers in your own data      | Open-book exam for the AI              |
| Agentic AI | AI takes multi-step actions using tools  | An assistant that acts, not just talks |
