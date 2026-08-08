# WildLife 직업 설계 문서

이 디렉터리는 WildLife의 직업 구조, 경험치 획득 규칙과 직업별 구현 명세를 관리한다.

종합 설계 문서인 [`WildLife_Design.md`](../WildLife_Design.md)는 프로젝트 전체 방향만 다루며, 직업의 세부 규칙은 이 디렉터리를 기준으로 한다.

## 문서 구조

- [`job-system.md`](job-system.md): 전문 직업, 생활 직업, 주력 생활 직업의 공통 구조와 변경 규칙
- [`common-xp-rules.md`](common-xp-rules.md): 모든 직업 경험치 판정에 적용되는 공통 원칙
- [`professions/`](professions/): 전문 직업별 상세 설계
- [`life-jobs/`](life-jobs/): 생활 직업별 상세 설계

## 초기 구현 전문 직업

초기 버전에서는 다음 전문 직업을 모두 구현한다.

- [`농부`](professions/farmer.md)
- [`탐험가`](professions/explorer.md)
- [`건축가`](professions/builder.md)

## 초기 구현 생활 직업

초기 버전에서는 생활 직업 중 광부만 구현한다.

- [`광부`](life-jobs/miner.md)

다음 생활 직업은 설계 문서를 유지하지만 초기 구현에서는 제외한다.

- [`나무꾼`](life-jobs/lumberjack.md)
- [`낚시꾼`](life-jobs/fisher.md)
- [`사냥꾼`](life-jobs/hunter.md)

후속 생활 직업은 초기 버전 운영 이후 필요성과 우선순위를 다시 검토한다.

## 문서 작성 규칙

각 직업 문서는 가능한 한 같은 목차를 사용한다.

1. 직업 분류와 목적
2. 기본 경험치 행동
3. 경험치 대상
4. 경험치 제외 대상
5. 유효 행동 판정 조건
6. 경험치 계산 기준
7. 특수 상황
8. 중복 지급 및 악용 방지
9. 구현 참고
10. 미정 사항

공통 규칙과 충돌하는 직업별 예외가 있다면 직업 문서의 규칙을 우선하되, 예외인 이유를 명시한다.
