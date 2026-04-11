# LlamaIndex

Expert guidance for building RAG applications with LlamaIndex.

## Installation

```bash
pip install llama-index llama-index-llms-openai
```

## Core Concepts

### Simple RAG

```python
from llama_index import VectorStoreIndex, SimpleDirectoryReader

# Load documents
documents = SimpleDirectoryReader("data").load_data()

# Create index
index = VectorStoreIndex.from_documents(documents)

# Query
query_engine = index.as_query_engine()
response = query_engine.query("What is this about?")
print(response)
```

### Customization

```python
from llama_index import VectorStoreIndex
from llama_index.llms import OpenAI
from llama_index.embeddings import OpenAIEmbedding
from llama_index.node_parser import SentenceSplitter

# Custom LLM and embeddings
llm = OpenAI(model="gpt-4", temperature=0.7)
embeddings = OpenAIEmbedding()

# Custom node parser
parser = SentenceSplitter(chunk_size=512, chunk_overlap=20)

# Create with customizations
index = VectorStoreIndex.from_documents(
    documents,
    llm=llm,
    embed_model=embeddings,
    node_parser=parser
)
```

### Query Engines

```python
# Simple query
query_engine = index.as_query_engine()

# With retriever options
query_engine = index.as_query_engine(
    similarity_top_k=5,
    vector_store_query_mode="hybrid"
)
response = query_engine.query("Your question")
```

### Chat Engine

```python
# Memory chat
chat_engine = index.as_chat_engine()
response = chat_engine.chat("What is this about?")
```

### Data Loaders

```python
from llama_index import SimpleDirectoryReader
from llama_index.readers import (
    JSONReader, 
    MarkdownReader, 
    PDFReader,
    NotionPageReader,
    DiscordReader
)

# File-based
docs = SimpleDirectoryReader("dir").load_data()

# JSON
reader = JSONReader()
docs = reader.load_data("file.json")

# PDFs
reader = PDFReader()
docs = reader.load_data("file.pdf")
```

### Index Types

```python
from llama_index import (
    VectorStoreIndex,
    SummaryIndex,
    TreeIndex,
    KeywordTableIndex
)
```

### Agents

```python
from llama_index.agent import OpenAIAgent

agent = OpenAIAgent.from_tools(
    tools,
    system_prompt="You are a helpful assistant"
)
```

## Trigger Keywords

- "llamaindex"
- "llama index"
- "rag"
- "index"
- "query engine"
- "chat engine"

## Resources

- [LlamaIndex Docs](https://docs.llamaindex.com)