# GPU 인프라 홈랩 · 개인 연구

GPU·고속망 인프라를 직접 구축하고 성능을 측정하는 인프라 엔지니어입니다. 신기술은 홈랩 환경에서 먼저 검증한 뒤 업무에 반영하며, 측정은 조건을 통제한 상태에서 수행하고 실패한 측정치는 결과에 포함하지 않습니다.

## <img src="assets/icons/server-cog.svg" width="20" align="center"> GPU 인프라 홈랩 연구 환경

업무에서 다룰 GPU·고속망 기술을 사전 검증하는 홈랩입니다. 전체 구성을 IaC(OpenTofu·Ansible)와 런북으로 관리합니다.

![개인 GPU 연구 환경 구성도](assets/lab.svg)

| 구분 | 구성 |
|---|---|
| 가상화 | Proxmox VE 호스트 2대, GPU 패스스루 |
| GPU | RTX A5000 x2 (NVLink), Radeon VII, DGX Spark |
| 고속망 | ConnectX-5/7, 100G 이더넷 직결, InfiniBand FDR 56G |
| 저장 | NAS (VM 백업, NFS, 로그 수집) |
| 운영 | OpenTofu, Ansible, 런북 |

## <img src="assets/icons/chart-line.svg" width="20" align="center"> 2노드 분산 추론 측정

GPU 노드 2대를 고속망으로 연결하고, 텐서 병렬(TP)과 데이터 병렬(DP) 방식의 추론 처리량을 1대 대비 측정했습니다.

![1대 대비 처리량 배율](assets/dgx-scaling.svg)

| 동시 요청 | 1대 | 2대 TP | 2대 DP |
|---|---|---|---|
| 1 | 42.2 | 65.6 | 42.2 |
| 20 | 751.2 | 1,030.5 | 832.2 |
| 100 | 1,782.2 | 2,314.7 | 2,999.2 |
| 300 | 2,432.3 | 3,201.7 | 4,125.8 |

총 처리량, 단위 tokens/s

- 저동시 구간은 TP, 동시 100 이상 구간은 DP가 우위.
- 큰 모델(AWQ)에서 TP 1.87배, 병렬 효율 94%.
- TP는 CUDA graph 환경에서 중단이 발생해 eager 모드로 측정.

## <img src="assets/icons/activity.svg" width="20" align="center"> 측정 기록과 조치

| 실험 | 측정 결과 | 조치 |
|---|---|---|
| LLM 동시 처리 | 동시 요청 1→4에서 사용자 체감 속도는 유지되나 첫 토큰 지연(TTFT) 23배 증가. 직렬 큐잉 확인. | 연속 배칭을 지원하는 vLLM으로 서빙 전환 |
| 64K 긴 컨텍스트 | 프리필 처리량이 동시 요청 수와 무관하게 1,700~2,100 tok/s로 일정 | 용량 산정 기준을 동시 사용자 수에서 프리필 처리량으로 변경 |
| Radeon VII 패스스루 | VM 재시작 시 5회 중 4회 GPU 무응답, 호스트 재부팅으로만 복구 | 완화 설정 4종 적용, 재부팅 절차 런북화 |
| 측정 도구 검증 | 기존 기록값 약 31 tok/s를 동일 조건에서 재현 | 이후 측정을 동일 도구로 대상 호스트 내부에서 수행 |

측정 조건(컨텍스트 길이 등)을 통제한 뒤 비교하며, 실패한 측정치는 결과에 포함하지 않았습니다.

## <img src="assets/icons/workflow.svg" width="20" align="center"> 멀티 AI 작업 환경 구성

Claude·Codex·Gemini·로컬 LLM을 함께 운용하는 작업 환경을 직접 구성했습니다. 작업 분배 규칙, 위험 명령 차단, 세션 간 맥락 유지 장치를 포함합니다.

- 자격증명 반출·이력 삭제 push·광역 git 변경을 훅으로 차단
- 결정 기록·세션 원장·기억 색인으로 세션 간 맥락 유지, 시작·종료 절차 자동화

AI 간 교차검증을 반복해도 회귀 결함을 놓치는 한계를 확인한 뒤, 검증을 회귀 테스트 등 실증 검사로 전환했습니다.

## <img src="assets/icons/network.svg" width="20" align="center"> CASPER — 멀티 AI 캐스케이드 처리 구조

작업을 여러 AI에 폭포식(cascade)으로 분배하는 처리 구조를 설계했습니다. 오케스트레이터(Claude)가 작업을 분해하고, 두 개의 디스패치 축(Codex·Gemini)이 각자 로컬 실행 모델에 하달하며, 각 축은 검토·수리 루프를 최대 3회 돌린 뒤 결과를 오케스트레이터로 돌려 최종 반영합니다.

![CASPER 멀티 AI 캐스케이드 처리 구조도](assets/casper.svg)

- 실행 모델은 전부 홈랩 로컬 모델 — Qwen 27B Dense(INT4, A5000 ×2 NVLink 텐서병렬), Qwen 180B MoE(NVFP4, DGX Spark에 분리 적재·직접 튜닝).
- 두 축을 상시 병렬로 돌려 개발 속도를 높이고, 프론티어 AI API 사용량을 절감합니다.
- ZIRCOM-OS의 협업 워크플로 화면에서 각 축의 분해·처리·수리·검수 단계를 구성하고 실행 상한을 지정합니다.

## <img src="assets/icons/bot.svg" width="20" align="center"> 로컬 LLM 에이전트 · 파인튜닝

외부로 반출할 수 없는 자료를 처리하기 위해 로컬 27B 모델 전용 에이전트를 개발했습니다. 소형 모델의 반복 호출·근거 없는 응답을 감지·교정하는 장치와 시나리오 평가셋을 갖췄습니다.

문서 검색은 RAG와 키워드 색인(SQLite FTS5)을 운영 비용·정확도로 비교해 키워드 색인으로 전환했습니다. 검색 결과 0건은 '없음'이 아니라 '해당 표기로 미검출'로 구분해 표시합니다.

## <img src="assets/icons/trending-up.svg" width="20" align="center"> 개인 프로젝트 — 주식 자동매매 시스템

> 2026.08 ~ 현재 · 설계·개발·운영 · 증권사 REST, WebSocket API

모바일 앱은 백그라운드에서 중단될 수 있어, 매매 엔진을 서버에 상주시키고 클라이언트는 상태 조회·원격 제어만 담당하도록 분리했습니다. 앱키·계좌·토큰은 코드·문서·로그에 저장하지 않으며, 배포는 CI 시크릿 검사를 통과해야 진행됩니다.

![주식 자동매매 시스템 구조도](assets/autotrade.svg)

## <img src="assets/icons/wrench.svg" width="20" align="center"> 보유 기술

| 분야 | 기술 |
|---|---|
| 가상화, 클라우드 | Proxmox VE, XenServer, VMware VxRail, Docker, Kubernetes |
| GPU, AI 인프라 | GPU 패스스루, vGPU, Run:ai, Slurm, vLLM, CUDA, DGX Spark, NCCL |
| 네트워크 | VLAN 설계, InfiniBand, RoCE, 100G 이더넷, WireGuard |
| 스토리지, 백업 | NAS, NFS, RAID, 오브젝트 스토리지, Bacula |
| 관제, 모니터링 | Zabbix, Prometheus, Grafana, Thanos, Alertmanager |
| 자동화, 개발 | OpenTofu, Ansible, Shell, Python, JavaScript |

---

같은 내용을 담은 정적 페이지(`index.html`)가 함께 있습니다. 로컬에서 보려면 `index.html`을 브라우저로 엽니다.

2026. 12.
