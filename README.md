# Basic Organic – AI Customer Support & Product Recommendation Agent

## Project Overview

Basic Organic is an AI-powered customer support and product recommendation agent built using n8n. It is designed for an organic skincare, haircare, and personal care brand.

The agent helps customers find suitable products based on their requirements, answers product-related questions using a knowledge base, and supports customer and order management through Google Sheets.

## Key Features

- **AI Product Recommendations:** Suggests relevant products based on customer requirements, skin type, hair type, concerns, and budget.
- **Knowledge Base Retrieval:** Uses a vector store containing Basic Organic product catalogue information.
- **Product Research:** Uses Tavily Web Search to research product ingredients, benefits, usage, and precautions.
- **Conversation Memory:** Maintains context during customer conversations.
- **Customer Management:** Saves and updates customer information using Google Sheets.
- **Order Management:** Supports order creation, viewing, and updating through connected Google Sheets tools, as configured in the workflow.
- **Customer Interaction:** Provides friendly and personalized product assistance.

## Technologies Used

- n8n – Workflow automation and AI agent orchestration
- OpenAI – AI language model and embeddings
- Simple Vector Store – Product knowledge retrieval
- Google Drive – Knowledge base file storage
- Google Sheets – Customer and order data management
- Tavily – Web search and product research

## Workflow Architecture

### 1. Knowledge Base Ingestion

This workflow processes product knowledge files and stores their embeddings in the vector store.

**Workflow:** Manual Trigger → Google Drive → Download File → Default Data Loader → OpenAI Embeddings → Simple Vector Store.

### 2. AI Customer Support Agent

The customer-facing agent uses connected tools to answer questions and perform supported operations.

**Main components:**
- Chat Trigger
- OpenAI Chat Model
- Simple Memory
- Product Knowledge Base
- Tavily Web Search
- Google Sheets customer/order tools

## How the Agent Works

1. Collects customer requirements before recommending products.
2. Researches relevant ingredients and product information.
3. Searches the Basic Organic product catalogue.
4. Recommends matching products using available catalogue information.
5. Collects customer details when they want to place an order.
6. Uses connected Google Sheets tools for supported order and customer operations.

## Project Structure

```text
Basic-Organic-AI-Customer-Support-Agent/
│
├── README.md
├── Documentation/
├── Workflows/
├── Screenshots/
└── Resources/
```

## Testing

The agent should be tested for:
- Product recommendation accuracy
- Knowledge base retrieval
- Customer requirement collection
- Customer information saving and updating
- Order creation and order status updates
- Handling unavailable products without inventing information

Actual test results will be documented in the project documentation.

## Future Improvements

- Persistent vector database integration
- Website and Instagram integration
- Human support handover
- Cloud deployment
- Improved order tracking and notifications

## Developer

**Farwa Meer**  
BSIT Student | AI Automation & Agentic AI Learner

**Project Type:** AI Agent & Workflow Automation  
**Built With:** n8n, OpenAI, Google Sheets, and Tavily