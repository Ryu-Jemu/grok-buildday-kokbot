# grok-buildday-kokbot

- **한 줄 요약**: Grok Build Day · 자막 타임스탬프 연동 로컬 수업 질문 시연 및 WebGL/SVG 논리회로 학습 허브
- **수행 시기 / 형태**: `2026.11` · Grok Bot Seoul Build Day 협업(참가 09번 팀 · [팀 원본](https://github.com/cyc53233-coder/kok-studyhub) · [AUTHORS.md](AUTHORS.md))
- **본인 담당**: 해커톤 팀 기획 참여 · 무의존성 로컬 시연 서버(`demo_server.py`) · 아키텍처 SVG 도식 및 제3자 에셋 출처 오픈소스 패키징
- **핵심 스택**: `JavaScript` · `WebGL` · `SVG`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/architecture-dark.svg">
  <img src="docs/diagrams/architecture-light.svg" alt="콕봇 허브와 학습실 구조">
</picture>

## 핵심 기능
- **본인 직접 구현 (무의존성 데모 서버 및 오픈소스 공개 정제)**
  - 표준 `http.server` 기반 무의존성 로컬 시연 래퍼(`demo_server.py`), 다크/라이트 아키텍처 SVG 도식 작성 및 에셋 출처·라이선스([NOTICE.md](NOTICE.md)) 패키징
- **팀 협업 구현 (로컬 수업 질문 시연 및 논리회로 실험실)**
  - 강의 자막 타임스탬프 연동 막힘 구간 표시(`kok/`) 로컬 인터랙션 시연 및 입출력 진리표 공유 상태 모델 기반 3D WebGL·2D SVG 논리회로 실험실(`studyhub/logic/`)

## 핵심 트러블슈팅 및 검증
- **WebGL 미지원 브라우저 렌더링 중단 대응**
  - **원인**: 브라우저 하드웨어 가속 비활성화 또는 WebGL 컨텍스트 생성 실패 시 3D 논리회로 실습 화면 진입 불가
  - **해결**: WebGL 컨텍스트 감지 실패 시 동일 진리표 상태 모델을 공유하는 2D SVG 논리회로 렌더러로 자동 폴백하도록 구성
- **외부 API·패키지 의존 제거를 통한 오프라인 즉시 재현**
  - **원인**: 외부 API 키나 추가 런타임 패키지 의존 시 오프라인 환경에서 해커톤 시연 재현 불가
  - **해결**: 시연 시나리오 데이터를 로컬 정적 번들로 내장하고 표준 Python `demo_server.py` 단일 진입점으로 일원화

## 빠른 실행
```bash
python3 demo_server.py --port 8123
```

## 디렉터리 구조
```text
├── index.html · demo_server.py  # 학습 허브 진입점 및 표준 Python 로컬 정적 서버
├── kok/                         # 자막 타임스탬프 연동 로컬 수업 질문·투표 시연 화면
├── studyhub/                    # 논리회로(WebGL/SVG 폴백) 실험실 및 통합 복습 보드
└── docs/                        # 다크/라이트 아키텍처 SVG 도식 및 시연 안내
```

## 고지
- xAI 공식 제품과 무관한 비제휴 독립 해커톤 산출물(에셋 출처·기여자 명세: [NOTICE.md](NOTICE.md) · [AUTHORS.md](AUTHORS.md))
