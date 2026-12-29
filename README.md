# Luiz Henrique Gomes

### AI Developer

**I build AI agents that _explain themselves_.**

I work with generative AI in production: agents, MCP servers, LLM orchestration and RAG on Google Cloud. I like systems where the important decisions are made by rules you can verify, and where every answer can tell you *why*.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lhgomes/)
[![Portfolio](https://img.shields.io/badge/lhgomes.dev.br-1d1916?style=for-the-badge&logo=googlechrome&logoColor=white)](https://lhgomes.dev.br)

---

## Projects

### 🍊 [OrangeSentinel](https://github.com/lhgomesdev/oranges-sentinel-motor) · fraud detection

A simulated digital bank with an anti-fraud engine that finds **money mule accounts** used in Pix scams. The engine turns the transfer network into a graph and gives each account a 0–100 risk score that comes with its reasons.

**0.96** recall · **1.00** precision · **4** microservices ([auth](https://github.com/lhgomesdev/oranges-sentinel-auth), [bank](https://github.com/cauaperin/oranges-sentinel), [engine](https://github.com/lhgomesdev/oranges-sentinel-motor), [web](https://github.com/lhgomesdev/oranges-sentinel-frontend)) · [live app](https://oranges-sentinel-frontend.onrender.com)

`Java` `Spring Boot` `JGraphT` `PostgreSQL` `Vue 3`

### 🛡️ [kyc-triage-agent](https://github.com/lhgomesdev/kyc-triage-agent) · AI agent, compliance

An agent that screens new clients for an audit firm (KYC/AML). The risk level is decided by tested Python; the LLM only writes the opinion, and a final check rejects any text that contradicts the decision. When in doubt, it escalates to a human.

**12** reference cases · **200+** tests · **0** decisions made by the LLM

`Python` `Google ADK` `Gemini` `BigQuery`

### 🎮 [LHGames](https://github.com/lhgomesdev/LHGames) · AI agent, game library

My personal game library with AI curation: it imports my Steam games, tracks spending and suggests what to play next, based on the library and on a memory of my taste that I approve. The AI never writes on its own: it creates a proposal, and only my confirmation changes the data.

**280+** tests · **20** AI eval scenarios · **0** AI changes without my approval

`Python` `FastAPI` `LiteLLM` `Vue 3` `TypeScript` `Supabase`

<details>
<summary><strong>More projects</strong></summary>
<br>

**[Verbbo](https://github.com/kauassilva/verbbo)**: a teaching compiler that turns Portuguese sentences into Java: lexer, parser, semantic analysis and code generation. `Java` `Maven`

**[daggerheart-discord-bot](https://github.com/lhgomesdev/daggerheart-discord-bot)**: a bot for my Daggerheart table: Hope and Fear rolls, a persistent Fear tracker, character sheets and encounters with autocomplete. `Node.js` `discord.js`

**[PitagorasVirtual](https://github.com/lhgomesdev/pitagorasVirtual)**: a digital version of the math board game "Pitágoras", with a timed solo mode and local multiplayer. `JavaScript`

**[lhg-finance](https://github.com/lhgomesdev/lhg-finance)**: a multi-user personal finance app with a dashboard, recurring expenses and login lockout. `Django` `SQLite` `Chart.js`

**[DiamondCasinoCalc](https://github.com/lhgomesdev/DiamondCasinoCalc)**: a planning calculator for the Diamond Casino Heist, built just for fun and to learn. `JavaScript`

</details>

---

## About

I like understanding why an agent answers the way it does, trying different architectures and writing down what I learn. My favorite kind of problem is the one where an AI has to be useful *and* auditable.

**Experience**
- **AI Developer, Gentrop** (now): generative AI in production: MCP servers, agents, LLM orchestration and RAG on GCP.
- **Programming instructor, CNA+** (2024–2025)

**Education**
- **B.S. Computer Science, Anhembi Morumbi**: expected in the second half of 2027, studying alongside work.

**What I work with**
- **AI:** Google ADK, Vertex AI, Gemini, MCP, LangGraph, RAG, prompt engineering
- **Cloud & data:** Google Cloud, BigQuery, Cloud Storage, PostgreSQL, SQLite
- **Code:** Python, Java, JavaScript, SQL, Spring Boot, Django, FastAPI, Vue

I speak Portuguese (native), English (C1) and some Spanish (A2). Looking for a mid-level role in AI; the best way to reach me is [LinkedIn](https://www.linkedin.com/in/lhgomes/).
