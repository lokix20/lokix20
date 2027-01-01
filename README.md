# Loknath Mundru

Backend and AI engineer. I build tested systems in Python and TypeScript.

[Portfolio](https://portfolio-seven-lovat-50.vercel.app) · [LinkedIn](https://www.linkedin.com/in/mundru-loknath-a497a7321) · [Email](mailto:loknathmundru@gmail.com)

## About

I am a B.Tech student in Computer Science and Engineering, specialising in Data Science, at Centurion University, 2028 batch.

I work across backend development, full-stack applications, and AI/ML. My main languages are Python and TypeScript, and I have built projects in data cleaning, email automation, voice-based billing, and predictive modelling.

I like building practical software that solves real problems, and I focus on clean code, testing, and measurable results. I have worked in teams on hackathon and internship projects, and I am comfortable owning the backend and systems side of a product.

## Open to

Looking for an internship in AI, backend, or full-stack. Remote works. Hyderabad also works. I can start right away.

## Tech Stack

**Core**

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white) ![SQL](https://img.shields.io/badge/sql-%2307405e.svg?style=for-the-badge&logo=sqlite&logoColor=white) ![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white) ![Express.js](https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express.js&logoColor=%2361DAFB) ![Next JS](https://img.shields.io/badge/Next-black?style=for-the-badge&logo=next.js&logoColor=white)<br>
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB) ![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi) ![PostgreSQL](https://img.shields.io/badge/postgresql-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white) ![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)

**Also used in projects**

![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E) ![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white) ![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)<br>
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white) ![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

**Learning**

![React Native](https://img.shields.io/badge/react_native-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB) ![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white) ![Firebase](https://img.shields.io/badge/firebase-%23039BE5.svg?style=for-the-badge&logo=firebase)

I have also worked with REST APIs, LLM apps, NLP, XGBoost, MCP, Claude API and CI/CD. Basics like OOP, DBMS and data structures too.

## Experience

**AI Engineer Intern, CadetX** (Sep 2026 to Dec 2026)
We built this in a team of 3. It cleans messy datasets and checks them, 4 modules in total. Python, scikit-learn, PyTorch, FastAPI, Docker.

On 1,015 records with 16 cleaning steps, data quality went from 85.20% to 99.57%. Consistency from 58.46% to 98.96%. Health score came to 92.64 out of 100.

For anomaly detection I used 3 models together. Isolation Forest, LOF, and a PyTorch autoencoder. In tests the anomaly labels were faults we injected ourselves, so those scores are only a sanity check. Not a production claim. 13 pytest tests run in GitHub Actions.
[Repository](https://github.com/lokix20/Automated-Data-Cleaning-Validation-System)

**Python Full Stack Training, Infosys Springboard** (Dec 2026 to Feb 2027)
Python full-stack development and AI/ML topics. In progress.

## Selected Projects

**BillFlow: billing for small shops, using voice**
I worked on the backend and systems side. React, TypeScript, Supabase, Ollama.

Shopkeeper speaks a sale. App makes the bill and adds it to the ledger. The parser handles 6 languages and takes about 11 ms. If the parser is not sure, a local LLM helps, with checks after. Money is stored in paise as integers and the ledger is append-only, so old entries do not get changed. Row-level security is on in Supabase. Money paths have tests. No wrong-money errors found so far.
[Repository](https://github.com/lokix20/BIllFlow)

**Mailoma: AI help for email**
Team of 4, I do backend. Next.js, TypeScript, Supabase, PostgreSQL, Gemini.

It reads Gmail and Outlook mail and sorts it. Summary, priority, deadlines, that kind of thing. Works across 14 domains. Main parts are Smart Inbox, Action Centre and Deadlines.

We checked 104 emails by hand. 96 were classified right, so 92.3%. Still building this. Repo is private for now, but I can walk through the code in an interview.

**Life Insurance Needs Finder**
Next.js, TypeScript, FastAPI, Supabase.

It calculates how much life cover a person needs. Net Needs method, checked against Human Life Value. Premiums come from rate tables, not estimates. There is also an ML ranker for policies. It got 41% top-1 on held-out data, which is not great yet. API replies in 10 to 35 ms in local tests.
[Repository](https://github.com/lokix20/Insurance)

**Haritha Sahayak: help for farmers**
Crop disease detection, plus answers for farmer questions. MobileNetV3 model, 98.4% accuracy. Trained on 54,305 images, 38 classes.
[Repository](https://github.com/lokix20/haritha-sahayak)

**Customer churn and CLV**
Predicting which customers will leave, and what they are worth. 7,043 records. XGBoost, Lifelines, SHAP. On the held-out test set, ROC-AUC 0.8475 and recall 0.8155.
[Repository](https://github.com/lokix20/Customer-churn)

## Certifications

- IBM AI Engineering Professional Certificate, IBM, 2026
- Microsoft Power BI Data Analyst Professional Certificate, 2026
- IBM Data Analyst Professional Certificate, IBM, 2026

## Awards

- Top 500 Finalist, Scaler x Wispr Flow Hackathon, among 100,000+ participants
- Special Jury Award, Talent AP Hackathon, top 15 of 700 applications
- 1st Place, AI-Powered Hackathon (college) and Quantum Hackathon (Fall Fest)

## Education

Centurion University, Andhra Pradesh. B.Tech, CSE in Data Science, 2024 to 2028. CGPA 8.0.
Sri Chaitanya Junior College. Intermediate, Telangana State Board, 93.7%, 2022 to 2024.
Sri Chaitanya High School. Secondary School, Telangana State Board, 87%, 2022.

## Contact

Email: loknathmundru@gmail.com
LinkedIn: https://www.linkedin.com/in/mundru-loknath-a497a7321
Portfolio: https://portfolio-seven-lovat-50.vercel.app
