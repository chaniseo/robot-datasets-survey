# Robot Manipulation Datasets — Modality Survey

로봇 조작(manipulation) 분야의 공개 데이터셋 **79종**을 조사하고, 제공하는 **모달리티(modality) 기준으로 체계화**한 서베이입니다.

시각 정보와 시계열 센서 정보를 함께 다루는 모델을 학습하려면, 어떤 데이터셋이 어떤 신호를 제공하는지 파악하는 것이 선행되어야 합니다. 그러나 데이터셋마다 문서화 방식과 용어가 제각각이어서 비교가 쉽지 않았고, 이를 하나의 기준으로 정리하고자 했습니다.

---

## Summary

| 항목 | 수 |
|---|---|
| 전체 데이터셋 | **79** |
| 영상 모달리티 제공 (RGB / Depth / Point Cloud / Event / Wrist) | 75 |
| 시계열 모달리티 제공 (Joint / EEF / Velocity / Torque / F/T) | 70 |
| 영상 + 시계열 동시 제공 | **67** |
| 언어 지시(language instruction) 포함 | 47 |
| 힘·토크(F/T) 센서 포함 | **4** |
| 산업 환경 기반 | 19 |

가장 눈에 띄는 격차는 **힘·토크 센서**입니다. 영상과 관절 상태는 대부분의 데이터셋이 제공하는 반면, 접촉이 중요한 조립·삽입 작업에 필수적인 F/T 신호를 포함한 데이터셋은 79종 중 4종에 불과했습니다.

---

## Modality Taxonomy

조사에 사용한 분류 기준입니다.

**Visual**
- `RGB` — 외부 시점 RGB 카메라
- `Depth` — 깊이 영상
- `Wrist` — 손목 장착 카메라
- `PointCloud` — 3D 포인트 클라우드
- `Event` — 이벤트 카메라

**Time Series / Proprioception**
- `Joint` — 관절 각도·상태
- `EEF` — 엔드이펙터 위치·자세
- `Velocity` — 속도
- `Torque` — 관절 토크
- `F/T` — 6축 힘·토크 센서

**Language**
- `none` / `template` (정형 문장) / `natural` (자연어) / `mixed`

---

## Curated Datasets

Open X-Embodiment에 포함되지 않은, 개별 조사한 데이터셋입니다.

| Dataset | Source | Modalities | Language | Scale |
|---|---|---|---|---|
| **ARMBench** | Amazon · ICRA 2023 | RGB | none | 235K activities |
| **GraspNet-1Billion** | SJTU MVIG · CVPR 2020 | RGB, Depth, PointCloud | none | 190 scenes · 1B grasps |
| **NIST-MOAD** | NIST | RGB, Depth, PointCloud | none | small |
| **AgiBot World** | AgiBot · OpenDriveLab · IROS 2025 | RGB, Depth, Wrist, Joint, EEF, Vel, Torque, F/T | natural | 1M trajectories |
| **RH20T** | SJTU · ICRA 2024 | RGB, Depth, Wrist, Joint, EEF, Vel, Torque, F/T | natural | 110K seq · 20TB |
| **REASSEMBLE** | TU Wien · RSS 2025 | RGB, Depth, Wrist, Event, Joint, EEF, Vel, Torque, F/T | none | 4,551 demos |
| **Delta Robot F/T Assembly** | CTU Prague · Zenodo 2024 | F/T | none | 524 recordings |

**Notes**

- **ARMBench** — Amazon 창고 pick-and-place. 19만 종 실제 상품, 분할·ID·불량 감지 레이블. action 레이블 없음.
- **GraspNet-1Billion** — RGB-D + 포인트 클라우드. 88개 물체, 6-DOF 파지 포즈 레이블, 카메라 캘리브레이션 완비.
- **NIST-MOAD** — 자동차·가구·전자 조립 부품의 RGB-D 및 3D 메시. 페그·기어·와이어·나사 표준 조립 태스크.
- **AgiBot World** — 가정 40% · 외식 20% · 산업 20% · 소매 10% · 오피스 10% 구성. 6축 F/T 및 비주얼 촉각 포함. CC BY-NC-SA.
- **RH20T** — 4종 로봇(Franka / UR5 / KUKA / Flexiv), 150개 이상 태스크. 절단·꽂기·접기 등 접촉 중심 태스크. `arXiv:2307.00595`
- **REASSEMBLE** — NIST Assembly Task Board 1 기반. 기어·페그·커넥터·너트 조립, 성공/실패 레이블 및 이벤트 카메라 포함. `arXiv:2502.05086`
- **Delta Robot F/T Assembly** — 델타 로봇 바퀴 조립의 6D F/T 시계열, 250Hz, 이진 OK/NG 라벨. `DOI:10.5281/zenodo.13641620`

---

## Open X-Embodiment

[Open X-Embodiment](https://robotics-transformer-x.github.io/) 컬렉션에 포함된 **72개 데이터셋**을 동일한 모달리티 기준으로 정리했습니다. 로봇 플랫폼, 에피소드 수, 데이터 용량, 언어 지시 유형을 함께 기록했습니다.

전체 목록은 [`data/datasets.csv`](data/datasets.csv)에서 확인할 수 있습니다.

---

## Data Format

`data/datasets.csv`의 컬럼 구성입니다.

| Column | Description |
|---|---|
| `name` | 데이터셋 이름 |
| `source` | 출처 (기관 · 논문 / 컬렉션 버전) |
| `collection` | `Curated` 또는 `Open X-Embodiment` |
| `robot` | 로봇 플랫폼 |
| `rgb`, `depth`, `wrist`, `point_cloud`, `event` | 영상 모달리티 제공 여부 (0/1) |
| `joint`, `eef`, `velocity`, `torque`, `force_torque` | 시계열 모달리티 제공 여부 (0/1) |
| `language` | 언어 지시 유형 |
| `action` | action 레이블 포함 여부 |
| `industrial` | 산업 환경 기반 여부 |
| `scale` | 데이터 규모 |
| `notes` | 비고 |

---

## Context

성균관대학교 AI & Healthcare Lab 학부연구생 활동(2026.03 – )의 일부로 수행한 조사입니다. 본 저장소에는 공개 데이터셋의 사양 정보만 포함되어 있습니다.
