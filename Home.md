## 📍 prefix‐enum 위키
### 1. 라이브러리 개요

`prefix-enum`은 **카테고리 기반 prefix 규칙으로 고유 키를 생성·관리하는 TypeScript 유틸리티**입니다.

실제 서비스에서 다음과 같은 상황을 편하게 다루는 것을 목표로 합니다.

* 나의 성향, 선호하는 사람 성향 등 **중복되는 enum이 많은 경우**
* 결제 상태, 주문 상태처럼 **서로 다른 도메인의 상태 enum**
* AI 추천, API 응답, 프론트 전용 키워드 등 **출처가 다른 키워드 그룹**

핵심 로직은 다음 세 가지입니다.

1. `prefixEnum`
   → 카테고리별로 prefix가 붙은 고유 키(예: `SMOKING_TRYING_TO_QUIT`)와 라벨 정보를 만듭니다.
2. `buildKeywordMap`
   → 여러 카테고리 결과를 하나의 `KeywordMap`으로 병합합니다.
3. `getKeywordLabel`
   → 서비스 코드에서는 “키만 넘기면 라벨을 얻는” 단순한 조회 API만 사용하도록 합니다.

> 정리하면, 카테고리 + 값으로 된 항상 같은 규칙의 키를 만들고, 여러 enum을 한 번에 안전하게 관리할 수 있게 하는 것이 이 라이브러리의 목표입니다.

---

### 2. 왜 만들었나요?

`prefix-enum`은 실제 개발중인 프로젝트에서 겪은 문제들을 해결하기 위해 설계되었습니다.
유저 성향/선호도 정보를 enum으로 관리하고, UI에서는 한글 라벨로 보여주는 과정에서 다음과 같은 이슈가 반복적으로 발생했습니다.

1. **카테고리가 다른데 value는 같은 경우 (중복 충돌)**

```ts
Smoking.TRYING_TO_QUIT
Drinking.TRYING_TO_QUIT
```

* value만 보고 매핑하면 두 enum 모두 `TRYING_TO_QUIT`라서 **어느 카테고리인지 구분할 수 없습니다.**
* 그 결과, 흡연 관련 키워드에 음주 라벨이 찍히는 등 **잘못된 라벨 렌더링**이 실제로 발생했습니다.

2. **포맷 불일치 (camelCase ↔ SNAKE_CASE ↔ 조합 규칙 불일치)**

* API 응답: `preferredPeople` (camelCase)
* enum key: `PREFERRED_PEOPLE_RELIABLE` (SNAKE_CASE)
* 프론트 조합: `PREFERREDPEOPLE_RELIABLE` (언더스코어 누락)

이렇게 포맷이 섞이면서, 최종적으로 `ALL_KEYWORD_MAP`에 존재하지 않는 키가 만들어졌고,
`# PREFERREDPEOPLE_RELIABLE`처럼 **영문 키 값이 그대로 UI에 노출되는 UX 문제**가 생겼습니다.

3. **여러 enum 그룹을 수동 병합할 때 발생하는 오류**

* 서로 다른 enum 파일을 하나의 객체로 수동 병합하다 보니 중복 키를 미리 탐지하기 어렵고, 새로운 enum이 추가될 때마다 구조를 맞추는 작업이 반복됐습니다. 특히 이 과정에서 '특정 카테고리만 누락되는 버그가 자주 발생했습니다.

4. **프론트/백/앱 간 규칙 불일치**

* 어떤 곳에서는 `preferred_people`, 또 다른 곳에서는 `preferredPeople`, 어디서는 `PREFERREDPEOPLE`를 사용하는 식으로 규칙이 제각각이었습니다.
* 이 차이를 메우기 위한 변환 로직이 각 코드베이스에 중복되면서, **규칙이 점점 더 관리하기 어려운 상태**가 되었습니다.

이런 문제를 한 번에 해결하기 위해, **키 생성 규칙을 한 곳으로 모으고** **포맷 정규화와 중복 검사를 유틸리티 내부로 숨기며** 서비스 코드는 **키만 넘기면 라벨을 얻는 API**만 쓰도록 하는 방향으로 `prefix-enum`을 설계했습니다.

---

### 3. 핵심 설계 개념

`prefix-enum`의 전체 흐름은 다음과 같습니다.

> **입력 → 정규화 → 고유 키 생성 → 통합 맵 생성 → 라벨 조회**

#### 3-1. 정규화: category / value 포맷 통일

먼저, 모든 입력을 **대문자 SNAKE_CASE 형태로 정규화**합니다.

* `normalizeCategory(category: string)`

  * `preferredPeople`, `preferred-people`, `PREFERRED_PEOPLE` 등 어떤 포맷이 들어와도
    → `PREFERRED_PEOPLE`로 통일합니다.

* `normalizeKeywordValue(value: string)`

  * `trying_to_quit`, `TryingToQuit`, `TRYING_TO_QUIT` 등 다양한 값이 들어와도
    → `TRYING_TO_QUIT`로 정규화합니다.

이 단계 덕분에, 이후 로직에서는 **문자열 포맷을 신경 쓰지 않고도** 항상 동일한 기준으로 비교할 수 있습니다.

#### 3-2. 고유 키 생성: `CATEGORY_VALUE` 규칙

* `buildKeywordKey(category, value)`

  * 정규화된 카테고리와 값을 받아 최종 키를 생성합니다.
  * 규칙은 항상 **`CATEGORY_VALUE`** 입니다.

  ```ts
  buildKeywordKey("preferredPeople", "reliable");
  // "PREFERRED_PEOPLE_RELIABLE"
  ```

* 내부적으로는 `ensureUnique(map, key)`를 통해 이미 존재하는 키가 들어오면 즉시 `Error`를 던져 **중복 충돌을 초기화/테스트 단계에서 바로 발견**할 수 있도록 합니다.

#### 3-3. 기존 enum 재활용: `enumToDefinitions`

이미 TypeScript enum 형태로 정의해둔 값들이 있다면, 이를 그대로 활용할 수 있습니다.

* `enumToDefinitions(enumType)`
  → `"TRYING_TO_QUIT": "TRYING_TO_QUIT"` 형태의 정의로 변환
* 이 결과를 `prefixEnum`에 넘겨 사용하면, 기존 enum 자산은 그대로 유지하면서 키워드 관리 구조만 새롭게 정리할 수 있습니다.

#### 3-4. 여러 그룹 병합: `buildKeywordMap`

여러 도메인에서 만들어진 키워드 정보를 한 번에 묶어줍니다.

```ts
const map = buildKeywordMap({
  SMOKING: SmokingEnum,
  DRINKING: DrinkingEnum,
  RELIGION: ReligionEnum,
});
```

* 내부적으로 정규화, 키 생성, 중복 검사, 라벨 매핑을 수행한 뒤 최종적으로 **전역에서 공유 가능한 단일 `KeywordMap`**을 반환합니다.
* 이 맵이 말 그대로 키워드 관련 single source of truth가 됩니다.

#### 3-5. 라벨 조회: `getKeywordLabel`

실제 서비스 코드에서는 다음과 같이 사용합니다.

```ts
const label = getKeywordLabel(map, "SMOKING_TRYING_TO_QUIT", {
  fallback: "-",
  debug: true,
});
```

옵션은 다음과 같이 동작합니다.

옵션 | 설명 | 동작 예시
-- | -- | --
fallback | 매핑 실패 시 사용할 기본 텍스트를 지정합니다. | 키가 없을 경우 "-" 반환
strict | true인 경우 fallback 없이 에러를 던져, 누락된 키를 개발 단계에서 강하게 잡을 수 있습니다. | 누락된 키 발견 시 throw new Error
debug | 매핑 실패 시 console.warn으로 로그를 출력해 문제 추적에 도움을 줍니다. | console.warn("[prefix-enum] Missing key: ...")

---

### 4. 적용 흐름 예시

실제 도입 시 어떤 단계를 거치는지, 간단한 흐름을 기준으로 정리해 보겠습니다.

#### 4-1. 정의 단계: 도메인별 enum/객체 정의

```ts
import { prefixEnum } from "prefix-enum";

const smoking = prefixEnum("smoking", {
  trying_to_quit: "금연중",
  never: "비흡연",
});

const drinking = prefixEnum("drinking", {
  trying_to_quit: "금주중",
  never: "비음주",
});
```

* 이 시점에서

  * `smoking.keys.trying_to_quit` → `"SMOKING_TRYING_TO_QUIT"`
  * `smoking.map["SMOKING_TRYING_TO_QUIT"]` 안에는 `key`, `category`, `value`, `label`이 모두 포함됩니다.

#### 4-2. 병합 단계: `buildKeywordMap`으로 하나의 맵 만들기

```ts
import { buildKeywordMap } from "prefix-enum";

export const KEYWORD_MAP = buildKeywordMap([smoking, drinking]);
// 또는 enum 기반
// const KEYWORD_MAP = buildKeywordMap({ SMOKING: SmokingEnum, DRINKING: DrinkingEnum });
```

* 이렇게 만든 `KEYWORD_MAP`은 프로젝트 전역에서 재사용할 수 있습니다.

#### 4-3. 조회 단계: 컴포넌트에서 라벨 사용

```ts
import { getKeywordLabel } from "prefix-enum";
import { KEYWORD_MAP } from "./keywords";

export function getLabel(key: string) {
  return getKeywordLabel(KEYWORD_MAP, key, {
    fallback: "-",
    debug: true,
  });
}
```

```tsx
// Component.tsx
import { getLabel } from "./keywords";

function KeywordTag({ keywordKey }: { keywordKey: string }) {
  return <span>{getLabel(keywordKey)}</span>;
}
```

이렇게 구성하면, **UI 레벨에서는 카테고리나 포맷을 전혀 신경 쓰지 않고**
항상 하나의 키(`"SMOKING_TRYING_TO_QUIT"`)만 넘겨서 라벨을 사용할 수 있습니다.

---

### 5. 도입 가이드 / 사용 팁

1. **입력 포맷은 자유롭게 넘기셔도 됩니다.**

   * 카테고리와 값은 소문자, camelCase, snake_case, kebab-case 등 어떤 형태든 괜찮습니다.
   * 내부적으로 모두 **대문자 SNAKE_CASE**로 정규화됩니다.

2. **라벨 자동 생성: `formatLabel` 옵션**

   * 매번 라벨을 직접 적기 번거롭다면, 다음처럼 자동 생성 규칙을 지정하실 수 있습니다.

     ```ts
     const roles = prefixEnum(
       "userRole",
       {
         admin: {}, // label을 비워두면...
         member: {},
       },
       {
         formatLabel: (value) => value.toLowerCase(), // Title Case 등 원하는 규칙으로
       },
     );
     ```

   * 기본 `formatLabel` 구현은
     `_`를 공백으로 바꾼 뒤 Title Case를 적용하는 형태입니다.

3. **중복 키는 초기화 시점에 바로 에러로 잡습니다.**

   * `buildKeywordMap` 호출 시 같은 키가 두 번 생성되면 즉시 `Error`를 던집니다.
   * 앱 시작 시 초기화 로직이나 테스트 코드(`pnpm test`)에서 바로 확인되므로,
     “특정 유저에게만 깨지는” 숨은 버그를 줄이는 데 도움이 됩니다.

4. **기존 enum 자산을 그대로 재사용할 수 있습니다.**

   * TypeScript enum을 그대로 넘겨 `buildKeywordMap`에 사용할 수 있습니다.
   * 필요하다면 `enumToDefinitions`로 변환 후, 라벨만 따로 지정하는 방식으로도 커스터마이징이 가능합니다.

---

### 6. 테스트 & 기존 라이브러리와의 차이점

`prefix-enum`은 **Vitest 기반 테스트 코드**로 기본 동작을 검증하고 있습니다. 예를 들어,

* `normalizeCategory`가 camelCase/kebab-case를 SNAKE_CASE로 정확히 변환하는지
* `prefixEnum` + `buildKeywordMap` 조합으로 중복 키 발생 시 에러가 잘 나는지
* `getKeywordLabel`이 fallback/strict 모드에서 의도한 대로 동작하는지

등을 테스트로 보장합니다.

기존 라이브러리들은 주로

* enum ↔ 라벨 간 매핑을 간편하게 만들고
* enum 값을 안전하게 다루도록 돕는 데 초점이 맞춰져 있습니다.

반면, `prefix-enum`은 처음부터 다음 요구사항에 초점을 맞추고 있습니다.

* **카테고리 + value 조합을 전제로 한 고유 키 생성**
* **포맷 정규화(camel/snake/kebab/Pascal 자동 처리)**
* **키 중복 감지**
* **여러 enum 그룹을 하나의 KeywordMap으로 병합**
* **라벨 조회 + fallback/strict/debug 전략까지 포함한 “키워드 관리 풀 패키지”**

단순 매핑 유틸이 아니라 **여러 출처의 enum 키워드를 한 번에 관리하는 인프라 레벨 도구**라는 점을 큰 차별점으로 둘 수 있습니다.

---

### 7. 레퍼런스

* **문제를 기록한 테크블로그**
  * [[Next.js] 중복 ENUM 값 충돌로 인해 발생한 키워드 매핑 오류 해결하기](https://dani1552.tistory.com/84)
  * [[Next.js] ENUM 키워드 매핑 실패로 인해 발생한 한글 변환 오류 해결하기](https://dani1552.tistory.com/85)

* **GitHub**
  * Repository: [https://github.com/dani1552/prefix-enum](https://github.com/dani1552/prefix-enum)
  * Issues: [https://github.com/dani1552/prefix-enum/issues](https://github.com/dani1552/prefix-enum/issues)