# SriLav-Technologies-Employee-Handbook-RAG-Chatbot
An AI-powered Employee Handbook chatbot built using n8n, Google Drive, Pinecone, and Google Gemini. It helps employees find information from company handbook documents through a conversational chat interface. Developed as a hands-on learning project in AI agents, RAG, and workflow automation.
# SriLav Technologies – Employee Handbook RAG Chatbot

## Project Overview

The SriLav Technologies Employee Handbook RAG Chatbot is an AI-powered chatbot built using n8n and Retrieval-Augmented Generation (RAG).

The chatbot allows employees to ask questions about company policies and information available in the Employee Handbook PDF. It retrieves relevant information from the document and generates context-based responses using an AI model.

The project automates document processing, embedding generation, vector storage, and question answering.

## Objectives

- Build an AI-powered Employee Handbook chatbot.
- Automate PDF document processing.
- Retrieve relevant information using RAG.
- Generate context-aware answers.
- Reduce manual searching through employee documents.

## Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Drive | Employee Handbook storage |
| Google Gemini | AI language model |
| Google Gemini Embeddings | Text embedding generation |
| Pinecone | Vector database |
| RAG | Knowledge retrieval and question answering |

## Workflow Architecture

The project consists of two main workflows.

### 1. Document Processing Workflow

This workflow processes the Employee Handbook PDF and stores its information in the Pinecone vector database.

**Steps:**

1. **Google Drive Trigger** – Detects the uploaded Employee Handbook PDF.
2. **Download File** – Downloads the PDF from Google Drive.
3. **Default Data Loader** – Loads and extracts document content.
4. **Google Gemini Embeddings** – Converts document text into vector embeddings.
5. **Pinecone Vector Store** – Stores the generated embeddings for retrieval.

### 2. Chatbot Workflow

This workflow allows users to interact with the Employee Handbook through a chat interface.

**Steps:**

1. **Chat Trigger** – Receives user messages.
2. **AI Agent** – Processes the user's question.
3. **Pinecone Vector Store** – Retrieves relevant information from the Employee Handbook.
4. **Google Gemini Chat Model** – Generates an answer using the retrieved context.
5. **Chat Response** – Returns the generated answer to the user.

## Key Features

- Automated PDF document ingestion.
- AI-powered question answering.
- Semantic search using vector embeddings.
- Context-based information retrieval.
- Integration with Google Drive.
- Pinecone vector database integration.
- Interactive chatbot interface.

## Screenshots

### 1. n8n Workflow Architecture

![n8n Workflow](screenshots/n8n-workflow.png)

### 2. Chatbot Output

![Chatbot Output](screenshots/chatbot-output.png)

### 3. Employee Handbook Response

![Handbook Response](screenshots/handbook-response.png)

## Example Questions

Users can ask questions such as:

- What is the company's work-from-home policy?
- What is the leave policy?
- What are the employee benefits?
- What are the company's working hours?

The chatbot retrieves relevant information from the Employee Handbook to generate responses.

## Project Structure

```text
SriLav-Technologies-RAG-Chatbot/
│
├── README.md
│
├── workflow/
│   ├── document-processing-workflow.json
│   └── chatbot-workflow.json
│
└── screenshots/
    ├── n8n-workflow.png
    ├── chatbot-output.png
    └── handbook-response.png
```

## Setup and Usage

1. Install or run n8n.
2. Import the workflow JSON files into n8n.
3. Configure Google Drive credentials.
4. Configure Google Gemini credentials.
5. Configure Pinecone credentials and vector store settings.
6. Upload the Employee Handbook PDF to Google Drive.
7. Execute the document processing workflow.
8. Wait for the document embeddings to be stored in Pinecone.
9. Activate the chatbot workflow.
10. Open the chat interface and ask questions.

## Learning Outcomes

Through this project, I gained practical experience in:

- Building AI automation workflows using n8n.
- Understanding Retrieval-Augmented Generation (RAG).
- Working with document loaders and embeddings.
- Integrating Google Gemini with n8n.
- Using Pinecone as a vector database.
- Connecting multiple services through automation.

## Future Improvements

- Support multiple employee documents.
- Improve document retrieval accuracy.
- Add multilingual chatbot support.
- Implement more advanced document filtering.
- Improve error handling and response validation.

## Project Status

Core document processing and RAG chatbot workflows have been implemented. Testing and improvements are ongoing.

---

**Developed as an AI Automation Learning Project**

**Organization:** SriLav Technologies
