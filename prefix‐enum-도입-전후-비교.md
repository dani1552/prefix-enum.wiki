이 문서는 실제 서비스에서 `prefix-enum`을 도입하기 전과 후의 코드 구조, 운영 방식, 오류 대응이 어떻게 달라졌는지를 구체적인 예시로 정리합니다.

---

### 1. 시나리오 개요
<img width="800" alt="tunt" src="https://github.com/user-attachments/assets/8b5bbe47-baf0-4fe2-8505-a2499fbda126" />


* **도메인**: 유저의 성향을 나타내는 enum 카드

* **요구사항**
  * UI에는 항상 한글 라벨(`금연중`, `비흡연` 등)을 출력
  * 카테고리와 값만 알면 라벨을 가져올 수 있어야 함
  * 다양한 도메인(흡연, 음주, 종교 등)이 하나의 키워드 맵에서 공존해야 함
* **문제점**
  * 중복 값(`TRYING_TO_QUIT`)이 여러 카테고리에 존재해 충돌
  * `preferredPeople` vs `PREFERRED_PEOPLE`처럼 케이스가 다른 문자열이 서로 연결되지 않음
  * enum 병합을 수동으로 하다 보니 카테고리 누락, 키 중복 등을 테스트 후반이나 운영 중에 발견

---

### 2. 도입 전 구조

#### 2-1. 데이터 정의

```ts
// smoking.ts
export const SMOKING_LABEL: Record<string, string> = {
  TRYING_TO_QUIT: "금연중",
  NEVER: "비흡연",
};

// drinking.ts
export const DRINKING_LABEL: Record<string, string> = {
  TRYING_TO_QUIT: "금주중",
  NEVER: "비음주",
};
```

#### 2-2. 라벨 렌더링

```tsx
// KeywordTag.tsx
import { SMOKING_LABEL } from "./smoking";
import { DRINKING_LABEL } from "./drinking";

function renderKeyword(category: string, value: string) {
  if (category === "smoking") {
    return SMOKING_LABEL[value] ?? value;
  }
  if (category === "drinking") {
    return DRINKING_LABEL[value] ?? value;
  }
  // TODO: 새 카테고리 생길 때마다 분기 추가
  return value;
}

export function KeywordTag({
  category,
  value,
}: {
  category: string;
  value: string;
}) {
  return <span>{renderKeyword(category, value)}</span>;
}
```

#### 2-3. 문제점

1. **중복 충돌**
   * `smoking.TRYING_TO_QUIT`와 `drinking.TRYING_TO_QUIT`가 서로 섞이면 잘못된 라벨 출력
   * value만 비교하기 때문에 카테고리 정보가 손실됨
2. **포맷 불일치**
   * API 응답은 camelCase (`preferredPeople`)인데 enum은 `PREFERRED_PEOPLE`이라 매핑 로직이 여러 곳에 중복
3. **유지보수 비용**
   * 새 카테고리가 추가될 때마다 `renderKeyword`에 조건을 추가해야 하고, 누락/오타가 곧바로 사용자에게 노출
4. **테스트 어려움**
   * 런타임까지 가봐야 중복 키나 잘못된 조합을 알 수 있음

---

### 3. 도입 후 구조

#### 3-1. 데이터 정의

```ts
// keywords.ts
import { prefixEnum, buildKeywordMap } from "prefix-enum";

const smoking = prefixEnum("smoking", {
  trying_to_quit: "금연중",
  never: "비흡연",
});

const drinking = prefixEnum("drinking", {
  trying_to_quit: "금주중",
  never: "비음주",
});

export const KEYWORD_MAP = buildKeywordMap([smoking, drinking]);
```

#### 3-2. 라벨 조회

```ts
// label.ts
import { getKeywordLabel } from "prefix-enum";
import { KEYWORD_MAP } from "./keywords";

export const getLabel = (key: string) =>
  getKeywordLabel(KEYWORD_MAP, key, {
    fallback: "-",
    debug: true,
  });
```

#### 3-3. UI 사용 예시

```tsx
// KeywordTag.tsx
import { getLabel } from "./label";

export function KeywordTag({ keywordKey }: { keywordKey: string }) {
  return <span>{getLabel(keywordKey)}</span>;
}
```

* 컴포넌트는 더 이상 카테고리·값 조합을 알 필요 없이, `SMOKING_TRYING_TO_QUIT` 같은 고유 키를 넘기기만 하면 됩니다.
* 새 카테고리가 추가되어도 UI 로직을 건드리지 않습니다.

---

### 4. 코드 비교 스냅샷

| 구분        | 도입 전                                             | 도입 후                                              |
| --------- | ------------------------------------------------ | ------------------------------------------------- |
| 데이터 정의 | `Record<string, string>`를 직접 작성                      | `prefixEnum`으로 정의, 중복·포맷 검증 자동               |
| 키 형식      | `category` + `value` 문자열을 직접 이어 붙임              | `buildKeywordKey`가 `CATEGORY_VALUE` 형식 강제          |
| 라벨 조회     | `switch/if`에서 라벨 테이블 선택                         | `getKeywordLabel(map, key)`로 일원화                 |
| 오류 발생 시  | 영어 키가 그대로 UI 노출, 혹은 undefined 반환             | `fallback`/`strict` 옵션으로 명시적 제어               |
| 테스트       | 중복/포맷 오류를 수동으로 찾음                              | 생성 시점에 `Error` 던지므로 테스트 초기 단계에서 발견 가능 |

---

### 5. 운영 관점 변화

1. **중복 키 감지**
   * 도입 전: 키가 겹쳐도 마지막에 등록된 값이 조용히 덮어써짐 → 사용자에게 잘못된 라벨 노출
   * 도입 후: `ensureUnique`가 초기화 단계에서 `Error`를 던짐 → 배포 전에 바로 수정
2. **포맷 일관성**
   * 도입 전: `preferredPeople` vs `PREFERRED_PEOPLE` vs `preferred_people`가 뒤섞여 있음
   * 도입 후: `normalizeCategory/value`가 모두 대문자 SNAKE_CASE로 통일
3. **확장성**
   * 도입 전: 카테고리 하나 추가할 때마다 라벨 테이블 + 렌더 로직 + API 변환기를 모두 손봐야 함
   * 도입 후: `prefixEnum("newCategory", {...})` 한 줄로 정의 → `buildKeywordMap`에만 추가하면 전체 시스템에서 사용 가능
4. **옵션 제어**
   * 도입 전: 라벨 누락 시 영어 키가 그대로 노출되어 UX 문제
   * 도입 후: `fallback`, `strict`, `debug` 옵션으로 화면/로그/에러 중 원하는 전략을 선택

---

### 6. 도입하기

1. **기존 enum을 그대로 사용**
   * `enumToDefinitions` 또는 `prefixEnum("category", ExistingEnum)`을 활용해 마이그레이션 비용을 최소화합니다.
2. **도입 순서**
   1. `prefixEnum`으로 각 도메인 enum을 정의
   2. `buildKeywordMap`으로 통합 맵 생성
   3. 기존 UI 코드에서 `category + value` 조합 대신 고유 키만 넘기도록 수정
   4. `getKeywordLabel`로 라벨 조회를 통일
3. **검증**
   * `pnpm test` 실행 시 중복/포맷 이슈가 있으면 즉시 `Error`로 노출되므로 대규모 리팩터링에도 안전합니다.

---

### 7. 요약

`prefix-enum`을 도입하면 **“카테고리 + 값” 조합만 알면 고유 키가 자동 생성**되고, **여러 enum 그룹을 한 번에 병합**하며, **UI는 `getKeywordLabel` 하나만 호출**하면 되므로 결과적으로 enum 기반 키워드 시스템을 '한 곳에서 정의하고 전역에서 재사용'할 수 있습니다. 이는 중복 충돌 / 포맷 불일치 / 수동 병합으로 인해 발생하던 장애와 운영 비용을 크게 줄여 줍니다.

