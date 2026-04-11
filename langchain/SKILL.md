# LangChain

Expert guidance for building applications with LangChain.

## Installation

```bash
pip install langchain langchain-openai langchain-anthropic
# Or with preferred LLM
pip install langchain[all]
```

## Core Concepts

### LLMs

```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(model="gpt-4", temperature=0.7)
response = llm.invoke("Hello!")
print(response.content)
```

### Prompt Templates

```python
from langchain.prompts import PromptTemplate

prompt = PromptTemplate.from_template(
    "Tell me a {style} joke about {topic}"
)
formatted = prompt.format(style="corny", topic="cats")
```

### Chains

```python
from langchain import LLMChain

chain = LLMChain(llm=llm, prompt=prompt)
result = chain.run(style="corny", topic="cats")
```

### Agents

```python
from langchain.agents import AgentExecutor, create_openai_agent

agent = create_openai_agent(llm, tools, prompt)
executor = AgentExecutor(agent=agent, tools=tools, verbose=True)
result = executor.run("What is 2+2?")
```

### Tools

```python
from langchain.tools import Tool

def search(query):
    return f"Results for: {query}"

tool = Tool(
    name="Search",
    func=search,
    description="Useful for searching information"
)
```

### Memory

```python
from langchain.memory import ConversationBufferMemory

memory = ConversationBufferMemory(
    return_messages=True,
    llm=llm,
    memory_key="chat_history"
)
```

### RAG (Retrieval Augmented Generation)

```python
from langchain.document_loaders import TextLoader
from langchain.text_splitter import CharacterTextSplitter
from langchain.vectorstores import FAISS
from langchain.embeddings import OpenAIEmbeddings

# Load and split documents
loader = TextLoader("file.txt")
docs = loader.load()
splitter = CharacterTextSplitter()
split_docs = splitter.split_documents(docs)

# Create vector store
embeddings = OpenAIEmbeddings()
vectorstore = FAISS.from_documents(split_docs, embeddings)

# Create retrieval chain
retriever = vectorstore.as_retriever()
```

### Output Parsers

```python
from langchain.output_parsers import CommaSeparatedListOutputParser

parser = CommaSeparatedListOutputParser()
result = parser.parse(llm.invoke("apple, banana, cherry"))
```

## Use Cases

- **Chatbots** - Conversation chains with memory
- **Q&A** - RAG over documents
- **Agents** - Autonomous task execution
- **Summarization** - LLM-powered summarization
- **Extraction** - Structured data extraction

## Trigger Keywords

- "langchain"
- "llm chain"
- "rag"
- "retrieval"
- "agent"
- "vector store"
- "embedding"

## Resources

- [LangChain Docs](https://python.langchain.com)
- [LangChain Hub](https://smith.langchain.com/hub)