# AI Mystery Studio

**자율 NPC 추리게임이자 LLM의 장기 상호작용을 평가하기 위한 실험 환경.**

[English](README.md) · [아키텍처](docs/architecture.md) · [모델 평가](docs/model-evaluation.md) · [NPC 기억](docs/npc-memory.md) · [Observer](docs/observability.md) · [개발 기록](docs/development-log.md)

플레이어는 정해진 선택지 대신 자유로운 대화로 사건을 조사한다. NPC마다 기억, 정보 출처, 관계, 목표와 관점이 다르다. LLM은 대화와 행동을 제안하고, 결정론적 엔진은 사건의 객관적 진실과 실제 상태 변경을 통제한다.

## 구조

```mermaid
flowchart TB
    G["Interactive Mystery Game"]
    C["NPC Cognition"]
    W["World Engine"]
    O["Observer"]
    L["Multi-model LLM Runtime"]
    V["Evaluation · Replay · State Integrity"]
    G --- C
    G --- W
    G --- O
    C --- L
    W --- L
    O ~~~ L
    W -. "read-only observations" .-> O
    L --- V
    classDef layer fill:#64748b,stroke:#475569,color:#fff
    class G,C,W,O,L layer
```

개념 구조도이며 실제 호출 순서를 뜻하지 않는다. Observer는 상태를 관측하고 게임 판단에는 개입하지 않는다. Replay 및 평가 범위에는 구현된 검사와 연구 계획이 함께 포함된다.

## 최신 마일스톤 (2026-12-30)

- 브라우저 플레이와 공통 규칙 엔진 통합, 관계 기반 NPC 반응 및 하이브리드 판단 구현.
- 모델 독립적인 로컬 NPC 관측 저널 통합.
- 개발자 검증: Python 검사 1,752개 및 하위 검사 256개 통과, Chrome 장면 검사 40개 재시험 통과.
- 제한된 증거 해결 경로, 증거 보관, 모의 장애 복구 검증. 기존 검사에 포함되며 중복 집계하지 않는다.

자동 리뷰 미해결 사항이 남아 있다. 최신 버전의 독립 런타임 QA, 실제 기기 및 유료 모델 재검증은 미완료다. 정식 출시된 게임이 아니다.

## 대표 실험

- 별도 Gemini 브라우저 프로토타입: 36턴 플레이 3회, 판당 모델 호출 245~268회, 추정 비용 $0.2234~$0.2477, 평균 행동 대기 1.19~1.32초. 개발자 측정이며 최신 엔진에 대한 독립 재현 벤치마크가 아니다.
- 로컬 기억 표현 비교: 기억과 명시적 출처 동시 충족은 대화 이력 2/4, 구조화 JSON 3/4, 자연어 투영 1/4. 소표본이며 우월성을 입증하지 않는다.
- 별도 실패 진단: 모델 응답 20/20 완료, 정확 회상 4/16, 기억과 출처 동시 충족 1/8. 기술적 실행 성공과 의미적 판단 성공을 구분한다.

## 다음 평가 방향

장기 기억, 페르소나 일관성, 지식 경계, 행동 권한, 자율 NPC 상호작용, 상태 무결성, 토큰·비용·지연 및 장애 복구를 동일 조건에서 비교할 계획이다. Grok 또는 특정 모델을 이미 검증했다는 의미는 아니다.

이 저장소는 공개 소개용이다. 비공개 게임 코드, 사건 스포일러, 원본 로그는 공개하지 않는다. 공개 실행 데모나 재현용 벤치마크는 아직 제공하지 않으며, 과거 일부 QA의 검증 주체 유형은 공개 자료만으로 확인할 수 없다. [기존 기록 원문](docs/archive/2026-12-30/README.ko.md) · [로드맵](docs/development-roadmap.md).
