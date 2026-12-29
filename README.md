# University chatbot

**A web chatbot that answers questions about a university and registers new students, all in one conversation.**

![React](https://img.shields.io/badge/React-front%20end-149ECA?logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-API-5FA04E?logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-Flask-3776AB?logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-RAG-1C3C3C?logo=langchain&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-storage-47A248?logo=mongodb&logoColor=white)

*Team project at The British University in Egypt, October to December 2024*

> **About this repository:** it describes the project and holds no source code. The code is private and belongs to the team.

## The problem

New students need two things: answers about the university, and a way to register. Usually those are a long web page and a separate form. Here, one chat does both.

## What it does

| | Question mode | Registration mode |
|---|---|---|
| **Purpose** | Answers questions about programmes, fees and admission | Collects a student's details, one field at a time |
| **How it works** | Finds the relevant text first, then GPT-4o answers from it | Checks each answer before moving to the next field |
| **When it isn't sure** | Says the information isn't available | Explains what was wrong and asks again |

During registration, a student can stop to ask a question or change an earlier answer. The chatbot works out which of the three is happening: an answer, a question or an edit.

## How it fits together

```mermaid
flowchart LR
    U[Student or admin] --> R[React app]
    R --> N[Node.js API<br/>sign-in and roles]
    N --> P[Python service<br/>Flask and LangChain]
    P --> F[(FAISS index<br/>university information)]
    P --> G[GPT-4o<br/>Azure OpenAI]
    P --> M[(MongoDB<br/>registrations)]
    N --> M
```

### Answering a question

1. The university's information is split into chunks of about 1,000 characters, with a 200-character overlap so sentences aren't lost at the edges.
2. Each chunk becomes an embedding, stored in a FAISS index.
3. A question brings back the three closest chunks.
4. GPT-4o answers using only those chunks. If the answer isn't there, it is told to say so.

### Accounts

- Students and admins sign in with separate roles, using JSON Web Tokens that last one hour.
- Passwords are stored as bcrypt hashes.
- Admins can view and correct registrations, and edit the information the chatbot answers from.

## Limits

- This was a course project, not a live university service.
- We didn't measure answer accuracy on a fixed set of questions. That is the first thing to add.

## Team

Built by a team of four, including Haneen Ahmed Qandil.

**Haneen's part:** worked on the React chat screen and the Node.js chat endpoint, and on the Python service behind the answers and registration, including loading the university's information and building the FAISS index. Also prepared the project documentation.

## Contact

Haneen Ahmed Qandil: [haneenqandil.com](https://haneenqandil.com) · [LinkedIn](https://www.linkedin.com/in/haneen-ahmed-qandil-97a415232) · [GitHub](https://github.com/HaneenAhmedQandil)
