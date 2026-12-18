# grok-buildday-kokbot

> Grok Build Day · 실시간 수업 질문 인터랙션 및 WebGL 논리회로 학습 허브

- **수행 시기 / 형태**: `2026.11` · Grok Bot Seoul Build Day 09팀 출품작 ([팀 원본 저장소](https://github.com/cyc53233-coder/kok-studyhub) 정제 공개본)
- **핵심 스택**: `JavaScript` · `WebGL` · `Python`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/architecture-dark.png">
  <img alt="콕·논리회로 실험실·통합공부판 로컬 정적 서버 아키텍처" src="docs/diagrams/architecture.png">
</picture>

## 핵심 기능
- **실시간 수업 타임스탬프 질의(`콕`)**: 강의 재생 중 버튼·단축키(`1`–`4`)로 이해가 막힌 자막 구간을 즉시 태깅하고 문맥 기반 예시 해설 확인
- **예측 선행형 논리회로 실험실**: 출력값을 먼저 예측한 뒤 게이트 입력을 조작하며 진리표·신호 흐름을 WebGL(Three.js) 및 SVG 폴백 화면으로 검증
- **과목별 통합공부판**: 과목·일정·질문 이력을 브라우저 로컬 상태에 통합 기록 및 외부 API 키 없는 오프라인 즉시 시연

## 핵심 트러블슈팅 및 검증
- **WebGL 미지원·저사양 브라우저 렌더링 중단 대응**
  - **원인**: 일부 브라우저·가상 환경에서 WebGL 컨텍스트 생성 실패 시 회로 실습 화면 진입이 차단되는 문제 확인
  - **해결**: SVG 기반 논리회로 대체 뷰어를 병행 구성하고 외부 의존성·유료 API 호출을 제거해 단일 표준 Python 서버(`hub/server.py`)만으로 전체 흐름 재현 보장 ([문제 해결 문서](docs/troubleshooting.md))
- **상표 및 에셋 출처 분리**: xAI 공식 제품과 무관한 비제휴 독립 해커톤 산출물이며 합성 수업 데이터 및 Three.js 라이선스 고지([NOTICE.md](NOTICE.md)) 명시

## 빠른 실행
```bash
python3 hub/server.py
# 브라우저에서 http://127.0.0.1:8626/ 접속
```

## 디렉터리 구조
```text
├── index.html   # 콕·실험실·통합공부판 진입 런처
├── kok/         # 자막 구간 태깅 UI 및 WebGL/SVG 논리회로 실험실
├── hub/         # 로컬 무의존성 데모 서버 및 학습 현황 대시보드
└── docs/        # 아키텍처 다이어그램 및 트러블슈팅 문서
```
