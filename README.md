<h1 align="center">Hi, I'm Tejas Pawar 👋</h1> <p align="center"> <b>AI Engineer · Educational Software Engineer @ University of Delaware</b><br/> I build production AI systems: LLM apps, vision-language pipelines, and the reliability layer around them. </p> <p align="center"> <a href="mailto:tejasp@udel.edu"><img src="https://img.shields.io/badge/Email-tejasp%40udel.edu-D14836?style=flat&logo=gmail&logoColor=white" alt="Email"/></a> <a href="https://www.linkedin.com/in/YOUR-LINKEDIN-HANDLE"><img src="https://img.shields.io/badge/LinkedIn-Tejas%20Pawar-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/></a> <a href="https://pypi.org/project/genruntime/"><img src="https://img.shields.io/badge/PyPI-genruntime-3775A9?style=flat&logo=pypi&logoColor=white" alt="PyPI"/></a> <img src="https://img.shields.io/badge/Location-Newark%2C%20DE-555?style=flat&logo=googlemaps&logoColor=white" alt="Location"/> </p>
🧑‍💻 About me
🎓 M.S. in Data Science, University of Delaware, with an undergraduate background in Electronics & Telecommunications Engineering
🏛️ Educational Software Engineer in Academic Technology Services (ATS) at UD, where I build AI tools that make university teaching more accessible
🛠️ I'm a builder at heart. I like turning an idea into a deployed, tested, observable system that people actually use
🔭 Currently focused on Applied AI engineering: LLM evaluation, RAG and agents, and serving models reliably in production
🏆 Best Poster Award, DARWIN Symposium (federated learning research). Presented at consecutive East Coast AI conferences
💼 Open to Applied AI / ML Engineer / Software Engineer roles
🚀 Featured work
🎧 SceneScribe — AI audio description for lecture videos

Accessibility · Vision-language models · Higher ed

An AI-powered system that automatically generates audio descriptions of lecture videos for blind and low-vision students, helping universities meet ADA Title II / WCAG 2.1 AA requirements.

Built in-house at the University of Delaware as an alternative to vendor quotes of roughly $1M
Covers both the existing lecture library and every new lecture, with human review before students hear a description
Designed to be self-hosted by each institution, so lecture content stays on the university's own servers
Selected for UD's commercialization pathway and backed by university leadership

<sub>Source code is private. An invention disclosure is in progress with UD's Office of Economic Innovation & Partnerships.</sub>

⚙️ GenRuntime — reliable LLM inference layer

Python · FastAPI · Pydantic · Prometheus · Docker · pip install genruntime

A backend layer between your app and LLM providers. Calling provider SDKs directly gives you no retries, no output validation and no visibility; GenRuntime adds all three.

🔁 Retries with exponential backoff on network errors, 5xx and rate limits
✅ Schema-validated outputs: generate_structured(prompt, schema=MyModel) parses and validates JSON with Pydantic
📊 Observability: one JSON log line per request (request ID, model, latency, tokens) and Prometheus metrics at /metrics
🔌 Multi-provider: Anthropic Claude, OpenAI, and a mock provider for keyless testing
🐳 One code path for both the Python library and the HTTP API (POST /generate), shipped with Docker and CI
🧰 Tech stack

Languages

<p> <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white"/> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black"/> <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white"/> </p>

AI / ML

<p> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white"/> <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black"/> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white"/> <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white"/> <img src="https://img.shields.io/badge/Anthropic%20Claude-191919?style=flat&logo=anthropic&logoColor=white"/> <img src="https://img.shields.io/badge/OpenAI-412991?style=flat&logo=openai&logoColor=white"/> <img src="https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white"/> <img src="https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white"/> </p>

Backend & infrastructure

<p> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white"/> <img src="https://img.shields.io/badge/Pydantic-E92063?style=flat&logo=pydantic&logoColor=white"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white"/> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white"/> <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white"/> <img src="https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white"/> <img src="https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black"/> <img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white"/> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white"/> </p>
🌱 What I'm learning right now
LLM evaluation: error analysis, golden datasets, calibrated LLM-as-judge, regression tests
RAG and agents: retrieval, reranking, tool calling, MCP
Inference and serving: KV cache, batching, quantization, vLLM
System design: Designing Data-Intensive Applications, one chapter a week
AWS: working toward the AWS Generative AI Developer certification
📈 GitHub stats
<p align="center"> <img height="165" src="https://github-readme-stats.vercel.app/api?username=tejaspawar12&show_icons=true&hide_border=true&count_private=true" alt="GitHub stats"/> <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=tejaspawar12&layout=compact&hide_border=true" alt="Top languages"/> </p>
📫 Let's connect

I'm always happy to talk about AI in education, accessibility tech, LLM reliability, or interesting engineering problems. The fastest way to reach me is tejasp@udel.edu.

<p align="center"><i>"Build it, measure it, ship it."</i></p>
