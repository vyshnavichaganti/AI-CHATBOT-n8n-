# AI Document Q&A Workflow (n8n)

This project implements an AI-powered document question-answering system using n8n.

## Workflow Overview
- Monitors Google Drive for newly uploaded documents
- Downloads and processes files automatically
- Splits text into chunks
- Generates embeddings using OpenAI
- Stores vectors in Pinecone
- Enables conversational Q&A using an AI Agent with memory

## Tech Stack
- n8n
- OpenAI (Embeddings + Chat Model)
- Pinecone Vector Database
- Google Drive Trigger

## Use Case
Automated knowledge base creation and conversational AI over documents.

## Author
Vyshnavi Chaganti
