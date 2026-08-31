# LLM Modeling Lab

제품 요구사항을 모델 품질 기준으로 바꾸고, 파인튜닝과 경량화를 통해 서비스 가능한 모델을 만드는 포트폴리오 프로젝트입니다.

> 현재 상태: 프로젝트 설계용 README만 있는 초기 저장소

## 목표

- 고정 평가셋으로 base, SFT, preference-tuned 모델을 비교합니다.
- 데이터·코드·학습 설정·모델 artifact의 lineage를 재현 가능하게 관리합니다.
- 품질, VRAM, 처리량, 지연시간 사이의 trade-off를 수치로 설명합니다.
- 품질 회귀와 안전성 실패를 배포 전에 차단합니다.

## 책임 범위

| 영역 | 책임 |
| --- | --- |
| Data | 수집, 정제, 중복 제거, 오염 검사, split, 버전 관리 |
| Training | SFT, LoRA/QLoRA, DPO/GRPO 실험 |
| Evaluation | 태스크 성공률, tool-use, 안전성, 회귀 분석 |
| Compression | PTQ/QAT, INT8/INT4, pruning, distillation 비교 |
| Lifecycle | 실험 추적, artifact lineage, registry, rollback 기준 |

## 핵심 지표

- 태스크 및 도구 선택 성공률
- 안전성 실패율과 기존 기능 회귀율
- 학습 GPU 시간과 재현 성공률
- 모델 크기 및 추론 VRAM
- 대상 GPU의 처리량·P95 지연시간

## 업무 백로그

### 1. 데이터와 평가 기반

- [ ] 제품 요구사항을 평가 rubric과 pass/fail 기준으로 변환
- [ ] 데이터 수집·정제·중복 제거 파이프라인 구축
- [ ] train/validation/test 오염 검사
- [ ] 실패 유형별 고정 evaluation set 작성
- [ ] 데이터 카드와 annotation guideline 작성

### 2. Agent Fine-tuning 트랙

- [ ] base model 후보와 baseline 측정
- [ ] SFT 및 LoRA/QLoRA 실험
- [ ] preference data 기반 DPO 실험
- [ ] tool selection·argument·task completion 평가
- [ ] rank, 데이터 구성, reward 설계 ablation
- [ ] catastrophic forgetting과 safety 회귀 검사

### 3. Compression & Optimization 트랙

- [ ] 실제 서비스 분포 기반 calibration set 구성
- [ ] FP16, INT8, INT4 recipe 비교
- [ ] GPTQ/AWQ 계열 및 kernel 호환성 검증
- [ ] pruning·distillation 후보 실험
- [ ] 품질·VRAM·속도 Pareto frontier 작성

### 4. 모델 라이프사이클

- [ ] seed, config, dependency, dataset version 고정
- [ ] 실험 추적과 artifact lineage 연결
- [ ] model registry와 champion/challenger 운영
- [ ] 모델 카드, 허용 serving config, rollback 기준 작성

## 마일스톤

| 단계 | 결과물 |
| --- | --- |
| M1 | 데이터셋 v1, 평가 harness, base model baseline |
| M2 | SFT/LoRA 실험 및 실패 유형별 분석 |
| M3 | DPO 또는 agent trajectory 학습 비교 |
| M4 | FP16·INT8·INT4 품질/성능 비교 |
| M5 | registry 등록, 모델 카드, 배포 승인 기준 |

## 완료 기준

- 동일 평가셋에서 모든 모델·압축 recipe를 재현해 비교할 수 있습니다.
- 품질 개선이 통계와 실패 유형 분석으로 설명됩니다.
- 대상 GPU에서 품질·VRAM·처리량·지연시간을 함께 제시합니다.
- 최종 artifact의 데이터, 코드, 설정, 평가 결과를 역추적할 수 있습니다.

