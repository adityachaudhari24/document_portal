# Project Setup Guide

## Create Project Folder and Environment Setup

```bash
# Create conda environment and then import dependencies
conda create -n doc_portal_demo python=3.11  
conda activate doc_portal_demo
pip install -r requirements.txt

# rename .env.copy to .env and add your API keys
mv .env.copy .env

## Run the application
uvicorn api.main:app --host 0.0.0.0 --port 8080 --reload

## API docs available at: http://localhost:8080/docs
```


## Dockerize the Application

```bash
# create a docker image
docker build -t document-portal-system .

# run the docker image
docker run -d -p 8093:8080 --name document-portal-container document-portal-system
```
## Minimum Requirements for the Project

### LLM Models
- **Groq** (Free)
- **OpenAI** (Paid)
- **Gemini** (15 Days Free Access)
- **Claude** (Paid)
- **Hugging Face** (Free)
- **Ollama** (Local Setup)

### Embedding Models
- **OpenAI**
- **Hugging Face**
- **Gemini**

### Vector Databases
- **In-Memory**
- **On-Disk**
- **Cloud-Based**

## API Keys

### GROQ API Key
- [Get your API Key](https://console.groq.com/keys)  
- [Groq Documentation](https://console.groq.com/docs/overview)

### Gemini API Key
- [Get your API Key](https://aistudio.google.com/apikey)  
- [Gemini Documentation](https://ai.google.dev/gemini-api/docs/models)


