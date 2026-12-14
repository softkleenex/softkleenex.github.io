---
title: "MedGemma 임상 RAG 번역"
subtitle: "의료 VLM 출력을 환자가 읽을 수 있는 언어로 번역하기"
date: 2026-02-21
category: "Kaggle"
description: "방사선 리포트를 임상 리포트와 환자용 설명으로 나눠 내는 dual-agent RAG 파이프라인. 인증·경로 문제와 싸운 기록과, README에 적은 난이도 개선치의 비교 기준이 실은 코드에 박힌 상수였다는 되짚음."
repo: "kaggle-medgemma-clinical-rag-pipeline"
date_basis: "저장소 생성일"
---

이 프로젝트는 Kaggle `MedGemma Impact Challenge`에서 만든 의료 VLM + RAG 파이프라인 회고다. 목표는 방사선 리포트와 의료 이미지를 읽고, 임상적 판단을 돕는 구조화된 보고서와 환자가 이해하기 쉬운 설명을 함께 만드는 것이었다.

의료 도메인에서 AI를 쓴다는 건 단순히 모델을 붙이는 일이 아니었다. 임상 용어는 정확해야 하고, 환자용 설명은 불안을 키우지 않아야 하며, cloud notebook 환경에서는 인증, 파일 경로, multimodal token 처리 같은 엔지니어링 문제가 계속 튀어나왔다.

그래서 이 프로젝트의 핵심은 "MedGemma를 써봤다"가 아니라, 제한된 Kaggle 환경에서 VLM, RAG, agentic workflow를 끝까지 실행 가능한 파이프라인으로 묶었다는 점이다.

## 문제의식

방사선 리포트는 의료진에게는 정확한 문서지만, 환자에게는 너무 어렵다. 예를 들어 `periventricular white matter changes` 같은 표현은 임상적으로는 의미가 있지만, 환자 입장에서는 무엇이 위험하고 무엇을 해야 하는지 바로 이해하기 어렵다.

이 프로젝트에서는 두 단계 agent를 나눴다.

| Agent              | 역할                                                                 |
| ------------------ | -------------------------------------------------------------------- |
| Sentinel-Clinician | VLM이 scan/report를 읽고 RAG로 근거를 보강해 임상 triage report 생성 |
| Sentinel-Guide     | 임상 결과를 환자 친화적 설명으로 번역하고 다음 행동을 안내           |

중요한 건 환자용 설명이 의료 판단을 대체하지 않는다는 점이다. 이 파이프라인은 진단을 자동 확정하는 시스템이 아니라, 의료진과 환자 사이의 언어적 간극을 줄이는 보조 도구에 가깝다.

## 측정했다고 적어 둔 것

repo README에는 Flesch-Kincaid Grade Level 기준으로 설명 난이도를 비교한 결과가 남아 있다.

| 출력                | Grade level | 해석                           |
| ------------------- | ----------: | ------------------------------ |
| Clinical baseline   |        15.3 | 대학원 수준에 가까운 의료 문체 |
| Patient translation |         7.2 | 일반인이 읽기 쉬운 수준        |

수치만 보면 약 `53%` 정도 언어 복잡도를 낮춘 셈이다. 그런데 노트북을 열어 보면 이 표는 절반만 측정값이다. `run_pipeline` 안에서 등급을 다루는 줄은 `grade = textstat.flesch_kincaid_grade(patient_sum)`과 `improvement = 15.3 - grade` 둘뿐이다. 환자용 설명 쪽 `7.2`는 실제로 잰 값이 맞지만, 비교 기준인 `15.3`은 임상 리포트를 잰 값이 아니라 코드에 박아 둔 상수다. 같이 적어 둔 `100% clinical fidelity`도 어디에서도 측정되지 않는다.

비교의 한쪽을 고정해 두면 그 뒤의 퍼센트는 모델이 아니라 상수가 결정한다. 임상 리포트가 실제로 Grade 11이었든 18이었든 README의 숫자는 똑같이 나온다. 공개된 숫자가 무엇을 기준으로 잰 값인지 확인하는 작업은 [Upstage Document Parse 독립 검증](/posts/2026-document-parse-independent-audit/)에서 리더보드를 공식 평가기로 다시 채점하며 한 번 더 했다.

남아 있는 산출물은 두 건뿐이다. 실행 셀이 `df = pd.read_json(vqa_json).head(2)`로 데이터셋 앞 두 건만 돌기 때문이다. 그리고 저장하는 것도 3단계 중 둘뿐이다. `f.write(f"# {sample_id}\n{final_clin}\n\n{patient_sum}")` 한 줄이라, 첫 단계 관찰 결과는 파일에 남지 않는다. 그 네 칸을 열어 보면 파이프라인이 실제로 어디까지 갔는지가 보인다.

![저장된 샘플 2건의 임상 리포트와 환자용 설명 네 칸. synpic54610은 두 칸 다 내용은 나왔지만 토큰 상한에서 문장 중간에 끊겼다. synpic29265는 임상 리포트가 좌폐 음영 가능성과 추가 평가 필요를 적어 놓고도 마지막 줄 판정은 NORMAL이라고 쓰고, 환자용 설명 자리에는 설명 대신 unused94 thought로 시작하는 내부 사고 블록이 저장됐다. README의 Grade 15.3은 측정값이 아니라 노트북에 improvement = 15.3 - grade로 박힌 상수다.](/assets/kaggle-medgemma-clinical-rag-pipeline/saved-output-audit.png)

네 칸 중 셋이 토큰 상한에서 끊겼다. 더 나쁜 건 나머지 둘이다. 흉부 X-ray 쪽 임상 리포트는 자기 소견에 "좌폐에 음영 가능성, 추가 평가 필요"를 적어 놓고 마지막 줄에서 `**Final Answer:** The final answer is $\boxed{NORMAL}$`로 끝난다. 수학 문제 답안 서식이 그대로 나온 것도 그렇지만, 추가 평가가 필요하다고 써 놓고 정상으로 분류한 쪽이 더 문제다. 같은 샘플의 환자용 설명 자리에는 설명 대신 `<unused94>thought`로 시작하는 내부 사고 블록이 들어 있다. "환자에게 어떻게 번역할지"를 정리한 메모이지 환자에게 줄 문장이 아니다.

그러니 `7.2`가 어떤 글의 등급인지도 다시 봐야 한다. `textstat`은 `patient_sum`에 그대로 걸리므로, 저 사고 블록이 나온 샘플에서는 사고 블록의 읽기 등급을 잰다.

여기서 남길 교훈은 두 개다. 첫째, 개선 폭을 말하려면 비교 기준도 같이 재야 한다. 한쪽이 상수면 그건 측정이 아니라 설정이다. 둘째, 지표를 계산하기 전에 출력이 지표를 계산해도 되는 물건인지부터 봐야 한다. 읽기 등급은 글이 끊겼는지, 그게 애초에 환자용 문장이긴 한지를 알려 주지 않는다. 의료 AI에서 "환자가 이해할 수 있는가"를 따로 목표로 삼은 것 자체는 맞는 방향이었지만, 그걸 숫자 하나로 접은 게 이 저장소의 약한 고리다.

## 제일 크게 막힌 것들

### 1. Kaggle secret과 401 Unauthorized

MedGemma 계열 모델은 gated model access가 필요했다. 라이선스를 수락했는데도 Kaggle notebook에서 `401 Unauthorized`가 반복됐다. 원인은 단순히 토큰이 틀린 게 아니라, Kaggle `UserSecretsClient`, notebook cell 실행 순서, `transformers` 모델 초기화 타이밍이 미묘하게 엇갈리는 문제였다.

해결은 "atomic execution"이었다. 여러 cell에 흩어진 초기화를 믿지 않고, token 주입, `HF_TOKEN`/`HUGGINGFACE_HUB_TOKEN` 설정, `huggingface_hub.login()`, 모델 로딩을 하나의 단단한 실행 흐름으로 묶었다. 예쁘지는 않지만, cloud notebook에서는 이런 방어적 설계가 훨씬 중요했다.

### 2. VLM image token mismatch

초기 multimodal prompt는 `Prompt contained 0 image tokens but received 1 images` 같은 에러로 깨졌다. 사람이 보기엔 `<image>` 문자열을 넣으면 될 것 같지만, VLM 입장에서는 내부 `image_token_id`와 processor 규약이 맞아야 한다.

결국 manual string prompt를 버리고 `processor.apply_chat_template()` 기반의 structured input으로 바꿨다. image와 text를 dictionary 구조로 넣어 processor가 pixel value와 text token을 함께 맞추게 하니 visual reasoning이 정상화됐다. 이 부분은 "모델을 아는 것"보다 "processor contract를 지키는 것"이 더 중요했던 지점이다.

### 3. RAG pathing trap

FAISS 기반 RAG engine은 Kaggle dataset mount 경로 때문에 자주 깨졌다. `/kaggle/input/...` 아래 경로가 세션마다 달라질 수 있는데, absolute path를 박아두면 바로 `FileNotFoundError`가 난다.

해결은 `os.walk` 기반 dynamic discovery였다. `/kaggle/input` 전체를 훑고, 파일명과 확장자 heuristic으로 필요한 MedQuAD 자료를 찾게 했다. 멋진 알고리즘은 아니지만, ephemeral cloud filesystem에서는 이런 resilience가 실제 완성도를 갈랐다.

## 회고

이 프로젝트에서 제일 크게 배운 건 RAG와 VLM은 모델 품질만으로 완성되지 않는다는 점이다. 인증, tokenization, pathing, notebook execution state 같은 작은 엔지니어링 문제가 하나라도 흔들리면 전체 pipeline이 바로 멈춘다. 같은 종류의 벽을 [Stanford RNA 3D 예측](/posts/kaggle-stanford-rna-3d-folding-2/)과 [Deep Past 아카드어 번역](/posts/kaggle-dpc-tate/)에서도 만났다. 둘 다 모델보다 자동화와 실행 환경이 더 어려웠다.

또 하나는 의료 도메인의 출력 설계다. 임상 요약과 환자 설명을 하나의 답변에 섞으면 둘 다 애매해지기 쉽다. Sentinel-Clinician과 Sentinel-Guide를 나눈 것은 좋은 선택이었다. 하나는 정확한 clinical triage에 집중하고, 다른 하나는 쉬운 언어와 행동 안내에 집중할 수 있었다.

다음에 비슷한 프로젝트를 한다면 초반부터 세 가지를 더 강하게 가져갈 것 같다.

1. cloud notebook에서 인증과 모델 로딩을 atomic smoke test로 먼저 고정한다.
2. multimodal prompt는 처음부터 processor-native template만 사용한다.
3. RAG dataset path는 hardcoding하지 않고 discovery와 validation report를 기본으로 둔다.

이 프로젝트는 대회 점수표로만 설명하기 어려운 Impact Challenge였다. 하지만 포트폴리오 관점에서는 오히려 좋다. 모델을 붙이는 데서 끝나지 않고, 실제 cloud execution 제약 속에서 의료 AI pipeline을 끝까지 움직이게 만든 기록이기 때문이다.

## 더 읽을거리

코드와 demo video, 실행 구조는 [저장소 README](https://github.com/softkleenex/kaggle-medgemma-clinical-rag-pipeline)에 있다.

gated model access, processor-native multimodal prompt, Kaggle dataset discovery는 이후 의료 AI 실험에도 그대로 재사용한 운영 패턴이다.
