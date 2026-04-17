# How It Works

이 위키는 `docs/` 디렉토리의 마크다운에서 자동 생성된다. 사람은 위키를 직접 편집하지 않고, 리포의 `docs/` 를 수정한 뒤 `scripts/publish-wiki.sh` 를 실행한다.

## 산출물

1. **감사 문서** (`docs/audit/`): 도메인별 현재 상태 체크리스트
2. **갭 매트릭스** (`docs/gap-matrix.md`): SSOT가 요구하는 것 대 현 구현
3. **태스크 카드** (`docs/tasks/M*/`, `docs/tasks/cross/`): 에이전트 실행 단위

## 태스크 카드 구조

각 카드는 다음 섹션 포함:

- **Meta**: ID, Milestone, Domain, Area, Size, Depends on, Blocks, GitHub Issue, Status
- **파일 소유권**: WRITE / READ / DO NOT TOUCH — 동시 디스패치 시 파일 충돌 방지
- **SSOT 근거**: openapi.yaml / policies.md 등 기존 문서의 섹션 참조
- **현재 상태 (갭)**: 지금 없는 것
- **구현 지침**: 순서대로 할 일
- **Acceptance Criteria**: 검증 가능한 완료 기준
- **Verification**: `./scripts/verify-task.sh T-XXX` 통과 요건
- **Rollback**: 문제 시 되돌리는 법

## 에이전트 워크플로우

1. Projects 칸반에서 Ready 컬럼의 카드 집기
2. `./scripts/task-start.sh T-XXX` — 워크트리 생성
3. 카드의 구현 지침에 따라 코드 수정 (WRITE 리스트 바깥 파일은 손대지 말 것)
4. `./scripts/verify-task.sh T-XXX` — 검증 (build/lint/test/security/docs)
5. `./scripts/task-finish.sh T-XXX` — PR 생성
6. 리뷰 통과 시 머지, Projects에서 Done 이동

## 동시 디스패치 규칙

한 세션에서 2~4개 카드를 병렬로 실행하려면:

- 각 카드의 WRITE 리스트 교집합 ∅ (validate-tasks.sh 통과)
- Depends on 대상이 모두 Done
- 서로 다른 worktree에서 실행
- 테스트 DB/포트 격리 (Testcontainers는 자동 할당)

## 재생성

카드/매트릭스가 바뀌면:

```bash
./scripts/validate-tasks.sh      # 정합성 검증
./scripts/publish-wiki.sh        # 위키 sync
./scripts/publish-tasks.sh M1    # 이슈 발행 (최초 1회, 마일스톤별)
```
