RAG Bot Tesla — Workflow de n8n

Este proyecto crea un asistente conversacional especializado en análisis financiero de Tesla utilizando arquitectura RAG y bases vectoriales.

⚙️ Funcionamiento

El usuario envía una pregunta mediante un chat público.

Un AI Agent procesa la consulta.

Se busca información relevante en Pinecone (reportes Q3 y Q4).

OpenAI genera una respuesta basada en los documentos recuperados.

El bot responde indicando el trimestre correspondiente.

🧩 Tecnologías utilizadas

n8n

OpenAI (GPT-4o)

Pinecone Vector Database

Embeddings de OpenAI

Arquitectura RAG

AI Agent (LangChain)

✅ Casos de uso

Análisis financiero automatizado

Chatbots basados en documentación

Sistemas de preguntas y respuestas empresariales

🚀 Requisitos

n8n configurado

API Key de OpenAI

Cuenta de Pinecone activa

Documentos indexados en la base vectorial
