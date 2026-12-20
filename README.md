<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=1B4F8A,0D1F3C&height=190&section=header&text=Fasih%20Shahid&fontSize=50&fontColor=ffffff&fontAlignY=36&desc=AI%20Engineer%20%C2%B7%20Agentic%20Systems%20%C2%B7%20LLM%20Evaluation&descAlignY=56&descColor=A8D8F8" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/fasih-shahid-53b194360)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:fasihshahid177@gmail.com)
![Location](https://img.shields.io/badge/Islamabad,_Pakistan-1B4F8A?style=for-the-badge&logo=googlemaps&logoColor=white)

</div>

## About me

I build AI systems that are tested before they ship: multi-agent workflows with a human in the loop, retrieval that is measured rather than assumed, and evaluation gates that catch regressions and prompt injection in CI.

- 🎓 BS Computer Science (Robotics & Automation) at **FAST-NUCES Islamabad**
- 💼 Former **Junior AI Engineer Intern** at **Bytebricks**: production ML pipelines and model deployment
- 🔭 Currently focused on **agent frameworks, LLM evaluation and red-teaming, and MLOps**
- 🤝 Open to **AI / ML Engineering** roles

## Featured projects

<table>
<tr>
<td width="50%" valign="top">

### 🛡️ [Gauntlet](https://github.com/FasihAbbasi04/gauntlet)
**LLM evaluation and red-teaming toolkit with a CI gate**

Compares prompt and model variants on your own test cases, attacks them with 150 red-team prompts across 5 categories, and reports pass rate (with 95% CI), cost per 1K requests and p95 latency. A GitHub Action fails pull requests when quality drops or attacks start working.

In a real run, two models that tied at 100% on the eval differed sharply under attack: the older one fell for direct prompt injection 6× as often.

`Python` `Gemini` `OpenRouter` `LLM-as-judge` `GitHub Actions`

[CI gate blocking a bad prompt](https://github.com/FasihAbbasi04/gauntlet/pull/1) · [Write-up](https://github.com/FasihAbbasi04/gauntlet/blob/main/docs/writeup.md)

</td>
<td width="50%" valign="top">

### 🤖 [GigBid](https://github.com/FasihAbbasi04/Fasihs-Gigbid)
**Multi-agent freelancer copilot with human approval**

Scouts jobs, flags scams and injected instructions, maps every job requirement to real portfolio evidence, prices the bid, and drafts a proposal in which every claim is verified against that evidence. Nothing is sent until a human approves it.

Two durable LangGraph graphs with interrupts, three MCP servers, six retrieval variants compared on a dev set, and evaluation gates in CI (52 tests + 5 end-to-end).

`LangGraph` `MCP` `RAG` `FastAPI` `React + TypeScript` `Docker`

[Architecture](https://github.com/FasihAbbasi04/Fasihs-Gigbid/blob/main/docs/ARCHITECTURE.md) · [Results](https://github.com/FasihAbbasi04/Fasihs-Gigbid/blob/main/docs/RESULTS.md)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 🧠 [NeuroLens](https://github.com/bobmediamarketing-glitch/FYP) · Final Year Project (FAST-NUCES, S26-022-R)
**Smartphone screening for Parkinson's and Alzheimer's disease from six short drawing tasks**

A full system, not just a model: a mobile app guides the user through consent, calibration and six drawing tasks; a FastAPI server runs quality checks, feature extraction and the models; results come back with SHAP explanations that name the movement features behind each prediction. Works with an ordinary finger on a phone screen, with no scanner, stylus or pressure sensor.

| Task | Data | Model | Accuracy | AUC |
|---|---|---|---|---|
| Parkinson's | ParkinsonHW, 58 people, finger on phone | Ensemble + deep sequence network | **96%** | **0.99** |
| Alzheimer's | DARWIN, phone-measurable features only | RF / SVM / XGBoost | **79%** | **0.86** |

<sub>Repeated stratified 10-fold cross-validation. Also re-implemented two published baselines and ran a cross-dataset external test (ParkinsonHW → PaHaW) to measure how far results generalise. Research screening tool, not a diagnostic device.</sub>

`scikit-learn` `XGBoost` `SHAP` `Deep learning` `OpenCV` `FastAPI` `JWT` `Expo / React Native` `Hugging Face Spaces` `pytest`

</td>
</tr>
</table>

## Tech stack

**AI / ML**<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=flat-square)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

**LLMs & agents**<br/>
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-4B5563?style=flat-square)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

**Backend, web & infra**<br/>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)

## Certifications

| Issuer | Certification |
|---|---|
| IBM | Machine Learning Professional Certificate |
| IBM | AI Engineering Professional Certificate |
| Microsoft | Azure AI Fundamentals (AI-900) |
| Google | Machine Learning Crash Course |
| Google | TensorFlow Developer Certificate |

<div align="center">

<br/>

**Let's build something reliable together.** &nbsp;·&nbsp; 📬 [fasihshahid177@gmail.com](mailto:fasihshahid177@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&color=1B4F8A,0D1F3C&height=90&section=footer" />

</div>
