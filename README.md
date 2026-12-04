# Hi, I'm Siddhu N Angadi

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/siddhu-n-angadi/)

- 🎓 Computer Science Engineering graduate (2026), Nitte Meenakshi Institute of Technology, Bengaluru
- 🛠️ I build **Python backends and AI applications** and deploy them on **AWS**
- 🔍 Focus areas: **AI voice interviews**, **RAG / document Q&A**, and **reliable APIs** that don't lose user progress

## Featured projects

### 🔎 Hybrid RAG

Ask questions about your documents and get short answers with the exact source.

- **Every answer is cited:** numbered citations point to the passage and page; an answer without a valid citation is thrown away
- **Says "I don't know"** when the documents don't contain the answer, instead of guessing
- **Hybrid search:** vector (pgvector) + BM25 keyword search, then reranking with gpt-4o-mini
- **Tested on 222 tricky questions:** **97.0%** find the exact passage (top 5), **93.1%** answered correctly, refuses **20/20** unanswerable questions
- **Multi-tenant:** a private library, API keys and spending caps per team, about **$0.0006 per question**

**Built with:** Python · OpenAI · pgvector · BM25 · LangSmith evals

[Live demo](https://d25j2aj2tgz1v.cloudfront.net) · [Source code](https://github.com/siddhunangadi/hybrid-rag)

### 🎙️ AI Interviewer

AI runs the first-round job interview by voice and scores the candidate.

- Recruiter creates a job with a **weighted scoring checklist** (e.g. System design 40%, Python 30%)
- Each candidate gets a **private, one-time link** that expires in 7 days; no account needed
- The AI has **read the candidate's resume and GitHub**, so it asks about their own projects
- Dashboard shows an **overall score out of 100**, a **0–10 score per checklist item** with the exact quotes that earned it, strengths and weaknesses, the **recording** and the **transcript**

**Built with:** Python · FastAPI · OpenAI Realtime · Gemini · Supabase · HTML/CSS/JavaScript

[Live demo](https://65-0-137-113.sslip.io) · [📖 README](https://github.com/siddhunangadi/ai-interviewer#readme) · [Source code](https://github.com/siddhunangadi/ai-interviewer)

### 📄 Hybrid RAG

Ask questions about your documents and get answers you can check: each one points to the exact passage and page it came from.

- **Hybrid search:** vector search (pgvector) finds passages by meaning, BM25 finds exact terms like error codes, and **Reciprocal Rank Fusion (RRF)** merges the two lists
- **LLM reranking** of the top 15 puts the right passage first **90.1%** of the time, up from **65.8%** with RRF alone (+24.3 points)
- Finds the right passage in the top 5 for **97.0%** of 222 benchmark questions; **93.1%** of answers are correct
- Says **"I don't know"** instead of guessing: refused all **20/20** questions the documents can't answer
- **Built for teams:** private libraries, hashed API keys and daily spending caps, at about **$0.0006 per question**

**Built with:** Python · FastAPI · PostgreSQL (pgvector) · OpenAI · LangSmith · Docker · AWS

[Live demo](https://d25j2aj2tgz1v.cloudfront.net) · [📖 README](https://github.com/siddhunangadi/hybrid-rag#readme) · [Source code](https://github.com/siddhunangadi/hybrid-rag)

## 💻 Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge) ![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![Git](https://img.shields.io/badge/Git-F05033?style=for-the-badge&logo=git&logoColor=white)

## Skills

- **Backend:** Python, SQL, FastAPI, REST APIs, Pydantic
- **AI and search:** LLM integration, realtime voice AI, RAG, vector embeddings, BM25, hybrid retrieval, reranking
- **Cloud and reliability:** AWS (CloudFront, Elastic Beanstalk), Supabase, saved progress, retry handling

## 📊 GitHub stats

<p>
  <img height="165" alt="GitHub stats" src="https://github-readme-stats.shion.dev/api?username=siddhunangadi&show_icons=true&include_all_commits=true&count_private=true&hide=stars,issues,contribs&theme=default&hide_border=true" />
  <img height="165" alt="Most used languages" src="https://github-readme-stats.shion.dev/api/top-langs/?username=siddhunangadi&layout=compact&theme=default&hide_border=true" />
</p>
