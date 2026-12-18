# grok-buildday-kokbot

> Grok Build Day · 실시간 수업 질문 인터랙션 및 WebGL/SVG 논리회로 학습 허브

- **수행 시기 / 형태**: `2026.11` · Grok Bot Seoul Build Day 09팀 협업 프로젝트 (본인 담당: 해커톤 팀 기획·참여 및 무의존성 데모 서버·아키텍처 도식·에셋 출처 오픈소스 공개 정제 준비 · [기여자 명세 `AUTHORS.md`](AUTHORS.md) · [팀 원본 저장소](https://github.com/cyc53233-coder/kok-studyhub))
- **핵심 스택**: `JavaScript` · `WebGL` · `SVG`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/architecture-dark.svg">
  <img src="docs/diagrams/architecture-light.svg" alt="콕봇 허브와 학습실 구조">
</picture>

## 핵심 기능
- **실시간 수업 질문 인터랙션(`kok/`)**: 강의 자막 타임스탬프에 맞춘 막힘 구간 표시(`콕`) 및 구간별 재설명·이해도 확인 흐름
- **예측 선행형 논리회로 실험실(`studyhub/logic/`)**: `AND`·`OR`·`XOR` 게이트와 반가산기 출력값을 학습자가 먼저 예측한 뒤 3D WebGL 신호 흐름으로 즉시 대조
- **통합 학습 허브 및 무의존성 정적 데모(`studyhub/`, `demo_server.py`)**: 과목별 진도·복습 보드와 외부 패키지·API 키 없이 Python 표준 라이브러리만으로 즉시 기동되는 로컬 시연 환경 구성

## 핵심 트러블슈팅 및 검증
- **WebGL 미지원·저사양 브라우저 렌더링 중단 대응**
  - **원인**: 브라우저 하드웨어 가속 비활성화 또는 WebGL 컨텍스트 생성 실패 시 3D 논리회로 실습 화면 진입 불가
  - **해결**: WebGL 컨텍스트 감지 실패 시 동일 입출력 상태 전이를 표현하는 2D SVG 논리회로 렌더러로 자동 폴백하도록 이중 렌더링 계층 구성
- **외부 API 키·런타임 의존성 없는 재현성 확보**
  - **해결**: 해커톤 시연 시나리오 데이터를 로컬 정적 번들로 내장하고 표준 `http.server` 래퍼(`demo_server.py`)로 일원화해 클론 즉시 오프라인 재현 가능 상태로 정제

## 빠른 실행
```bash
python3 demo_server.py --port 8123
# 브라우저에서 http://127.0.0.1:8123 접속
```

## 디렉터리 구조
```text
├── index.html · demo_server.py  # 학습 허브 진입점 및 표준 Python 로컬 정적 서버
├── kok/                         # 강의 자막 타임스탬프 연동 질문·투표 화면
├── studyhub/                    # 논리회로(WebGL/SVG 폴백) 실험실 및 통합 복습 보드
└── docs/                        # 다크/라이트 아키텍처 SVG 도식 및 시연 안내
```

> xAI 공식 제품과 무관한 비제휴 독립 해커톤 산출물이며, 제3자 에셋 출처와 MIT 라이선스 범위는 [NOTICE.md](NOTICE.md) 및 [AUTHORS.md](AUTHORS.md) 참조
