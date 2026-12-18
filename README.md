<div align="center">

<img src="assets/hero.svg" alt="Dhanashree Patil, aspiring software developer in AI/ML, full-stack and civic-tech" width="100%"/>

<a href="https://github.com/dhanashreep7853"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&pause=1800&color=22D3EE&center=true&vCenter=true&width=700&lines=I+build+and+deploy+real+products;AI%2FML+%C2%B7+NLP+%C2%B7+Full-Stack+%C2%B7+CivicTech;Hackathon+builder.+Future+founder." alt="Typing animation: I build and deploy real products. AI/ML, NLP, Full-Stack, CivicTech. Hackathon builder. Future founder."/></a>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0b0d12)](https://linkedin.com/in/dhanashree-patil-28879932a)
[![Email](https://img.shields.io/badge/Email-Say_hello-8b5cf6?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0b0d12)](mailto:pdhanshree84@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-my__portfolio-22d3ee?style=for-the-badge&logo=github&logoColor=white&labelColor=0b0d12)](https://github.com/dhanashreep7853/my_portfolio)

</div>

<p align="center">
  <a href="#-featured-projects">Projects</a> &nbsp;·&nbsp;
  <a href="#-tech-stack">Stack</a> &nbsp;·&nbsp;
  <a href="#-achievements">Achievements</a> &nbsp;·&nbsp;
  <a href="#-open-source--learning">Open Source</a> &nbsp;·&nbsp;
  <a href="#-github-stats">Stats</a> &nbsp;·&nbsp;
  <a href="#-contact">Contact</a>
</p>

<img src="assets/divider.svg" alt="" width="100%"/>

## 👋 About

I'm a **Computer Engineering (Data Science)** student at Vidyavardhini College of Engineering & Technology (graduating 2028, CGPA 8.3).

I like turning real problems into working software: a civic complaint platform, a fraud detector, a news classifier, a factory dashboard. My interests are **AI/ML, NLP, Java, backend and full-stack development**, and my long-term goal is to **found a company that builds impactful technology**.

> I don't just learn technologies. I experiment, build, deploy, compete, collaborate and continuously improve.

<img src="assets/divider.svg" alt="" width="100%"/>

## 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 🏛️ MunCivic
**Civic complaint management platform**

Citizens report local issues; administrators track and resolve them. AI helps classify image and voice complaints.

- Complaint submission with unique IDs and status tracking
- GPS tagging and admin dashboard
- Gemini-powered image/voice classification and English description generation

`Python` `Flask` `PostgreSQL` `Neon` `Cloudinary` `Gemini AI`

**Status:** Deployed

[**Live demo**](https://muncivic.onrender.com) · [Source](https://github.com/dhanashreep7853/MunCivic)

</td>
<td width="50%" valign="top">

### 🛡️ Byte Busters: Fraud Detector
**Fraud detection on imbalanced transaction data**

Explores how to find rare fraudulent transactions and tune decision thresholds.

- CatBoost model with five-fold validation
- Threshold optimization
- Interactive Plotly/Streamlit dashboard
- Out-of-fold F1: **0.3488** (a hard, imbalanced problem, and a baseline I'm working to improve)

`Python` `Pandas` `NumPy` `CatBoost` `Scikit-learn` `Plotly` `Streamlit`

**Status:** Deployed

[**Live demo**](https://bytebustersfraudtransactiondetector.streamlit.app/) · [Source](https://github.com/dhanashreep7853/ByteBusters_FraudTransactionDetector)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📰 NewsLens AI
**News classification and summarization**

Sorts articles into categories and produces short AI summaries.

- Classification into 8 categories (TF-IDF + Scikit-learn)
- Article summarization via Groq API
- Streamlit interface

`Python` `NLP` `Scikit-learn` `TF-IDF` `Groq API` `Streamlit`

**Status:** Deployed

[**Live demo**](https://newslens-ai-gddp2w5ztm9xiocxwtvmzp.streamlit.app/) · [Source](https://github.com/dhanashreep7853/newslens-ai)

</td>
<td width="50%" valign="top">

### 🏭 FactoryPulse
**Smart factory intelligence dashboard**

Machine monitoring and analytics for manufacturing.

- FastAPI backend with PostgreSQL and SQLAlchemy
- React + TypeScript + Vite frontend with Recharts
- Direction: machine monitoring, factory analytics, industrial insights

`FastAPI` `React` `TypeScript` `PostgreSQL` `SQLAlchemy` `Vite` `Recharts`

**Status:** In development

[Source](https://github.com/dhanashreep7853/FactoryPulse)

</td>
</tr>
</table>

### 🧭 How MunCivic works

```mermaid
flowchart LR
    A[Citizen submits<br/>text, image or voice] --> B[Flask backend]
    B --> C[Gemini AI<br/>classify + describe]
    B --> D[(PostgreSQL on Neon)]
    B --> E[Cloudinary<br/>image storage]
    D --> F[Admin dashboard]
    F --> G[Status updates<br/>tracked by complaint ID]
```

### 🧭 How Byte Busters works

```mermaid
flowchart LR
    A[Transaction data] --> B[Pandas / NumPy<br/>preprocessing]
    B --> C[CatBoost<br/>5-fold validation]
    C --> D[Threshold<br/>optimization]
    D --> E[Streamlit + Plotly<br/>dashboard]
```

<img src="assets/divider.svg" alt="" width="100%"/>

## 🏆 Achievements

| | |
|---|---|
| 🥉 **2nd Runner-Up, TCET Ideathon** | **Tejaswini**: an offline emergency communication concept using Bluetooth Low Energy, Wi-Fi Direct fallback and AES-256-GCM encryption. |
| 🛰️ **Smart India Hackathon 2026** | Participated with a team on an ISRO problem statement. |
| ⚡ **Hackathons & competitions** | Regular participant in technical competitions, building and shipping AI/ML, NLP and CivicTech projects. |

<img src="assets/divider.svg" alt="" width="100%"/>

## 🧰 Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-0b0d12?style=for-the-badge&logo=python&logoColor=22d3ee)
![Java](https://img.shields.io/badge/Java-0b0d12?style=for-the-badge&logo=openjdk&logoColor=22d3ee)
![TypeScript](https://img.shields.io/badge/TypeScript-0b0d12?style=for-the-badge&logo=typescript&logoColor=22d3ee)
![JavaScript](https://img.shields.io/badge/JavaScript-0b0d12?style=for-the-badge&logo=javascript&logoColor=22d3ee)
![SQL](https://img.shields.io/badge/SQL-0b0d12?style=for-the-badge&logo=postgresql&logoColor=22d3ee)

![Flask](https://img.shields.io/badge/Flask-0b0d12?style=for-the-badge&logo=flask&logoColor=8b5cf6)
![FastAPI](https://img.shields.io/badge/FastAPI-0b0d12?style=for-the-badge&logo=fastapi&logoColor=8b5cf6)
![React](https://img.shields.io/badge/React-0b0d12?style=for-the-badge&logo=react&logoColor=8b5cf6)
![Vite](https://img.shields.io/badge/Vite-0b0d12?style=for-the-badge&logo=vite&logoColor=8b5cf6)
![Streamlit](https://img.shields.io/badge/Streamlit-0b0d12?style=for-the-badge&logo=streamlit&logoColor=8b5cf6)

![Pandas](https://img.shields.io/badge/Pandas-0b0d12?style=for-the-badge&logo=pandas&logoColor=22d3ee)
![NumPy](https://img.shields.io/badge/NumPy-0b0d12?style=for-the-badge&logo=numpy&logoColor=22d3ee)
![scikit-learn](https://img.shields.io/badge/scikit--learn-0b0d12?style=for-the-badge&logo=scikitlearn&logoColor=22d3ee)
![Plotly](https://img.shields.io/badge/Plotly-0b0d12?style=for-the-badge&logo=plotly&logoColor=22d3ee)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0b0d12?style=for-the-badge&logo=postgresql&logoColor=8b5cf6)
![Git](https://img.shields.io/badge/Git-0b0d12?style=for-the-badge&logo=git&logoColor=8b5cf6)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0b0d12?style=for-the-badge&logo=githubactions&logoColor=8b5cf6)

</div>

<img src="assets/divider.svg" alt="" width="100%"/>

## 🌱 Open Source & Learning

- **Learning in public:** completed several [GitHub Skills](https://skills.github.com/) courses (Actions, Pages, Codespaces, pull-request review, merge conflicts, Copilot). These are guided practice, not open-source contributions.
- **Exploring real codebases:** studying large open-source projects such as OpenMRS and Apache Dubbo to learn how production software is structured.
- **Currently learning:** Java and backend engineering, deeper ML evaluation, DevOps basics.
- **Currently building:** FactoryPulse, and improving the fraud-detection model.

<img src="assets/divider.svg" alt="" width="100%"/>

## 📊 GitHub Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=dhanashreep7853&show_icons=true&hide_border=true&bg_color=0b0d12&title_color=22d3ee&icon_color=8b5cf6&text_color=c9d1db" alt="GitHub stats for dhanashreep7853"/>
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=dhanashreep7853&layout=compact&hide_border=true&bg_color=0b0d12&title_color=22d3ee&text_color=c9d1db" alt="Most used languages"/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=dhanashreep7853&theme=dark&hide_border=true&background=0b0d12&ring=8b5cf6&fire=22d3ee&currStreakLabel=22d3ee" alt="GitHub contribution streak" height="150"/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=dhanashreep7853&bg_color=0b0d12&color=c9d1db&line=22d3ee&point=8b5cf6&area=true&area_color=22d3ee&hide_border=true" alt="GitHub contribution activity graph" width="100%"/>

</div>

<sub>Stat cards use third-party services; if one fails to load, refresh later. Your [profile](https://github.com/dhanashreep7853) always shows the real numbers.</sub>

<img src="assets/divider.svg" alt="" width="100%"/>

## 📫 Contact

Open to internships, collaborations, hackathon teams and open-source work.

**Email:** [pdhanshree84@gmail.com](mailto:pdhanshree84@gmail.com) &nbsp;·&nbsp; **LinkedIn:** [dhanashree-patil](https://linkedin.com/in/dhanashree-patil-28879932a)

<img src="assets/footer.svg" alt="Experiment, build, deploy, improve" width="100%"/>
