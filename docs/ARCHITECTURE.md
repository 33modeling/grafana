# grafana 소프트웨어 설계

The open and composable observability and data visualization platform. Visualize metrics, logs, and traces from multiple sources like Prometheus, Loki, Elasticsearch, InfluxDB, Postgres and many more.


### 실행과 구성

`Makefile`, `go.mod`, `packages/get-document/index.js`, `pkg/api/index.go`, `pkg/extensions/main.go`, `pkg/server/server.go`, `public/app/app.ts`, `public/app/index.ts`

### 모듈 연결

| 호출 또는 재노출 모듈 | 참조하는 로컬 모듈 |
|---|---|
| `public/app/app.ts` | `public/lib/monaco-languages/index.ts`, `public/app/AppWrapper.tsx`, `public/app/core/app_events.ts`, `public/app/core/components/AppChrome/AppChromeService.tsx`, `public/app/core/components/AppChrome/TopBar/useChromeHeaderHeight.ts`, `public/app/core/components/AppChrome/TopBar/useHelpNode.tsx`, `public/app/core/components/NestedFolderPicker/LazyFolderPicker.tsx`, `public/app/core/components/OptionsUI/registry.tsx`, `public/app/core/components/Page/PluginPage.tsx` |
| `public/app/index.ts` | `public/app/initPreferences.ts`, `public/app/legacyAPIHandling.ts` |
| `public/swagger/index.tsx` | `public/app/core/trustedTypePolicies.ts`, `public/swagger/SwaggerPage.tsx` |
| `scripts/codeowners-manifest/index.js` | `scripts/codeowners-manifest/constants.js`, `scripts/codeowners-manifest/generate.js`, `scripts/codeowners-manifest/metadata.js`, `scripts/codeowners-manifest/raw.js` |
| `e2e-playwright/dashboard-new-layouts/helpers/index.ts` | `e2e-playwright/dashboard-new-layouts/helpers/assertions.ts`, `e2e-playwright/dashboard-new-layouts/helpers/flows.ts`, `e2e-playwright/dashboard-new-layouts/helpers/utils.ts` |

### 코드에서 찾을 수 있는 동작

| 구현 위치 | 함수 또는 타입 |
|---|---|
| `packages/get-document/index.js` | `isDocument`, `getDocument` |
| `pkg/api/index.go` | `getURLPrefs`, `hashUserIdentifier` |
| `pkg/server/server.go` | `New`, `newServer` |
| `public/app/app.ts` | `GrafanaApp`, `addExtensionReducers`, `initExtensions` |
| `public/app/index.ts` | `bootstrapWindowData` |
| `public/boot/index.ts` | `setLoading`, `getCookie`, `getSessionExpiration`, `rotateSession`, `rotateExpiredSession` |
| `public/views/index.html` | `checkBrowserCompatibility` |

### 브라우저 상태

- `public/boot/index.ts`에서 `setItem` 연산을 사용합니다.

### 변경 검증

프로젝트가 제공하는 명령은 `npm run build`, `npm test`, `npm run lint`, `npm run typecheck`입니다.
관련 검사는 `apps/advisor/pkg/app/checks/utils_test.go`, `apps/advisor/pkg/app/checkscheduler/checkscheduler_test.go`, `apps/advisor/pkg/app/checkscheduler/mtcheckscheduler_test.go`, `apps/advisor/pkg/app/checktyperegisterer/checktyperegisterer_test.go`, `apps/advisor/pkg/app/metrics/metrics_test.go`, `apps/advisor/pkg/app/utils_test.go`, `apps/advisor/pkg/translations/embed_test.go`에서 확인할 수 있습니다.

### 관련 프로젝트 문서

`AGENTS.md`, `CONTRIBUTING.md`, `docs/AGENTS.md`, `e2e-playwright/alerting-suite/AGENTS.md`, `e2e-playwright/dashboard-new-layouts/AGENTS.md`, `pkg/router/specs/2026-08-17-router-discovery-openapi-design.md`, `pkg/router/specs/2026-08-19-router-circuit-breaker-design.md`

### 요청과 상태 변경

- `public/app/app.ts` — 처리하는 이벤트는 `click`입니다.
- `public/boot/index.ts` — 상태 접근에는 `sessionStorage.setItem`을 사용합니다.

### 적용 문서

- `AGENTS.md` (170행)
- `CONTRIBUTING.md` (136행)
- `docs/AGENTS.md` (150행)
- `e2e-playwright/alerting-suite/AGENTS.md` (144행)
- `e2e-playwright/dashboard-new-layouts/AGENTS.md` (175행)
- `packages/grafana-o11y-ds-frontend/CONTRIBUTING.md` (39행)

### 구성요소 간 처리 흐름

- `packages/get-document/index.js:33` · `getDocument` → {`isDocument`}

검토 기준 커밋은 `b9a7d2b9ec45e48c3d566cc24175790d06c21355`입니다.
