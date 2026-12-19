# grok-buildday-kokbot

- **한 줄 요약**: Grok Build Day · 자막 타임스탬프 연동 로컬 수업 질문 시연 및 WebGL/SVG 논리회로 학습 허브
- **수행 시기 / 형태**: `2026.11` · Grok Bot Seoul Build Day 협업(참가 09번 팀 · [팀 원본](https://github.com/cyc53233-coder/kok-studyhub) · [AUTHORS.md](AUTHORS.md))
- **핵심 스택**: `JavaScript` · `WebGL` · `SVG`

## 서비스 시연 및 실행 화면

| 통합 공부판 학습 허브 (`hub/`) | 자막 타임스탬프 질문 표시 (`kok/`) | 예측 선행형 3D WebGL 논리회로 실험실 (`kok/lab.html`) |
| :---: | :---: | :---: |
| <img src="docs/images/kokbot-hub.png" width="270" alt="콕봇 통합 공부판 허브" /> | <img src="docs/images/kok-lecture.png" width="270" alt="자막 구간 연동 수업 질문 화면" /> | <img src="docs/images/kok-logic-lab.png" width="270" alt="3D WebGL 논리회로 실험실" /> |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/architecture-dark.svg">
  <img src="docs/diagrams/architecture.svg" alt="콕봇 허브와 학습실 구조">
</picture>

## 내 역할 및 수행 작업
- **역할**: 해커톤 09팀 공동 기획 참여 및 해커톤 산출물의 무의존성 로컬 서버·아키텍처 도식·오픈소스 공개 패키징 전담 ([AUTHORS.md](AUTHORS.md))
- **수행 작업**
  - **화이트리스트 기반 읽기 전용 로컬 시연 서버(`hub/server.py`)**: 외부 패키지·API 키 없이 허용된 정적 에셋(`ASSETS` frozenset)만 안전하게 서빙하는 Python 표준 `ThreadingHTTPServer` 구현
  - **시스템 아키텍처 도식화 및 문서 정비(`docs/`, `scripts/render-architecture.sh`)**: 허브·질문 시연·논리회로 실험실 구조의 다크/라이트 SVG 다이어그램 생성 파이프라인 및 트러블슈팅 문서 작성
  - **오픈소스 라이선스·제3자 에셋 위생 정제(`NOTICE.md`, `.github/workflows/ci.yml`)**: `Three.js` 등 외부 라이브러리 라이선스 출처 명세 및 저장소 자동 검증 워크플로 구성

## 핵심 기능
- **자막 타임스탬프 연동 로컬 수업 질문 시연(`kok/index.html`)**: 강의 진행 중 이해가 막힌 자막 구간을 `콕` 찍어 표시하고 구간별 보충 설명 흐름을 확인하는 인터랙티브 학습 시연
- **예측 선행형 3D WebGL · 2D SVG 논리회로 실험실(`kok/lab.html`)**: 학습자가 스위치 조합에 따른 게이트(`AND` 등) 출력을 먼저 예측한 뒤 3D 회로 시각화와 진리표로 즉시 대조
- **과목별 통합 복습 허브(`hub/index.html`)**: 수업 노트(`tex2mml.js` 수식 렌더링 포함)와 실습 모듈을 한 화면에서 연결하는 로컬 학습 보드

## 문제 해결 과정 및 성과
- **WebGL 미지원 환경 렌더링 중단 및 오프라인 재현 병목 해결**
  - **문제 및 원인**: 하드웨어 가속 비활성 브라우저에서 3D 회로 진입이 차단되고, 외부 API·런타임 의존성이 남을 경우 심사·열람 환경에서 즉시 시연이 불가능한 문제 확인
  - **해결 과정**: 동일 진리표 상태 모델을 공유하는 WebGL → 2D SVG 폴백 구조를 정리하고, 합성 예제 데이터를 내장한 화이트리스트 정적 서버(`hub/server.py`)로 실행 진입점을 단일화
  - **검증 및 성과**: 외부 패키지 설치 `0건`·API 키 `0건` 조건에서 Python 표준 라이브러리만으로 허브·자막 질문·논리회로 3대 화면 즉시 재현 달성 ([트러블슈팅 기록](docs/troubleshooting.md))

## 빠른 실행
```bash
python3 hub/server.py --port 8123
```

## 디렉터리 구조
```text
├── index.html · hub/server.py  # 진입점 및 화이트리스트 기반 표준 Python 로컬 시연 서버
├── hub/                        # 통합 공부판 대시보드 · 학습 노트 및 수식 렌더러
├── kok/                        # 자막 타임스탬프 질문 화면 및 WebGL/SVG 논리회로 실험실(lab.html)
└── docs/                       # 다크/라이트 아키텍처 SVG 도식 · 트러블슈팅 · 실제 시연 캡처
```

## 고지
- xAI 공식 제품과 무관한 비제휴 독립 해커톤 산출물(에셋 출처·기여자 명세: [NOTICE.md](NOTICE.md) · [AUTHORS.md](AUTHORS.md))
