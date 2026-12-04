# Hi, I'm Siddhu N Angadi

- 🎓 Computer Science Engineering graduate (2026), Nitte Meenakshi Institute of Technology, Bengaluru
- 🛠️ I build **Python backends and AI applications** and deploy them on **AWS**
- 🔍 Focus areas: **AI voice interviews**, **RAG / document Q&A**, and **reliable APIs** that don't lose user progress

## Featured projects

### 🎙️ AI Interviewer

AI runs the first-round job interview by voice and scores the candidate.

- Recruiter creates a job with a **weighted scoring checklist** (e.g. System design 40%, Python 30%)
- Each candidate gets a **private, one-time link** that expires in 7 days; no account needed
- The AI has **read the candidate's resume and GitHub**, so it asks about their own projects
- Dashboard shows an **overall score out of 100**, a **0–10 score per checklist item** with the exact quotes that earned it, strengths and weaknesses, the **recording** and the **transcript**

**Built with:** Python · FastAPI · OpenAI Realtime · Gemini · Supabase · HTML/CSS/JavaScript

[▶ Watch the 46-second video](https://github.com/siddhunangadi/ai-interviewer/blob/main/video/ai-interviewer.mp4) · [Source code](https://github.com/siddhunangadi/ai-interviewer)

### 🗣️ Voice Mock Interview Agent

Practice a job interview out loud using your resume and a job description.

- Asks **tailored questions and follow-ups** based on the resume and job description
- Gives **topic scores, strengths, and areas to improve** at the end
- **Saved progress and retry handling** keep answers safe when AI requests fail

**Built with:** Python · FastAPI · Gemini · Vapi · Supabase · AWS

[Live demo](https://d26nujzw03owfm.cloudfront.net/) · [Source code](https://github.com/siddhunangadi/voice-mock-interview-agent)

### 📄 HR Knowledge Assistant

Upload HR-policy PDFs and ask questions in plain language.

- Answers come with the **supporting document and page references**
- **Hybrid search:** semantic search + BM25 keyword search, with reranking
- Cut average search time from **263 ms to 73 ms (72.3% faster)** on 32 test questions, with the same search quality

**Built with:** Python · FastAPI · Gemini · Supabase · AWS

[Live demo](https://d15irokaqyi89p.cloudfront.net/) · [Source code](https://github.com/siddhunangadi/rag-system)

## Skills

- **Backend:** Python, SQL, FastAPI, REST APIs, Pydantic
- **AI and search:** LLM integration, realtime voice AI, RAG, vector embeddings, BM25, hybrid retrieval, reranking
- **Cloud and reliability:** AWS (CloudFront, Elastic Beanstalk), Supabase, saved progress, retry handling

[Connect on LinkedIn](https://www.linkedin.com/in/siddhu-n-angadi/)
