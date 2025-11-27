`prefix-enum`은 카테고리별 prefix를 붙여 고유한 enum 키를 생성하고 관리하는 TypeScript 라이브러리입니다. CLI 없이도 `prefixEnum`, `buildKeywordMap`, `getKeywordLabel`, `normalizeCategory` 같은 API로 Enum/Keyword 매핑 레퍼런스를 간결하게 구성할 수 있습니다. 본 문서는 GitHub Actions 기반 CI 파이프라인을 소개합니다.

---

### 1. 파이프라인 개요

| 항목 | 내용 |
| --- | --- |
| **트리거** | `push`, `pull_request` (`main`, `master` 대상) |
| **런너** | `ubuntu-latest` |
| **Node 버전** | `18.x`, `20.x` 매트릭스 실행 |
| **패키지 매니저** | `pnpm@10.10.0` (`pnpm/action-setup@v4`) |
| **워크플로 파일** | `.github/workflows/ci.yml` |

CI는 README와 Wiki에서 안내하는 설치/사용법이 실제 환경에서도 동일하게 동작하도록 보장합니다. 모든 PR과 기본 브랜치 push에서 자동으로 실행되어, 배포 이전에 라이브러리 API의 동작과 CLI 스크립트가 깨지지 않도록 합니다.

---

### 2. 실행 단계

| 순서 | 명령어 | 목적 |
| --- | --- | --- |
| 1 | `pnpm install --frozen-lockfile` | lockfile 기반 의존성 설치 |
| 2 | `pnpm lint` | ESLint (`src/**/*.ts`) 정적 분석 |
| 3 | `pnpm test` | Vitest 단위 테스트 50여 개 실행 |
| 4 | `pnpm build` | tsup으로 ESM/CJS 번들·타입 정의 생성 |

각 단계는 실패 시 즉시 파이프라인을 중단하므로, Wiki/README에 문서화된 레퍼런스 시나리오와 CLI 명령이 항상 검증된 상태로 유지됩니다.

---

### 3. 라이브러리 레퍼런스 연동

- **API 레퍼런스**  
  - `prefixEnum(category, definitions)` : prefix 규칙 기반 키/라벨 생성  
  - `buildKeywordMap(sources | enumGroups)` : 여러 enum/PrefixEnumResult 병합  
  - `getKeywordLabel(map, key, options)` : fallback/strict/debug 옵션으로 라벨 조회  
  - `normalizeCategory(name)` : 카테고리를 대문자 SNAKE_CASE로 정규화  
  CI는 위 API들을 테스트 폴더(`tests/*.test.ts`)에서 검증하며, 문서에서 안내한 사용 예제가 깨지면 즉시 감지됩니다.

- **CLI/스크립트 가이드**  
  README에 정리된 `pnpm lint`, `pnpm test`, `pnpm build`, `pnpm dev`, `pnpm format` 등 스크립트는 CI 단계와 동일합니다. 사용자는 로컬 실행 = CI 실행이라는 일관성을 확보할 수 있습니다.

- **테스트 시나리오**  
  - `tests/getKeywordLabel.test.ts` : fallback/strict/debug 조합, 타입 안전성  
  - `tests/buildKeywordMap.test.ts` : enumGroups 객체 직접 처리, 중복 키 방지  
  - `tests/prefixEnum.test.ts` : enum 입력, formatLabel, 중복 검출  
  각 시나리오는 CI에서 자동으로 실행되어 문서 속 레퍼런스 기능을 보증합니다.

---

### 4. 로컬 재현 방법

```bash
pnpm install
pnpm lint
pnpm test
pnpm build
```

CI와 완전히 동일한 명령으로 로컬에서도 실패 지점을 재현할 수 있습니다. 필요에 따라 `pnpm dev`, `pnpm test:watch`, `pnpm format` 등을 사용해주세요.

---

### 5. 체크리스트

- [x] `.github/workflows/ci.yml` 구성
- [x] Node 18.x / 20.x 매트릭스
- [x] pnpm 캐시 및 frozen lockfile
- [x] lint/test/build 단계 자동화
- [x] README에 CI & 로컬 가이드 반영
- [x] Wiki 문서(본 파일)에서 레퍼런스·가이드와 연계 설명