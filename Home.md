<h2>📍 prefix-enum 위키</h2>
<h3>1. 라이브러리 개요</h3>
<p><code inline="">prefix-enum</code>은 <strong>카테고리 기반 prefix 규칙으로 고유 키를 생성·관리하는 TypeScript 유틸리티</strong>입니다.</p>
<p>실제 서비스에서 다음과 같이 다양한 도메인별 enum을 하나의 맵으로 묶어서 사용하는 상황을 타겟으로 합니다.</p>
<ul>
<li>
<p>나의 성향/선호하는 사람의 성향 등 <strong>중복되는 값이 많은 enum</strong></p>
</li>
<li>
<p>결제 상태, 주문 상태처럼 <strong>서로 다른 도메인의 상태 enum</strong></p>
</li>
<li>
<p>AI 추천, API 응답, 프론트 전용 표시용 등 <strong>출처가 다른 키워드 그룹</strong></p>
</li>
</ul>
<p>이 라이브러리는 크게 세가지로 동작합니다.</p>
<ol>
<li>
<p><code inline="">prefixEnum</code></p>
<ul>
<li>
<p>카테고리(<code inline="">TRYING_TO_QUIT</code>)별로 prefix(<code inline="">SMOKING</code>)가 붙은 고유 키(<code inline="">SMOKING_TRYING_TO_QUIT</code>)와 라벨 정보를 생성합니다.</p>
</li>
</ul>
</li>
<li>
<p><code inline="">buildKeywordMap</code></p>
<ul>
<li>
<p>여러 카테고리별 결과를 받아 하나의 <code inline="">KeywordMap</code>으로 병합합니다.</p>
</li>
</ul>
</li>
<li>
<p><code inline="">getKeywordLabel</code></p>
<ul>
<li>
<p>서비스 코드에서 안전하게 라벨을 조회할 수 있는 API를 제공합니다.</p>
</li>
</ul>
</li>
</ol>
<blockquote>
<p>목표는 <strong>카테고리 + 값 조합으로 항상 같은 규칙의 키를 만들고, 여러 enum을 한 번에 관리</strong>하는 것입니다.</p>
</blockquote>
<hr>
<h3>2. 설계 계기</h3>
<p>이 라이브러리는 Tuning 프로젝트에서 실제로 부딪힌 문제를 해결하기 위해 만들어졌습니다.<br>
유저 매칭 화면에서 유저 성향/선호도 키워드를 enum으로 관리하고, UI에서는 한글 라벨로 변환해서 보여주는데, 이 과정에서 아래 문제들이 반복적으로 나왔습니다.</p>
<ol>
<li>
<p><strong>중복 충돌 (카테고리가 다른데 value는 동일한 경우)</strong></p>
<pre><code class="language-ts">Smoking.TRYING_TO_QUIT
Drinking.TRYING_TO_QUIT
</code></pre>
<ul>
<li>
<p>value 기반 매핑만 사용하면, 두 enum 모두 <code inline="">TRYING_TO_QUIT</code>라서 <strong>어느 카테고리인지 구분이 안 됨</strong></p>
</li>
<li>
<p>결과적으로 흡연 관련 키워드인데 음주 라벨이 찍히는 등 <strong>잘못된 라벨 렌더링</strong>이 발생했습니다.</p>
</li>
</ul>
</li>
<li>
<p><strong>포맷 불일치 (camelCase ↔ SNAKE_CASE ↔ 조합 규칙 불일치)</strong></p>
<ul>
<li>
<p>API 응답: <code inline="">preferredPeople</code> (camelCase)</p>
</li>
<li>
<p>enum key: <code inline="">PREFERRED_PEOPLE_RELIABLE</code> (SNAKE_CASE)</p>
</li>
<li>
<p>프론트 조합: <code inline="">PREFERREDPEOPLE_RELIABLE</code> (언더스코어 누락)</p>
</li>
<li>
<p>이로 인해 최종적으로 <code inline="">ALL_KEYWORD_MAP</code>에 존재하지 않는 key가 만들어지고,<br>
<code inline=""># PREFERREDPEOPLE_RELIABLE</code>과 같은 <strong>영문 키 값이 그대로 UI에 노출되는 UX 문제</strong>가 생겼습니다.</p>
</li>
</ul>
</li>
<li>
<p><strong>여러 그룹 병합 시 수동 오류</strong></p>
<ul>
<li>
<p>서로 다른 enum 파일을 하나의 매핑 객체로 수동 병합하다 보니 중복 키를 미리 탐지하기 어렵고 새 enum이 추가될 때마다 구조를 일일이 맞춰줘야 했습니다. 이 과정에서 특정 카테고리만 빠져 있는 등의 버그가 자주 발생했습니다</p>
</li>
</ul>
</li>
<li>
<p><strong>팀 간 규칙 불일치 (프론트/백/앱)</strong></p>
<ul>
<li>
<p>프론트, 백엔드, 앱이 각각 다른 snake/camel 규칙을 사용하면서</p>
<ul>
<li>
<p>어디서는 <code inline="">preferred_people</code>, 어디서는 <code inline="">preferredPeople</code>, 또 어디서는 <code inline="">PREFERREDPEOPLE</code>처럼 규칙이 섞여버렸고, 이를 맞추기 위한 변환 로직이 각 코드베이스에 중복해서 생겼습니다.</p>
</li>
</ul>
</li>
</ul>
</li>
</ol>
<strong>이런 문제를 해결하기 위해서 키 생성 규칙을 한 곳으로 모으고 포맷 정규화와 중복 검사도 유틸리티에 숨기고 각 서비스는 ‘키만 넘기면 라벨을 얻는’ 단순 API를 쓰도록 하는 방향으로 설계되었습니다.</strong>
<ul>
</ul>
<hr>
<h3>3. 핵심 설계 방안</h3>
<p><code inline="">prefix-enum</code>은 <strong>입력 → 정규화 → 고유 키 생성 → 통합 맵 생성 → 라벨 조회</strong>라는 흐름으로 동작합니다.</p>
<h4>3-1. 정규화 파이프라인</h4>
<p>먼저 <strong>모든 입력을 통일된 포맷으로 정규화</strong>합니다.</p>
<ul>
<li>
<p><code inline="">normalizeCategory(category: string)</code></p>
<ul>
<li>
<p><code inline="">preferredPeople</code>, <code inline="">preferred-people</code>, <code inline="">PREFERRED_PEOPLE</code> 등 어떤 포맷이 들어와도 <code inline="">PREFERRED_PEOPLE</code> 형태로 통일합니다.</p>
</li>
</ul>
</li>
<li>
<p><code inline="">normalizeKeywordValue(value: string)</code></p>
<ul>
<li>
<p><code inline="">trying_to_quit</code>, <code inline="">"TryingToQuit"</code> 등 다양한 값이 들어와도<br>
→ <code inline="">TRYING_TO_QUIT</code> 형태로 정규화합니다.</p>
</li>
</ul>
</li>
</ul>
<h4>3-2. 고유 키 생성</h4>
<ul>
<li>
<p><code inline="">buildKeywordKey(category, value)</code></p>
<ul>
<li>
<p>정규화된 카테고리와 값을 받아 최종 키를 생성합니다.</p>
</li>
<li>
<p>규칙은 항상 <strong><code inline="">CATEGORY_VALUE</code></strong> 형식입니다.</p>
</li>

<pre><code class="language-ts">buildKeywordKey("preferredPeople", "reliable");
// "PREFERRED_PEOPLE_RELIABLE"
</code></pre>

</ul>
</li>
<li>
<p><code inline="">ensureUnique(map, key)</code></p>
<ul>
<li>
<p>이미 존재하는 키가 들어오면 즉시 <code inline="">Error</code>를 던져 <strong>중복 충돌을 조기에 차단</strong>합니다.</p>
</li>
<li>
<p>덕분에 프로덕션 환경에서 특정 유저에게만 깨진 UX가 발생하는 문제를 미리 테스트 단계에서 해결할 수 있습니다.</p>
</li>
</ul>
</li>
</ul>
<h4>3-3. Enum → Definition 변환</h4>
<ul>
<li>
<p><code inline="">enumToDefinitions(enumType)</code></p>
<ul>
<li>
<p>기존에 가지고 있던 TypeScript enum을 그대로 입력해서<br>
→ <code inline="">"TRYING_TO_QUIT": "TRYING_TO_QUIT"</code> 형태의 정의 배열/객체로 변환합니다.</p>
</li>
<li>
<p>이 결과를 <code inline="">prefixEnum</code>의 입력으로 사용할 수 있기 때문에, 기존 enum 자산을 그대로 활용하면서도 새로운 매핑 구조로 전환할 수 있습니다.</p>
</li>
</ul>
</li>
</ul>
<h4>3-4. <code inline="">buildKeywordMap</code></h4>
<ul>
<li>
<p>여러 도메인(흡연, 음주, 종교 등)에서 만들어진 <code inline="">prefixEnum</code> 결과나 enum 그룹 객체를 한 번에 받아, 내부적으로 중복 검사 + 고유 키 생성 + 라벨 매핑을 수행하여 <strong>단일 <code inline="">KeywordMap</code>으로 병합</strong>합니다.</p>
</li>
</ul>
<pre><code class="language-ts">const map = buildKeywordMap({
  SMOKING: SmokingEnum,
  DRINKING: DrinkingEnum,
  RELIGION: ReligionEnum,
});
</code></pre>
<blockquote>
<p>이렇게 만들어진 <code inline="">map</code>은 서비스 전역에서 <strong>single source of truth</strong> 역할을 합니다.</p>
</blockquote>
<h4>3-5. 조회 API: <code inline="">getKeywordLabel</code></h4>
<ul>

</ul>
<pre><code class="language-ts">const label = getKeywordLabel(map, "SMOKING_TRYING_TO_QUIT", {
  fallback: "-",
  debug: true,
});
</code></pre>
<ul>
<li>
<p><code inline="">fallback</code>, <code inline="">strict</code>, <code inline="">debug</code> 옵션을 통해 누락된 키를 <code inline="">"-"</code>로 대체할지 아예 에러를 던져서 빨리 잡을지 콘솔에 경고를 남길지를 선택할 수 있습니다.</p>
</li>
</ul>
</li>
</ul>
<hr>
<h3>4. 도입 전·후 비교</h3>
<p>이 섹션에서는 <strong>실제 코드 구조가 어떻게 변했는지</strong>를 예시로 보여줍니다.</p>
<h4>4-1. 정성 비교</h4>

구분 | 도입 전 | 도입 후
-- | -- | --
키 생성 | 각 팀이 직접 문자열 조합, 케이스 불일치, 중복 탐지 부재 | prefixEnum이 규칙적으로 생성, 중복 발생 시 즉시 Error
enum 병합 | 수동 객체 병합, 충돌 발생 시 뒤늦게 발견 | buildKeywordMap이 중복 검사와 병합을 동시에 처리
라벨 조회 | switch/if 분기, 누락 시 undefined 또는 영어 키 그대로 노출 | getKeywordLabel + fallback/strict/debug 옵션으로 명시적 제어
TypeScript 지원 | enum → 객체 변환을 매번 수작업 | enumToDefinitions, 오버로드된 prefixEnum으로 바로 사용
규칙 공유 | 프론트/백 별도 구현으로 drift 발생 | 하나의 유틸리티를 패키지로 공유, 동일 로직 재사용


<h4>4-2. 도입 전 UI 코드 예시</h4>
<pre><code class="language-tsx">// before.tsx
const SMOKING_LABEL: Record&lt;string, string&gt; = {
  TRYING_TO_QUIT: "금연중",
  NEVER: "비흡연",
};

const DRINKING_LABEL: Record&lt;string, string&gt; = {
  TRYING_TO_QUIT: "금주중",
  NEVER: "비음주",
};

function renderKeyword(category: string, value: string) {
  if (category === "smoking") {
    return SMOKING_LABEL[value] ?? value; // 누락 시 영어 그대로 노출
  }
  if (category === "drinking") {
    return DRINKING_LABEL[value] ?? value;
  }
  // ... 다른 카테고리 분기 계속 추가
  return value;
}

// 컴포넌트 내부
&lt;span&gt;{renderKeyword(keyword.category, keyword.value)}&lt;/span&gt;;
</code></pre>
<ul>
<li>
<p>카테고리마다 별도 함수/객체를 관리해야 하고</p>
</li>
<li>
<p>새 카테고리가 생길 때마다 <code inline="">renderKeyword</code>에 조건을 추가해야 했습니다.</p>
</li>
</ul>
<h4>4-3. 도입 후 UI 코드 예시</h4>
<pre><code class="language-tsx">// keywords.ts
import { prefixEnum, buildKeywordMap, getKeywordLabel } from "prefix-enum";

const smoking = prefixEnum("smoking", {
  trying_to_quit: "금연중",
  never: "비흡연",
});

const drinking = prefixEnum("drinking", {
  trying_to_quit: "금주중",
  never: "비음주",
});

export const KEYWORD_MAP = buildKeywordMap([smoking, drinking]);

export function getLabel(key: string) {
  return getKeywordLabel(KEYWORD_MAP, key, {
    fallback: "-",
    debug: true,
  });
}
</code></pre>
<pre><code class="language-tsx">// Component.tsx
import { getLabel } from "./keywords";

function KeywordTag({ keywordKey }: { keywordKey: string }) {
  return &lt;span&gt;{getLabel(keywordKey)}&lt;/span&gt;;
}
</code></pre>
<ul>
<li>
<p>UI에서는 더 이상 카테고리/포맷을 신경 쓰지 않고,</p>
</li>
<li>
<p><strong>항상 하나의 키(<code inline="">SMOKING_TRYING_TO_QUIT</code>)만 넘기면 라벨을 얻을 수 있는 구조</strong>로 단순화됩니다.</p>
</li>
</ul>
<hr>
<h3>5. 적용 흐름 예시</h3>
<h4>5-1. 정의 단계: 도메인별 enum 또는 객체 정의</h4>
<pre><code class="language-ts">import { prefixEnum } from "prefix-enum";

const smoking = prefixEnum("smoking", {
  trying_to_quit: "금연중",
  never: "비흡연",
});

const drinking = prefixEnum("drinking", {
  trying_to_quit: "금주중",
  never: "비음주",
});
</code></pre>
<ul>
<li>
<p>이 시점에서 <code inline="">smoking.keys.trying_to_quit</code>는 <code inline="">"SMOKING_TRYING_TO_QUIT"</code>와 같은 고유 키를 갖게 됩니다.</p>
</li>
<li>
<p><code inline="">smoking.map</code>에는 <code inline="">key</code>, <code inline="">category</code>, <code inline="">value</code>, <code inline="">label</code> 정보가 모두 들어 있습니다.</p>
</li>
</ul>
<h4>5-2. 병합 단계: 여러 결과를 <code inline="">buildKeywordMap</code>으로 합치기</h4>
<pre><code class="language-ts">import { buildKeywordMap } from "prefix-enum";

const map = buildKeywordMap([smoking, drinking]);
// 또는 enum 기반
// const map = buildKeywordMap({ SMOKING: SmokingEnum, DRINKING: DrinkingEnum });
</code></pre>
<ul>
<li>
<p><code inline="">map</code>은 최종적으로 전체 키워드에 대한 단일 <code inline="">KeywordMap</code>입니다.</p>
</li>
<li>
<p>이 맵은 서비스 전역에서 재사용할 수 있습니다.</p>
</li>
</ul>
<h4>5-3. 조회 단계: 서비스 코드에서 라벨 가져오기</h4>
<pre><code class="language-ts">import { getKeywordLabel } from "prefix-enum";

getKeywordLabel(map, "SMOKING_TRYING_TO_QUIT", { fallback: "-" });
// "금연중"

getKeywordLabel(map, "UNKNOWN_KEY", {
  fallback: "알 수 없음",
  debug: true,
});
// "알 수 없음" + 콘솔 경고
</code></pre>
<hr>
<h3>6. 도입 가이드</h3>
<ol>
<li>
<p><strong>입력 포맷은 자유롭게 사용해도 됩니다.</strong></p>
<ul>
<li>
<p>카테고리/값 입력은 소문자, camelCase, snake_case 등 어떤 형태든 전달해도 됩니다.</p>
</li>
<li>
<p>내부적으로 모두 <strong>대문자 SNAKE_CASE</strong>로 정규화됩니다.</p>
</li>
</ul>
</li>
<li>
<p><strong><code inline="">formatLabel</code> 옵션으로 라벨 자동 생성</strong></p>
<ul>
<li>
<p>라벨을 일일이 지정하기 귀찮다면:</p>
<pre><code class="language-ts">const roles = prefixEnum(
  "userRole",
  {
    admin: {}, // 라벨을 비워두면...
    member: {},
  },
  {
    formatLabel: (value) =&gt; value.toLowerCase(), // 혹은 Title Case 등
  },
);
</code></pre>
</li>
<li>
<p>기본 <code inline="">formatLabel</code>은 <code inline="">_</code>를 공백으로 바꾸고 Title Case를 적용하는 형태로 구현되어 있습니다.</p>
</li>
</ul>
</li>
<li>
<p><strong>중복 키 에러는 초기화 시점에 발생합니다.</strong></p>
<ul>
<li>
<p><code inline="">buildKeywordMap</code>에서 같은 키가 두 번 생성되면 바로 <code inline="">Error</code>를 던집니다.</p>
</li>
<li>
<p><code inline="">pnpm test</code> 또는 앱 시작 시 초기화 로직에서 저지되기 때문에,<br>
숨겨진 버그가 프로덕션에서만 터지는 위험을 줄일 수 있습니다.</p>
</li>
</ul>
</li>
<li>
<p><strong>기존 enum 자산 재활용</strong></p>
<ul>
<li>
<p>TypeScript enum을 그대로 넘겨 사용할 수 있습니다.</p>
</li>
<li>
<p>필요한 경우 <code inline="">enumToDefinitions</code> 결과를 받아, 라벨만 별도 설정하는 식의 커스터마이징도 가능합니다.</p>
</li>
</ul>
</li>
</ol>
<hr>