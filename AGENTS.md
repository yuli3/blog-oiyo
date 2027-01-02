# Blog 작업 규칙

시작·안전·승인 계약은 `/Users/seuncho/coding/AGENTS.md`, 현재 작업은 `/Users/seuncho/coding/company-brain/NOW.md`를 따른다. 이 파일은 Blog 고유 작성·렌더링 규칙만 다룬다.

## 콘텐츠·데이터

- `academy`는 series/chapter가 있는 학습 흐름, `magazine`은 제한된 설명 surface, `interactive`는 읽기와 실행이 결합된 문서다. 명시적 track을 사용하고 필요한 series/chapter/embeddedTools를 누락하지 않는다.
- 새 MDX는 `data/catalog/content-inventory.master.csv` 행과 함께 변경한다. 카테고리는 `data/catalog/category-registry.yaml`에 먼저 등록하고 `npm run verify:harness`로 확인한다.
- 마이그레이션 후보는 기존 audit/revisit-later 카탈로그와 연결한다. 불확실한 후보는 보류하고 기존 정본을 우선한다.
- interactive는 첫 컴포넌트 전 산문 400자 이상을 기준으로 한다. 제목·import·컴포넌트·표는 산문에서 제외한다. `config/prose-min-baseline.json`의 기존 위반 기준을 높여 새 위반을 통과시키지 않는다.
- 한국어 academy 본문 제목은 `## 1.` → `### 가.` → `#### 1)` 계층을 쓴다(2026-09-29 세운 요청 B4, 경영·경제·회계·법학이 기준 사례). 번호는 본문 절에만 붙이고 `핵심 요약`·`참고 자료`·`확인문제`·`자주 묻는 질문` 같은 부록 절은 번호 없이 둔다. 새 장과 손보는 장부터 맞추고, 여러 장을 한꺼번에 바꿀 때는 그 과목을 맡은 런타임과 겹치지 않는지 먼저 확인한다.
- 실제 콘텐츠가 있는 로케일만 hreflang에 포함한다. `availableLocales` 흐름을 우회하거나 한국어 전용 문서의 외국어 alternate를 하드코딩하지 않는다.

## 렌더링

- MDX 컴포넌트는 route 파일에 직접 확장하지 않고 `src/lib/mdx-component-registry.ts`에서 관리한다. magazine의 허용 범위를 academy/interactive처럼 넓히지 않는다.
- 기존 호환 bridge는 실제 호환성이 필요할 때만 유지한다. 이미지 위주 콘텐츠를 전제로 새 구조를 만들지 않는다.
- 한 문서의 두 번째 이후 컴포넌트는 `client:load` 대신 `client:visible`을 사용한다. 사용자 입력 HTML은 DOMPurify 등 검증된 정화 없이 `dangerouslySetInnerHTML`에 넣지 않는다.

- Code comments: non-obvious branches / security / frozen formulas / intentional bypasses → comment WHY + date or decision link (see root `AGENTS.md`). Do not restate the next line.

## 검증·참조

- 화면을 만들거나 고칠 때는 company-brain `projects/oiyo-ecosystem/design/apple-design-system.md`를 따른다(세운 2027-01-02, 오이요 결을 대체). 색은 `src/styles/oiyo-theme.css`의 값만 쓰고 그 파일은 손으로 고치지 않는다(`npm run audit:theme`). 카드 안에 카드 금지.
- **shadcn lint(2026-10-06 세운 결정, 모든 에이전트 공통)**: 규칙의 정본은 `eslint.config.mjs`이고 기계가 강제한다. `npm ci`를 하면 `.githooks/pre-commit`이 켜져 커밋할 때 바뀐 `src` 파일을 검사하고, CI `lint:shadcn`이 다시 막는다. 위반은 테마 토큰·컴포넌트 variant로 고친다. 기준선(`eslint-suppressions.json`)을 `--suppress-*`로 늘리거나 `OIYO_SKIP_HOOKS=1`로 훅을 건너뛰어 통과시키지 않는다. 기존 위반을 고쳤으면 `npm run lint:shadcn:prune`.
- **테스트 연결(2026-11-30)**: 새 `*.test.*` 파일은 CI가 부르는 곳(테스트 스크립트, 또는 dist를 읽으면 CI 빌드 다음 단계)에 적어야 커밋·CI를 통과한다(`scripts/check-test-wiring.mjs`). 그날 4개 저장소에서 한 번도 돌지 않던 테스트 53개가 나왔고 그중 3개는 이미 깨져 있었다(blog).
- 코드·콘텐츠 변경: `npm run type-check`, `npm run validate:i18n`, `npm run verify:harness`, `npm run build`, 빌드 후 `npm run audit:seo`·`npm run audit:links`.
- 콘텐츠/컴포넌트 범위에 따라 `npm run audit:content-quality`, `npm run test:editorial-quality`, `npm run audit:magazine-compat`, `npm run validate:personality`도 실행한다. 실제 명령 목록은 package.json이 정본이다.
- `audit:content-quality`는 기존 중복·금지제목·interactive 산문 래칫에 더해 출판 품질 축(허위 완결 제목, 홈페이지형 출처, 허위 권위, 그림 alt, 지식 시리즈 수치 예제)을 `config/editorial-quality-baseline.json` 천장으로 막는다. 천장을 올려서 PASS를 만들지 않는다. 등급 규칙은 `config/editorial-quality-tiers.json`. 현황만 보려면 `node scripts/audit-content-quality.mjs --inventory`.
- 학문형 academy의 중급 복습 기준(대학 이수자의 취업·직무·시험 복습)은 `npm run audit:intermediate-academy:check`다. 설정은 `config/intermediate-academy.json`. 암기 카드·시험 템플릿 출처·도출·수치 예·한계·확인문제가 없는 페이지를 `enforcedSeries`에서 실패로 막는다. 글자 수로는 통과시키지 않는다.
- 작성 스키마·허용 컴포넌트의 경위가 필요할 때만 `/Users/seuncho/coding/company-brain/AI-Sessions/raw/project-docs/blog/docs/`의 mdoc-authoring-spec, component-allowlist/disallowlist, component-registry-by-track, content-schema-implementation-draft를 조회한다. 과거 implementation-control-board를 현재 작업판으로 사용하지 않는다.
- 완료 시 검증 결과, metadata/카탈로그 정합, 잔여·경고를 기록한다. 페이지 수·옛 로드맵은 여기에 복제하지 않는다.

- `public/_headers`를 건드리면 `npm run audit:headers-collision`을 함께 돌린다. **Cloudflare Pages는 매칭되는 규칙을 전부 적용하고 같은 헤더를 이어 붙인다**(교체가 아니다). 넓은 규칙(`/*`)에 Cache-Control을 두면 자산별 정책과 충돌해 `max-age`가 두 개인 헤더가 나가고, RFC 9111이 반복 지시어 처리를 구현에 맡기므로 실효 정책이 모호해진다. 2026-09-01에 다섯 사이트 전부 그 상태였고 해시 자산의 1년 불변 캐시가 무효화돼 있었다. 캐시 정책은 좁은 경로에만 건다. 스크립트 정본은 `shared/scripts/`다.
