<div align="center">

<img src="assets/profile-hero.svg" width="100%" alt="Seoan, student developer and AI builder profile banner" />

<br />

[![GitHub](https://img.shields.io/badge/GitHub-seoan1024-181717?style=for-the-badge&logo=github)](https://github.com/seoan1024)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-seoan1024-FFD21E?style=for-the-badge&logo=huggingface&logoColor=111827)](https://huggingface.co/seoan1024)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-0EA5E9?style=for-the-badge&logo=vercel&logoColor=white)](https://seoan.vercel.app/)
[![Kyvo AI](https://img.shields.io/badge/Kyvo%20AI-Workspace-7C3AED?style=for-the-badge&logo=sparkles&logoColor=white)](https://kyvo-ai.vercel.app/)

<br />

`Korean LLMs` · `AI products` · `Learning in public`

</div>

---

## 👋 소개 · About me

<details>
<summary><strong>자세히 보기 · More details</strong></summary>

### 🇰🇷 한국어

안녕하세요, 서안입니다. 한국에서 코딩과 인공지능을 좋아하는 **중학교 3학년 학생 개발자**예요. 모델이 어떻게 학습하고 동작하는지 직접 구현하고 실험하는 걸 좋아합니다.

요즘은 **한국어 자연어 처리와 LLM**을 중심으로 공부하며, 모델 구조부터 데이터·학습·추론 파이프라인까지 프로젝트로 만들어 보고 있어요. 잘된 결과뿐 아니라 한계와 아직 확인하지 못한 점도 문서에 적으려고 합니다.

> 배우고, 만들고, 실험하고, 결과를 솔직하게 기록합니다.

### 🇬🇧 English

Hi, I’m Seoan, a **third-year middle school student and developer** in South Korea. I enjoy coding and exploring how AI models learn and work by building experiments myself.

My current focus is **Korean NLP and language models**. I like working across model design, data, training, and inference, and I try to document limitations and unverified results alongside progress.

> Learn, build, experiment, and document honestly.

</details>

## 🔭 현재 관심사 · Current interests

<details>
<summary><strong>자세히 보기 · More details</strong></summary>

### 🇰🇷 한국어

- 한국어 언어 모델의 구조와 학습 과정
- 데이터 준비부터 학습, 추론, 평가까지 이어지는 재현 가능한 파이프라인
- 제한된 하드웨어에서 메모리와 추론 효율을 개선하는 방법
- AI 기능을 실제로 써볼 수 있는 제품과 대화형 워크스페이스
- 결과와 함께 실패 사례, 한계, 진행 상태를 명확하게 문서화하기

### 🇬🇧 English

- Korean language model architectures and training
- Reproducible pipelines spanning data, training, inference, and evaluation
- Memory and inference efficiency on limited hardware
- Practical AI products and conversational workspaces
- Clear documentation of progress, failures, and limitations

</details>

## 🚀 프로젝트 · Projects

### 🏯 Hanok-LLM

[![Repository](https://img.shields.io/badge/Repo-Hanok--LLM-1D4ED8?style=flat-square&logo=github)](https://github.com/seoan1024/Hanok-LLM) [![Project site](https://img.shields.io/badge/Site-Hanok-0F766E?style=flat-square&logo=vercel)](https://hanok-llm.vercel.app/)

<details>
<summary><strong>자세히 보기 · More details</strong></summary>

### 🇰🇷 한국어

한국어 중심 언어 모델을 연구하고 실험하기 위한 모듈형 PyTorch 프로젝트입니다. 모델, 데이터, 학습, 추론, 평가, 내보내기 흐름을 나누어 살펴볼 수 있도록 구성하고 있습니다.

- Transformer 기반 모델과 사전학습·지도 미세조정(SFT) 워크플로
- 체크포인트 관리와 KV-cache 추론
- Hugging Face 호환 변환, GGUF 내보내기와 Ollama 로컬 실행 경로 탐구
- **학습된 모델 가중치는 아직 공개되지 않았으며, 학습·검증은 진행 중입니다.**

**기술 배지:**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=111827) ![Transformers](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=111827) ![GGUF](https://img.shields.io/badge/GGUF-Quantization-475569?style=flat-square) ![Ollama](https://img.shields.io/badge/Ollama-Local%20Inference-111827?style=flat-square)

### 🇬🇧 English

A modular PyTorch project for experimenting with Korean-focused language models. The repository separates model, data, training, inference, evaluation, and export workflows.

- Transformer model with pretraining and supervised fine-tuning (SFT) workflows
- Checkpoint management and KV-cache inference
- Exploring Hugging Face-compatible conversion, GGUF export, and local serving with Ollama
- **Trained model weights have not been released; training and validation are ongoing.**

</details>

### 🔬 Korean-llm

[![Repository](https://img.shields.io/badge/Research-Korean--llm-16A34A?style=flat-square&logo=github)](https://github.com/seoan1024/Korean-llm)

<details>
<summary><strong>자세히 보기 · More details</strong></summary>

### 🇰🇷 한국어

한국어 LLM의 구성 요소와 학습 방법을 직접 다뤄본 연구·실험 프로젝트입니다. PyTorch로 모델과 학습 흐름을 구현하고, 토크나이징·데이터 처리·학습 안정성을 실험했습니다. 이 과정에서 얻은 경험을 Hanok-LLM 개발에 연결하고 있습니다.

**기술 배지:**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![LLM](https://img.shields.io/badge/LLM-Research-475569?style=flat-square) ![Korean NLP](https://img.shields.io/badge/Korean-NLP-0F766E?style=flat-square)

### 🇬🇧 English

A research and experimentation project where I worked directly with Korean LLM components and training methods. I implemented model and training flows with PyTorch and explored tokenization, data processing, and training stability. Lessons from this project inform my work on Hanok-LLM.

</details>

### 🧪 NOVA-LM

[![Repository](https://img.shields.io/badge/Research-NOVA--LM-9333EA?style=flat-square&logo=github)](https://github.com/seoan1024/NOVA-LM)

<details>
<summary><strong>자세히 보기 · More details</strong></summary>

### 🇰🇷 한국어

독자적인 하이브리드 아키텍처를 바탕으로 효율적인 학습과 추론을 탐구하는 한국어 LLM 프로젝트입니다. 연구와 개발을 이어가는 중이며, 구현 상태와 결과는 저장소에서 확인할 수 있습니다.

### 🇬🇧 English

A Korean LLM project exploring efficient training and inference with a hybrid architecture. Research and development are ongoing; see the repository for its current implementation and results.

</details>

### 🌌 Aether-8B-A500M

[![Repository](https://img.shields.io/badge/Research-Aether--8B--A500M-6D28D9?style=flat-square&logo=github)](https://github.com/seoan1024/Aether-8B-A500M)

<details>
<summary><strong>자세히 보기 · More details</strong></summary>

### 🇰🇷 한국어

한국어 중심의 **희소 전문가 혼합(MoE) 언어 모델 연구 프로젝트**입니다. 사전학습과 지도 미세조정(SFT)을 위한 단일 디코더 구조와, 응답 안에서 검증·수정을 다루는 방식을 탐구합니다.

- 설계 규모: 전체 약 8.002B 파라미터, 토큰당 활성 약 499M
- 토크나이저, 사전학습, SFT, 평가를 잇는 학습 파이프라인
- 응답 내부 검증과 수정 흐름 실험
- **연구 단계이며 학습된 8B 가중치는 저장소에 포함되어 있지 않습니다.** 축소 실험에서 확인된 한계와 미검증 항목도 공개하고 있습니다.

**기술 배지:**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![CUDA](https://img.shields.io/badge/CUDA-GPU%20training-76B900?style=flat-square&logo=nvidia&logoColor=white) ![NCCL](https://img.shields.io/badge/NCCL-Multi--GPU-76B900?style=flat-square&logo=nvidia&logoColor=white) ![MoE](https://img.shields.io/badge/MoE-Sparse%20Experts-6D28D9?style=flat-square)

### 🇬🇧 English

A Korean-focused **Mixture-of-Experts (MoE) language model research project**. It explores a decoder architecture for pretraining and supervised fine-tuning (SFT), including a response flow that can learn verification and revision.

- Design target: about 8.002B total parameters and about 499M active parameters per token
- Training pipeline spanning tokenizer, pretraining, SFT, and evaluation
- Experiments with verification and revision inside generated responses
- **This is a research project; trained 8B weights are not included.** The repository also documents limitations observed in smaller experiments and items that remain unverified.

</details>

### ✨ Kyvo AI — 대화형 아티팩트 워크스페이스

[![Live app](https://img.shields.io/badge/Live-Kyvo%20AI-7C3AED?style=flat-square&logo=vercel)](https://kyvo-ai.vercel.app/)

<details>
<summary><strong>자세히 보기 · More details</strong></summary>

### 🇰🇷 한국어

대화로 문서·코드·표·슬라이드 등 **6종 결과물을 생성하고 편집하는 풀스택 AI 워크스페이스**입니다.

- **아티팩트 6종:** 문서, 코드, CSV/표, PPT 슬라이드, 차트, 커스텀 캔버스
- **메모리와 검색:** Core & Long-Term Memory, 출처 인용 웹 리서치, 스트리밍
- **프로젝트 격리:** 로그인 인증과 프로젝트별 독립 컨텍스트 및 아티팩트 공간

**제품 기능 배지:**

![Documents](https://img.shields.io/badge/Artifacts-Documents-2563EB?style=flat-square) ![Code](https://img.shields.io/badge/Artifacts-Code-334155?style=flat-square) ![Tables](https://img.shields.io/badge/Artifacts-CSV%20%26%20Tables-0F766E?style=flat-square) ![Slides](https://img.shields.io/badge/Artifacts-Slides-DB2777?style=flat-square) ![Charts](https://img.shields.io/badge/Artifacts-Charts-D97706?style=flat-square) ![Canvas](https://img.shields.io/badge/Artifacts-Custom%20Canvas-7C3AED?style=flat-square) ![Memory](https://img.shields.io/badge/Core%20%26%20Long--Term-Memory-0891B2?style=flat-square) ![Web research](https://img.shields.io/badge/Cited-Web%20Research-16A34A?style=flat-square) ![Streaming](https://img.shields.io/badge/Responses-Streaming-475569?style=flat-square) ![Auth](https://img.shields.io/badge/Projects-Isolated%20%26%20Authenticated-1D4ED8?style=flat-square)

### 🇬🇧 English

Kyvo AI is a full-stack conversational workspace for creating and editing **six kinds of artifacts**: documents, code, CSV/tables, slide decks, charts, and custom canvases.

- **Memory and search:** Core and Long-Term Memory, cited web research, and streaming responses
- **Project isolation:** sign-in authentication with separate context and artifact spaces for each project

</details>

### 🌐 Personal website

[![Portfolio](https://img.shields.io/badge/Visit-seoan.vercel.app-0284C7?style=flat-square&logo=vercel)](https://seoan.vercel.app/)

<details>
<summary><strong>자세히 보기 · More details</strong></summary>

### 🇰🇷 한국어

개인 웹사이트에 제 프로젝트와 관심사를 모으고 있습니다. 페이지와 내용을 계속 다듬고 있어요.

### 🇬🇧 English

My personal website collects my projects and interests. I continue to refine its pages and content.

</details>

## 🧰 기술 · Technologies

<details>
<summary><strong>기술 목록 펼치기 · Expand technology list</strong></summary>

### Languages & model development

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![Transformers](https://img.shields.io/badge/Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=111827) ![CUDA](https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white) ![NCCL](https://img.shields.io/badge/NCCL-76B900?style=for-the-badge&logo=nvidia&logoColor=white)

### LLM workflows & serving

![LLM](https://img.shields.io/badge/LLM-Research-475569?style=for-the-badge) ![NLP](https://img.shields.io/badge/Korean-NLP-0F766E?style=for-the-badge) ![SFT](https://img.shields.io/badge/SFT-Fine--tuning-7C3AED?style=for-the-badge) ![KV Cache](https://img.shields.io/badge/KV--Cache-Inference-2563EB?style=for-the-badge) ![GGUF](https://img.shields.io/badge/GGUF-Quantization-475569?style=for-the-badge) ![Ollama](https://img.shields.io/badge/Ollama-Local%20Serving-111827?style=for-the-badge&logo=ollama&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=111827)

### Web & developer tools

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111827) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white) ![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)

<sub>배지는 프로젝트 문서와 사용자가 알려준 정보를 기준으로 정리했습니다. 깊이와 사용 빈도는 도구마다 다릅니다. · Badges reflect tools and workflows mentioned in project documentation and supplied project details; experience varies by tool.</sub>

</details>

## 📊 활동 · Activity

<details>
<summary><strong>통계 보기 · Show stats</strong></summary>

<div align="center">
<img height="165" src="https://github-readme-stats.vercel.app/api?username=seoan1024&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github&locale=kr" alt="GitHub profile statistics" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=seoan1024&layout=compact&theme=tokyonight&hide_border=true&locale=kr" alt="Most used languages on GitHub" />
<br />
<img src="https://github-readme-streak-stats.herokuapp.com/?user=seoan1024&theme=tokyonight&hide_border=true&locale=ko" alt="GitHub contribution streak" />
</div>

</details>

## 🧭 다음 목표 · What I want to explore next

<details>
<summary><strong>자세히 보기 · More details</strong></summary>

### 🇰🇷 한국어

- 모델 학습과 평가를 더 재현하기 쉽게 만들기
- 한국어 데이터와 토크나이저를 더 깊게 실험하기
- 오픈소스 모델 파인튜닝과 도구 호출 기능 공부하기
- 결과, 실패, 한계를 함께 기록하기

### 🇬🇧 English

- Make model training and evaluation easier to reproduce
- Explore Korean datasets and tokenizers in more depth
- Learn more about fine-tuning open models and tool calling
- Document results, failures, and limitations together

</details>

## 🔗 링크 · Find me online

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-Repositories-181717?style=flat-square&logo=github)](https://github.com/seoan1024?tab=repositories)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Models-FFD21E?style=flat-square&logo=huggingface&logoColor=111827)](https://huggingface.co/seoan1024)
[![Hanok](https://img.shields.io/badge/Hanok-Project%20Site-0F766E?style=flat-square&logo=vercel)](https://hanok-llm.vercel.app/)
[![Kyvo](https://img.shields.io/badge/Kyvo-AI%20Workspace-7C3AED?style=flat-square&logo=vercel)](https://kyvo-ai.vercel.app/)
[![Portfolio](https://img.shields.io/badge/Personal-Website-0284C7?style=flat-square&logo=vercel)](https://seoan.vercel.app/)

<sub>읽어줘서 고마워요! · Thanks for stopping by! ✨</sub>

</div>
