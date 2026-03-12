# 🎙️ Customer Support Voice Agent

A voice-powered customer support agent built with OpenAI SDK that answers questions from your knowledge base using GPT-4o and TTS. The system crawls documentation with Firecrawl, stores it in Qdrant for semantic search, and delivers both text and natural-sounding voice responses.

## Key Features

### Knowledge Base

* Crawl documentation websites with Firecrawl
* Store and index content in Qdrant vector database
* Generate embeddings with FastEmbed for semantic search

### AI Agent Components

* **Documentation Processor**: Understands and summarizes documentation content for user queries
* **TTS Agent**: Converts responses into natural, expressive speech
* **Voice Customization**: Supports multiple OpenAI TTS voices, including alloy, ash, ballad, coral, echo, fable, onyx, nova, sage, shimmer, and verse

### Interactive Interface

* Streamlit-based clean UI with sidebar configuration
* Real-time search and response generation
* Audio playback with download options
* Progress indicators for system initialization and queries

---

## Setup & Usage

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Configure API Keys

* OpenAI API key: [OpenAI Platform](https://platform.openai.com)
* Qdrant API key and URL: [Qdrant Cloud](https://cloud.qdrant.io)
* Firecrawl API key for documentation crawling

### 3. Run the Application

```bash
streamlit run customer_support_voice_agent.py
```

### 4. Use the Interface

* Enter API credentials in the sidebar
* Provide the documentation URL to process
* Select your preferred TTS voice
* Click **Initialize System** to process the docs
* Ask questions and receive text and voice responses

---

## Detailed Features

* **Knowledge Base Creation**

  * Preserves document structure and metadata
  * Supports crawling multiple pages (default: 5 pages)

* **Vector Search**

  * Embedding generation with FastEmbed
  * Semantic search for accurate content retrieval
  * Efficient vector-based search with Qdrant

* **Voice Generation**

  * High-quality TTS using OpenAI
  * Multiple voice options with natural pacing and emphasis

