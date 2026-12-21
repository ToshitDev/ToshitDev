<div align="center">
  <img src="profile-banner.svg" width="100%" />
</div>

<p align="center">
  <a href="https://www.linkedin.com/in/toshit-repala-59a66b346/"><img src="https://img.shields.io/badge/LinkedIn-3D1520?style=for-the-badge&logo=linkedin&logoColor=F5F0EB" /></a>
  &nbsp;
  <a href="mailto:toshitrepala@gmail.com"><img src="https://img.shields.io/badge/Email-3D1520?style=for-the-badge&logo=gmail&logoColor=F5F0EB" /></a>
</p>

## What I build

<table>
<tr>
<td width="50%" valign="top">

### ContentForge
<img src="https://img.shields.io/badge/110+_commits-2D1118?style=flat-square" /> <img src="https://img.shields.io/badge/CI/CD-2D1118?style=flat-square" /> <img src="https://img.shields.io/badge/Docker-2D1118?style=flat-square" /> <img src="https://img.shields.io/badge/LangGraph-2D1118?style=flat-square" />

5-agent content pipeline where each agent has a job, a prompt template, and structured JSON output. The pipeline has conditional rework edges. If the quality gate scores content below threshold on any of 6 dimensions, it routes back for a rewrite.

Built a RAG layer early on so agents pull from uploaded reference docs via ChromaDB before generating. Added SHA-256 response caching (47x speedup), a token-bucket rate limiter, and 133 tests.

[![View Code](https://img.shields.io/badge/View_Code-3D1520?style=for-the-badge&logo=github&logoColor=F5F0EB)](https://github.com/ToshitDev/content-forge)

</td>
<td width="50%" valign="top">

### Content Evaluator
<img src="https://img.shields.io/badge/Tool_Use_API-2D1118?style=flat-square" /> <img src="https://img.shields.io/badge/Eval_Loop-2D1118?style=flat-square" /> <img src="https://img.shields.io/badge/Streamlit-2D1118?style=flat-square" />

Most people call the Claude API and print the response. This agent hands Claude a set of Python scoring functions and lets it decide which ones to call through the tool_use API.

The optimizer takes the scores, rewrites the weak areas, re-scores, and loops until every dimension passes. 10-call cap so it doesn't burn your API key.

[![View Code](https://img.shields.io/badge/View_Code-3D1520?style=for-the-badge&logo=github&logoColor=F5F0EB)](https://github.com/ToshitDev/content-evaluator)

</td>
</tr>
</table>

## Right now

**AI Engineering Intern** at an early-stage startup, building an LLM benchmarking framework from scratch.

**Undergraduate Researcher** at [DEER Lab](https://deerlab22030.github.io/deerlab/) under Prof. Zhicong Lu, working on HCI and social computing at George Mason.

**Shipping side projects.** Multi-agent orchestration, retrieval-augmented generation, agentic tool use. If it involves LLMs doing structured work, I'm probably building it.

## Stack

<p align="center">
  <img src="https://img.shields.io/badge/Python-3D1520?style=for-the-badge&logo=python&logoColor=F5F0EB" />
  <img src="https://img.shields.io/badge/TypeScript-3D1520?style=for-the-badge&logo=typescript&logoColor=F5F0EB" />
  <img src="https://img.shields.io/badge/LangGraph-2D1118?style=for-the-badge&logo=langchain&logoColor=C9A0A0" />
  <img src="https://img.shields.io/badge/Claude_API-3D1520?style=for-the-badge&logo=anthropic&logoColor=F5F0EB" />
  <img src="https://img.shields.io/badge/ChromaDB-2D1118?style=for-the-badge&logoColor=C9A0A0" />
  <img src="https://img.shields.io/badge/React-3D1520?style=for-the-badge&logo=react&logoColor=F5F0EB" />
  <img src="https://img.shields.io/badge/Node.js-2D1118?style=for-the-badge&logo=nodedotjs&logoColor=C9A0A0" />
  <img src="https://img.shields.io/badge/Docker-3D1520?style=for-the-badge&logo=docker&logoColor=F5F0EB" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2D1118?style=for-the-badge&logo=githubactions&logoColor=C9A0A0" />
  <img src="https://img.shields.io/badge/Streamlit-3D1520?style=for-the-badge&logo=streamlit&logoColor=F5F0EB" />
</p>

<div align="center">

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=ToshitDev&layout=compact&hide_border=true&bg_color=0d1117&title_color=C9A0A0&text_color=F5F0EB&langs_count=8" width="45%" />

</div>
