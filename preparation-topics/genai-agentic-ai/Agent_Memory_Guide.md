This is a very common Agentic AI interview question. The interviewer wants to understand whether you know how to maintain context across agent interactions, rather than treating every LLM call as an independent request.

I'd approach the answer in three layers.

## 1. First, explain the types of memory

I would distinguish between two fundamental types.

| Type | Purpose | Example |
|---|---|---|
| Short-term memory | Maintains context within an ongoing conversation | Previous user questions and agent responses |
| Long-term memory | Retains useful information across conversations | User preferences, historical interactions, important facts |

**Short-term memory example:**

User: My name is Sumit.

User: What is my name?

The agent should remember that the user's name is Sumit within the conversation.

**Long-term memory example:**

A user regularly asks for concise technical explanations.

The agent can retain this preference and apply it in future conversations.

---

## 2. How do you implement memory technically?

Let's consider a LangGraph-based agent.

### A. Short-term memory

Use LangGraph's checkpointing mechanism.

Architecture:

```text
       User Message
             |
             v
        Agent Graph
             |
             v
       LLM Processing
             |
             v
       Updated State
             |
             v
       Checkpointer
             |
             v
        Persistence
```

Implementation:

```python
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import StateGraph

checkpointer = InMemorySaver()

builder = StateGraph(AgentState)

# Add nodes and edges

graph = builder.compile(
    checkpointer=checkpointer
)
```

When invoking the graph:

```python
config = {
    "configurable": {
        "thread_id": "user_123"
    }
}

result = graph.invoke(
    {"messages": [("user", "My name is Sumit")]},
    config=config
)
```

In the next interaction, use the same `thread_id`.

LangGraph retrieves the previous checkpoint and makes the conversation state available to the agent.

**Important:** `InMemorySaver` is suitable for experimentation. For production, use a persistent checkpointer such as PostgreSQL.

### B. Long-term memory

For long-term memory, we need persistence beyond an individual conversation thread.

A typical architecture:

```text
          User Interaction
                 |
                 v
             AI Agent
                 |
                 v
          Memory Extraction
                 |
                 v
          Memory Storage
                 |
          +------+------+
          |             |
          v             v
       Postgres      Vector DB
          |             |
       Structured     Semantic
        memories      memories
```

For example:

- PostgreSQL: User preferences, profile information and important facts.
- Vector database: Semantically searchable historical information and conversation summaries.

When a new conversation starts:

1. Identify the user.
2. Retrieve relevant long-term memories.
3. Add those memories to the agent's context.
4. Generate a response.
5. Extract and persist new information when appropriate.

Note that a vector database is optional. You can implement long-term memory using PostgreSQL alone, depending on retrieval requirements.

---

## 3. How I would answer in an interview

Here is an interview-ready response:

**Question: How did you implement memory in your AI Agent?**

"I generally distinguish memory into short-term and long-term memory.

For short-term memory, I use LangGraph's checkpointing mechanism. The conversation state, including previous messages, is maintained against a thread ID. When the user sends another message, the graph retrieves the previous state and continues the conversation.

For long-term memory, I use persistent storage. Important user preferences, facts and historical information can be extracted and stored in a database. Depending on the retrieval requirements, I can use PostgreSQL for structured information and a vector database for semantic retrieval.

When a new conversation starts, I retrieve relevant long-term memories and inject them into the agent's context.

This gives the agent both conversational continuity and the ability to retain useful information across different sessions."

---

## 4. One important distinction interviewers may test

Don't confuse these three concepts:

| Concept | What it does |
|---|---|
| Context window | Information currently available to the LLM during inference |
| Short-term memory | Maintains conversation state across interactions within a thread |
| Long-term memory | Persists useful information across different conversations |

A checkpoint is not automatically long-term memory. It primarily persists workflow state so execution can resume or continue.

---

### My recommendation for your preparation

Build one small implementation to understand this properly:

**Use case: Personal AI Assistant with Memory**

- LangGraph for agent orchestration.
- PostgreSQL checkpointer for short-term conversational state.
- PostgreSQL for structured long-term user memories.
- Embeddings and vector search only if semantic memory retrieval is needed.

This single implementation will help you explain memory architecture, persistence, retrieval, state management and context engineering in interviews.