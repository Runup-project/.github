# RunUp 깃허브 컨벤션

앱과 서버 레포에 공통으로 적용합니다.

| 레포 | 내용 |
|---|---|
| 앱 | Flutter (6번 이름 규칙) |
| 서버 | Spring Boot (7번 이름 규칙) |
| `.github` | 공용 이슈/PR 템플릿과 이 문서. `main`만 사용 |

## 1. 작업 순서

1. 이슈를 만들고 Assignees에 본인을 지정합니다.
2. `develop`에서 브랜치를 만듭니다.
3. 작업 후 `develop`으로 PR을 올리고 Assignees에 본인을 지정합니다.
4. 팀원 1명 이상의 승인을 받은 뒤 머지합니다.
5. 머지한 브랜치는 삭제합니다.

## 2. 브랜치

| 브랜치 | 용도 |
|---|---|
| `main` | 배포용. `develop`에서 PR로만 반영 |
| `develop` | 기본 브랜치. 모든 작업의 시작점이자 PR 대상 |
| 작업 브랜치 | 기능별로 `develop`에서 분기 |

- 이름은 `타입/이슈번호-작업명`으로 짓습니다. 작업명은 영어 소문자와 하이픈(`-`)만 씁니다.
- 예: `feat/12-kakao-login`, `fix/27-map-crash`
- `main`과 `develop`에는 직접 push하지 않습니다.

## 3. 커밋 메시지

형식은 `타입: 내용 (#이슈번호)`입니다.

예: `feat: 카카오 로그인 추가 (#12)`

| 타입 | 언제 쓰나 |
|---|---|
| `feat` | 새 기능 |
| `fix` | 버그 수정 |
| `refactor` | 동작은 그대로 두고 코드 구조만 변경 |
| `docs` | 문서 |
| `test` | 테스트 |
| `chore` | 설정, 패키지, 빌드 등 그 외 |

브랜치 이름에도 같은 타입을 씁니다.

## 4. PR과 머지

- PR 하나에는 이슈 하나만 담습니다.
- 앱과 서버를 모두 바꾸는 작업은 레포마다 이슈와 PR을 따로 만들고, 본문에 상대 PR 링크를 적습니다.
- PR 제목은 `타입: 내용`으로 씁니다. 예: `feat: 카카오 로그인 추가`
- PR 본문에 `Closes #이슈번호`를 적으면 `develop`에 머지될 때 이슈가 자동으로 닫힙니다.

| 방향 | 머지 방식 | 이유 |
|---|---|---|
| 작업 브랜치 → `develop` | Squash and merge | PR 1개가 커밋 1개로 남음 |
| `develop` → `main` | Create a merge commit | 두 브랜치의 기록이 어긋나지 않음 |

Squash 커밋 메시지는 PR 제목을 그대로 씁니다. PR 번호는 깃허브가 뒤에 자동으로 붙입니다.

## 5. 코드 리뷰

- 팀원 1명 이상의 승인이 있어야 머지할 수 있습니다.
- 댓글로 멘션된 사람이 있으면 그 사람의 리뷰도 받습니다.
- 코드래빗 리뷰는 확인하고 반영 여부를 판단합니다. 팀원 승인을 대신하지 않습니다.
- 코드래빗 리뷰가 자동으로 달리지 않으면 PR에 `@coderabbitai review`를 댓글로 남깁니다.

## 6. Flutter 이름 규칙

| 대상 | 규칙 | 예시 |
|---|---|---|
| 파일, 폴더 | snake_case | `potion_page.dart` |
| 클래스, enum | PascalCase | `PotionPage` |
| 변수, 함수, 상수 | camelCase | `potionCount`, `drinkPotion()` |
| 폴더 구조 | 기능별 | `lib/features/potion/potion_page.dart` |

## 7. Spring Boot 이름 규칙

| 대상 | 규칙 | 예시 |
|---|---|---|
| 패키지 | 소문자만, 도메인별 | `domain.potion` |
| 클래스 | PascalCase + 역할 | `PotionController`, `PotionService`, `PotionRepository` |
| 요청, 응답 DTO | PascalCase + `Request` / `Response` | `PotionBuyRequest`, `PotionResponse` |
| 변수, 메서드 | camelCase | `potionCount`, `buyPotion()` |
| 상수 | UPPER_SNAKE_CASE | `MAX_POTION_COUNT` |

## 8. 올리면 안 되는 것

레포가 Public이므로 API 키, 비밀번호, 인증서, `.env` 파일은 커밋하지 않습니다. 실수로 올렸다면 삭제만 하지 말고 해당 키를 즉시 폐기하고 새로 발급합니다.
