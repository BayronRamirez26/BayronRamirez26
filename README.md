# Bayron Ramírez Jiménez · Projects
 
Full-stack software engineer in Costa Rica. C#/.NET and React with TypeScript, with LLM features in production.
 
From November 2025 to June 2026 I was the only engineer at Acacia.io, a two-person startup. In 8 months I took two commercial platforms to production, end to end: backend, web and mobile. The code belongs to Acacia.io and stays private, so this page describes what I built and why, with links to the live products.
 
## Dovela · [dovela.network](https://dovela.network)
 
A marketplace that connects people in Costa Rica with professionals and businesses. Users describe what they need in plain language and an AI assistant finds matching providers.
 
**What I built**
- REST API in ASP.NET Core (.NET 8): about 35 endpoints with JWT authentication, validation and Entity Framework Core on PostgreSQL.
- Frontend in React and Next.js with TypeScript.
- The AI search assistant on the OpenAI API.
- Role-based access control and row-level security so each client only sees its own data.
 
**How the assistant works**
1. A first call to the OpenAI API turns the user's request into keywords and synonyms, returned as structured JSON.
2. The backend searches PostgreSQL with SQL filters and a synonym engine.
3. A second call writes the answer using only the records that came back.
 
I kept the second call tied to retrieved records so the assistant can't recommend a provider that isn't in the database. Retrieval runs on SQL, without embeddings: results stay predictable, and the trade-off is weaker matching on vague requests. I tested the pipeline with real user queries before release.
 
**Payments**
I compared Stripe (not available in Costa Rica), Tilopay and Onvo for subscriptions, chose Onvo and integrated its SDK with card tokenization. It passed end-to-end tests, but the company prioritized Séuk and it never went live.
 
## Séuk · [seukcmms.com](https://seukcmms.com)
 
A maintenance management system (CMMS) for companies that maintain equipment, vehicles and facilities.
 
**What I built**
- A rules engine that creates work orders and deducts inventory in real time. It replaced manual maintenance planning.
- A Flutter mobile app for technicians, built offline-first: every change is saved locally in Hive and synced with the server when the connection returns. Technicians keep working without signal and lose no data.
- The backend on Supabase (PostgreSQL), with role-based access control and row-level security.
- Push notifications with Firebase Cloud Messaging. I debugged notification issues across the app, Supabase and Firebase myself.
 
## Acacia.io · [softwareacacia.io](https://softwareacacia.io)
 
The company site that presents both products.
 
## Job Application Tracker · [job-tracker](https://github.com/BayronRamirez26/job-tracker)
 
A personal project with public code, built to practice microservices, formal testing and CI/CD.
 
- Four .NET 8 services (Applications, Users/Auth, AI and a YARP gateway), each with Clean Architecture and its own PostgreSQL database, orchestrated with Docker Compose.
- An AI service on the Claude API: it summarizes job descriptions, extracts structured fields as JSON, builds a profile from a CV, scores fit and drafts cover letters and tailored CVs.
- An Angular frontend with JWT auth, a kanban board and an AI assistant.
- Unit and integration tests (xUnit, Testcontainers) that GitHub Actions runs on every push.
 
## How I work
 
- I write functional and non-functional requirements before coding.
- I use Claude Code as a coding agent, review what it generates and test every change before it reaches production. I also used it through MCP to audit our Supabase setup.
- Docker and CI/CD for builds and deployment.
 
## Contact
 
- Email: ramirezjimenezbayron@gmail.com
- LinkedIn: [bayron-ramírez-jiménez-a324182aa](https://www.linkedin.com/in/bayron-ram%C3%ADrez-jim%C3%A9nez-a324182aa)
