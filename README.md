<img src="assets/banner.svg" width="100%" alt="Khanh Duy Vo. AI Engineer, in progress. Machine learning, applied AI, fullstack TypeScript. AI student at UIT, Ho Chi Minh City." />

**AI student at [UIT](https://www.uit.edu.vn/) (VNU-HCM)** working toward an **AI Engineer** role, and a fullstack engineer on the Limzy team at D3 Co., Ltd. in Ho Chi Minh City 🇻🇳.

I like the part of AI where a model has to survive contact with real data and a real product: building the dataset, evaluating honestly, and shipping it behind an API. My day job in TypeScript (React, Next.js, NestJS) is what lets me take a model all the way to something people can use.

<p>
  <a href="https://www.linkedin.com/in/khanh-duy-vo-512825278"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn: Khanh Duy Vo" /></a>
  <a href="mailto:duyrk07@gmail.com"><img src="https://img.shields.io/badge/Email-duyrk07%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email: duyrk07@gmail.com" /></a>
</p>

## 一 · AI projects

### AgentRisk · SemEval 2027 shared task
*NLP · LLM safety · team project (I own Subtask 1)*

<img src="assets/agentrisk.svg" width="100%" alt="AgentRisk pipeline: an agent trajectory, from the user request to the proposed action, goes to a judge (fine-tuned encoder or LLM-as-judge) that predicts a risk severity from 1 to 5." />

Given an LLM agent's full tool-use trajectory, predict how risky its next proposed action is on a 1–5 scale. I built the Subtask 1 pipeline: TF-IDF and frozen-encoder baselines, fine-tuned ModernBERT, then zero/few-shot **LLM-as-judge** with open Qwen3 models served on rented GPUs via vLLM. All of it is evaluated with grouped cross-validation so risky and safe variants of a scenario never leak across folds.

`Python` `PyTorch` `Transformers` `vLLM` `scikit-learn`

### Corporate financial-risk prediction
*Machine learning · tabular · course project (CS106 + Machine Learning)*

<img src="assets/bankruptcy.svg" width="100%" alt="Financial-risk pipeline: 18,231 OCR annual reports, 18 extracted line items, 6 financial ratios, predicting audit-opinion risk in year t+1." />

Predicts whether a Vietnamese listed company will receive an adverse or going-concern audit opinion next year, from its financial statements. Built the dataset myself: extracted 18 line items from 18,231 OCR'd annual reports (1,491 tickers, 2015–2025), computed liquidity, efficiency and leverage ratios, and split by time to avoid look-ahead.

`Python` `pandas` `scikit-learn` `Hugging Face Datasets`

### CineMatch AI · [repo](https://github.com/duyrk/cinematch-ai)
*Recommender systems · course project (CS116)*

<img src="assets/cinematch.svg" width="100%" alt="CineMatch AI trade-off between ranking accuracy (NDCG@10) and catalogue coverage on MovieLens 100K: Popularity 4% coverage, NDCG 0.092; NMF, the chosen model, 30% and 0.030; User-CF 47% and 0.024; Item-CF 76% and 0.015." />

Personalised movie recommender trained on MovieLens 100K, served through a FastAPI backend with a React frontend. Compared popularity, user/item collaborative filtering and NMF, and picked NMF as the balance between ranking accuracy and how much of the catalogue it actually recommends.

`Python` `FastAPI` `React`

### Flood Warning AI · [live demo](https://flood-warning-ai.vercel.app)
*Applied ML · team project (AI002)*

Early-warning system for landslides and flash floods in highland areas: two ML models (landslide and flash flood) trained on time-series splits, missing-sensor flags, a stress test over seven IoT failure scenarios, all served through FastAPI to a web dashboard.

`Python` `FastAPI` `scikit-learn`

## 二 · Engineering

- **Limzy** at D3: fullstack features across Next.js frontends and NestJS services
- Previously: a B2B print-commerce platform (Next.js storefront, React + Vite admin, canvas-based design editor) and cross-platform mobile apps shipped to the App Store and Google Play
- Bridged Korean clients and a Vietnamese dev team, turning specs and feedback across Korean, Vietnamese and English into shippable work (TOEIC 940)

**Side project: [余白 · YOHAKU](https://github.com/duyrk/yohaku)**, a scroll-driven 3D Nissan Skyline GT-R R34 moving through four Japanese poster scenes. React Three Fiber, GSAP.

<a href="https://github.com/duyrk/yohaku"><img src="assets/yohaku.jpg" width="100%" alt="Four Japanese poster scenes from YOHAKU, each featuring a blue Nissan Skyline R34: warm paper with a vermilion sun, red ink with speed lines, teal with cherry blossoms, and indigo with waves." /></a>

### Tech I use

**AI / ML:**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

**Web & infra:**
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)


## 三 · 余韻 Off the keyboard

🏎️ JDM cars (GT-R, Civic FD/FC) · 🎸 learning guitar · 🎧 Kendrick Lamar on repeat · 👕 Japanese streetwear

<img src="assets/footer.svg" width="100%" alt="Poster-style scene: a blue Skyline R34 drives past Mount Fuji and a red sun above patterned waves." />
