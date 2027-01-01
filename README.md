<div align="center">

<img src="assets/profile-hero.svg" width="100%" alt="Seoan, student developer exploring Korean language models and AI products" />

[![GitHub](https://img.shields.io/badge/GitHub-seoan1024-181717?style=for-the-badge&logo=github)](https://github.com/seoan1024)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-seoan1024-FFD21E?style=for-the-badge&logo=huggingface&logoColor=111827)](https://huggingface.co/seoan1024)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-0EA5E9?style=for-the-badge&logo=vercel&logoColor=white)](https://seoan.vercel.app/)
[![Kyvo AI](https://img.shields.io/badge/Kyvo%20AI-Workspace-7C3AED?style=for-the-badge&logo=sparkles&logoColor=white)](https://kyvo-ai.vercel.app/)

**한국어 LLM · AI 제품 · 직접 만들고 기록하기**  
**Korean LLMs · AI products · Learning in public**

</div>

---

## 소개 · About me

### 한국어

안녕하세요. 저는 한국에서 공부하며 코딩과 AI를 탐구하는 학생 개발자 서안입니다. 모델이 어떻게 학습하고 답을 만드는지 궁금해 직접 작은 실험과 프로젝트를 만들고 있습니다.

요즘은 한국어 자연어 처리와 언어 모델에 관심이 많습니다. 모델 구조와 데이터 준비부터 학습, 추론, 평가까지 이어지는 과정을 살펴보고, 잘된 결과뿐 아니라 한계와 아직 확인하지 못한 점도 함께 기록하려고 합니다.

### English

Hi, I’m Seoan, a student developer in South Korea. I enjoy learning how software and AI systems work by building small experiments and turning the useful ones into projects.

My current focus is Korean natural language processing and language models. I’m interested in the full path from model design and data preparation to training, inference, and evaluation. I try to document what worked, what failed, and what still needs to be verified so that project progress is easier to understand and reproduce.

> Learn by building, test ideas with care, and write down what the results actually show.

## 관심 분야 · Current interests

### 한국어

- 한국어 언어 모델의 구조와 학습 방법
- 데이터 준비부터 학습과 평가까지 재현 가능한 실험 흐름
- 제한된 하드웨어에서 메모리와 추론 효율 개선하기
- 실제로 사용할 수 있는 AI 제품과 대화형 작업 공간 만들기
- 결과와 함께 실패, 제약, 미검증 항목을 분명하게 기록하기

### English

- Korean language model architectures, tokenization, and training methods
- Reproducible workflows that connect data preparation, training, inference, and evaluation
- Memory use and inference efficiency on limited hardware
- Practical AI products and conversational workspaces that help people complete real tasks
- Clear project notes that include results, failures, limitations, and open questions

## 주요 프로젝트 · Featured projects

<img src="assets/project-map.svg" width="100%" alt="Map of Seoan's language model research and AI workspace projects" />

### Hanok-LLM

[Repository](https://github.com/seoan1024/Hanok-LLM) · [Project site](https://hanok-llm.vercel.app/)

**한국어:** 한국어 중심 언어 모델을 실험하기 위한 모듈형 PyTorch 프로젝트입니다. 모델, 데이터, 학습, 추론, 평가, 내보내기 흐름을 나누어 살펴볼 수 있도록 구성하고 있습니다.

**English:** Hanok-LLM is a modular PyTorch project for experimenting with Korean-focused language models. Its goal is to make the main parts of an experiment—model code, data handling, training, inference, evaluation, and export—easier to inspect and improve independently.

- Transformer-based model experiments with pretraining and supervised fine-tuning (SFT) workflows
- Checkpoint handling and KV-cache inference experiments
- Exploring Hugging Face-compatible conversion, GGUF export, and local serving with Ollama
- Training and validation are ongoing. Trained model weights have not been released.

### Korean-llm

[Research repository](https://github.com/seoan1024/Korean-llm)

**한국어:** 한국어 LLM의 구성 요소와 학습 방법을 직접 구현하고 실험하는 연구 저장소입니다. 토크나이저, 데이터 처리, 학습 안정성에 대한 시행착오를 기록하며 Hanok-LLM 개발의 기반으로 활용하고 있습니다.

**English:** Korean-llm is a research repository for hands-on experiments with Korean LLM components and training methods. I use it to explore model and training flows in PyTorch, investigate tokenization and data processing, and learn how implementation choices affect training stability. Lessons from these experiments inform the ongoing Hanok-LLM work.

### NOVA-LM

[Research repository](https://github.com/seoan1024/NOVA-LM)

**한국어:** 효율적인 학습과 추론을 위한 하이브리드 구조를 탐색하는 한국어 LLM 프로젝트입니다. 구현과 연구를 진행 중이며 현재 코드와 실험 결과는 저장소에서 확인할 수 있습니다.

**English:** NOVA-LM explores a hybrid architecture for efficient training and inference in a Korean-focused language model. The project is still under development; consult the repository for the current implementation and experiment status.

### Aether-8B-A500M

[Research repository](https://github.com/seoan1024/Aether-8B-A500M)

**한국어:** 사전 학습과 지도 미세 조정(SFT)을 위한 한국어 중심 Mixture-of-Experts(MoE) 언어 모델 연구 프로젝트입니다. 응답 안에서 검증과 수정을 학습시키는 흐름도 탐구합니다.

**English:** Aether-8B-A500M is a Korean-focused Mixture-of-Experts (MoE) language model research project. It explores a decoder architecture for pretraining and supervised fine-tuning (SFT), along with response flows that include verification and revision.

- Design target: about 8.002B total parameters and about 499M active parameters per token
- Planned workflow spans tokenizer development, pretraining, SFT, and evaluation
- Experiments explore verification and revision within generated responses
- This is a research project. Trained 8B weights are not included; results and limitations from smaller experiments are documented in the repository.

### Kyvo AI

[Open the live workspace](https://kyvo-ai.vercel.app/)

**한국어:** 문서, 코드, 표, 슬라이드, 차트, 커스텀 캔버스 등 여섯 종류의 결과물을 만들고 편집하는 대화형 AI 작업 공간입니다. 프로젝트별 공간을 분리하고 메모리, 출처가 표시된 웹 리서치, 스트리밍 응답을 지원합니다.

**English:** Kyvo AI is a full-stack conversational workspace for creating and editing six kinds of artifacts: documents, code, CSV and tables, slide decks, charts, and custom canvases. It combines project-specific context and artifact spaces with memory, cited web research, and streaming responses.

### Personal website

[Visit seoan.vercel.app](https://seoan.vercel.app/)

**한국어:** 프로젝트와 관심 분야를 모아 소개하는 개인 웹사이트입니다. 페이지와 콘텐츠를 계속 다듬고 있습니다.

**English:** My personal website brings together selected projects and interests. I continue to refine its pages and content as my work develops.

## 프로젝트 작업 흐름 · Project workflow

<img src="assets/project-workflow.svg" width="100%" alt="A four-step workflow from exploring an idea to documenting and iterating on an experiment" />

### 한국어

아이디어를 작은 실험으로 나누고, 구현한 뒤 결과를 확인합니다. 다음 사람이 현재 상태를 이해할 수 있도록 실행 방법과 제약도 함께 정리합니다.

### English

I break an idea into a small experiment, implement it, and inspect the outcome. I then record the setup, observations, and known constraints so the next iteration has a clear starting point.

## 기술 · Technologies

<details>
<summary><strong>기술 목록 보기 · Expand technology list</strong></summary>

### 모델과 ML · Models and ML

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![Transformers](https://img.shields.io/badge/Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=111827) ![CUDA](https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white) ![NCCL](https://img.shields.io/badge/NCCL-76B900?style=for-the-badge&logo=nvidia&logoColor=white)

### LLM 흐름과 서빙 · LLM workflows and serving

![Korean NLP](https://img.shields.io/badge/Korean-NLP-0F766E?style=for-the-badge) ![SFT](https://img.shields.io/badge/SFT-Fine--tuning-7C3AED?style=for-the-badge) ![KV Cache](https://img.shields.io/badge/KV--Cache-Inference-2563EB?style=for-the-badge) ![GGUF](https://img.shields.io/badge/GGUF-Quantization-475569?style=for-the-badge) ![Ollama](https://img.shields.io/badge/Ollama-Local%20Serving-111827?style=for-the-badge&logo=ollama&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=111827)

### 웹과 개발 도구 · Web and developer tools

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111827) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white) ![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)

<sub>한국어: 배지는 프로젝트 문서와 소개에 언급된 도구와 흐름을 나타냅니다. 도구별 사용 경험은 다를 수 있습니다.</sub>  
<sub>English: These badges reflect tools and workflows mentioned in project documentation. My experience varies by tool.</sub>

</details>

## GitHub 활동 · GitHub activity

<details>
<summary><strong>통계 보기 · Show profile stats</strong></summary>

<div align="center">
<img height="165" src="https://github-readme-stats.vercel.app/api?username=seoan1024&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github&locale=ko" alt="GitHub profile statistics" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=seoan1024&layout=compact&theme=tokyonight&hide_border=true&locale=ko" alt="Most used languages on GitHub" />
<br />
<img src="https://github-readme-streak-stats.herokuapp.com/?user=seoan1024&theme=tokyonight&hide_border=true&locale=ko" alt="GitHub contribution streak" />
</div>

</details>

## 앞으로 탐구할 것 · What I want to explore next

### 한국어

- 학습과 평가 과정을 더 쉽게 재현할 수 있도록 만들기
- 한국어 데이터와 토크나이저를 더 깊게 실험하기
- 오픈 모델 미세 조정과 도구 호출 기능 익히기
- 결과와 실패, 한계를 함께 기록하고 공유하기

### English

- Make model training and evaluation easier for others to reproduce
- Explore Korean datasets and tokenizers in greater depth
- Learn more about fine-tuning open models and building tool-calling workflows
- Share results alongside failures, limitations, and open questions

## 링크 · Find me online

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-Repositories-181717?style=flat-square&logo=github)](https://github.com/seoan1024?tab=repositories)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Models-FFD21E?style=flat-square&logo=huggingface&logoColor=111827)](https://huggingface.co/seoan1024)
[![Hanok](https://img.shields.io/badge/Hanok-Project%20Site-0F766E?style=flat-square&logo=vercel)](https://hanok-llm.vercel.app/)
[![Kyvo](https://img.shields.io/badge/Kyvo-AI%20Workspace-7C3AED?style=flat-square&logo=vercel)](https://kyvo-ai.vercel.app/)
[![Portfolio](https://img.shields.io/badge/Personal-Website-0284C7?style=flat-square&logo=vercel)](https://seoan.vercel.app/)

들러 주셔서 감사합니다! · Thanks for stopping by!

</div>
