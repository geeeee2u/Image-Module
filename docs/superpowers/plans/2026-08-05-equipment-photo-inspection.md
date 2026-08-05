# 설비 사진 검사 앱 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** LAN 사용자가 설비 사진 한 장을 촬영·업로드해 NVIDIA OCR/VL 판정을 받고 Neon에 기록하는 웹 앱을 만든다.

**Architecture:** 클라이언트는 사진과 기준만 Route Handler로 보낸다. Node.js Route Handler가 640px 이미지 파일을 저장하고 OCR→VL 판정을 순차 실행한 다음, 검증된 결과를 Neon에 기록한다. 클라이언트는 검사 결과 및 최근 6건을 JSON API로 읽고 결함 박스를 사진 위에 표시한다.

**Tech Stack:** Next.js 16.3 App Router, React 19, TypeScript, Tailwind CSS 4, Sharp, Zod, NVIDIA API, `@neondatabase/serverless`, Vitest.

## Global Constraints

- 사진은 한 장만 받으며, 서버 전송·AI 판정 전 긴 변이 640px 이하가 되도록 종횡비를 보존해 축소한다.
- 사진 파일은 `public/uploads`에, 검사 메타데이터와 결과는 Neon `inspections` 테이블 한 행에 남긴다.
- `NVIDIA_API_KEY` 및 `DATABASE_URL`은 서버에서만 읽고 클라이언트 코드·응답·로그에 노출하지 않는다.
- OCR에는 `nemotron-ocr-v2`, 최종 판정에는 `nvidia/nemotron-nano-12b-v2-vl`을 사용한다.
- 모바일 입력은 `accept="image/*" capture="environment"`여야 하며, 앱은 인증 없이 LAN 사용자에게 공개된다.
- 최종 판정 JSON은 `verdict`, 0~100 `score`, `reason`, `defects[]`를 포함하며 결함 박스는 0~1000 정규화 좌표를 사용한다.
- Next.js 16 로컬 문서의 Route Handler 규칙을 따른다. Node 파일 시스템과 Sharp를 쓰므로 검사 Route Handler는 Node.js runtime을 명시한다.

## File Structure

- `app/page.tsx` — 검사 화면 조립 및 클라이언트 상태.
- `app/layout.tsx`, `app/globals.css` — 한국어 메타데이터와 반응형 화면 스타일.
- `app/api/inspections/route.ts` — 검사 생성과 최근 검사 목록의 공개 JSON API.
- `components/inspection-form.tsx` — 카메라/파일 입력, 기준, 제출 및 진행 상태.
- `components/inspection-result.tsx` — 점수·사유·OCR·결함 요약과 오버레이된 사진.
- `components/recent-inspections.tsx` — 최근 6건 카드와 선택된 기록 전환.
- `lib/inspection.ts` — Zod 스키마, 공유 타입, AI JSON 정규화.
- `lib/image.ts` — MIME 검증, 640px WebP 변환, 안전한 로컬 파일 저장.
- `lib/nvidia.ts` — OCR 및 VL API 요청, 안전한 JSON 추출.
- `lib/db.ts` — Neon SQL 쿼리와 DB 행→공유 타입 변환.
- `db/schema.sql`, `scripts/init-db.ts` — 테이블 초기화 SQL과 실행 스크립트.
- `tests/lib/*.test.ts`, `tests/api/inspections.route.test.ts` — 단위 및 Route Handler 테스트.
- `.env.example`, `public/uploads/.gitkeep`, `.gitignore`, `package.json`, `vitest.config.ts` — 환경 설정, 테스트 및 업로드 파일 제외.

---

### Task 1: 의존성, 환경 계약, 검사 도메인 타입 확립

**Files:**
- Modify: `package.json`, `.gitignore`
- Create: `.env.example`, `public/uploads/.gitkeep`, `lib/inspection.ts`, `vitest.config.ts`, `tests/lib/inspection.test.ts`

**Interfaces:**
- Produces: `Defect`, `Inspection`, `InspectionResult`, `inspectionResultSchema`, `normalizeInspectionResult(value: unknown): InspectionResult` from `@/lib/inspection`.
- Produces: `npm test` running all `tests/**/*.test.ts` in a Node test environment.

- [ ] **Step 1: Install the runtime and test dependencies**

Run:

```powershell
npm install @neondatabase/serverless sharp zod
npm install -D tsx vitest
```

- [ ] **Step 2: Add a failing result-normalization test**

Create `tests/lib/inspection.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { normalizeInspectionResult } from "@/lib/inspection";

describe("normalizeInspectionResult", () => {
  it("accepts a complete normalized inspection result", () => {
    expect(normalizeInspectionResult({
      verdict: "fail", score: 72, reason: "볼트 주변 균열이 보입니다.",
      defects: [{ label: "균열", confidence: 0.91, x: 100, y: 200, width: 300, height: 120 }],
    })).toMatchObject({ verdict: "fail", score: 72, defects: [{ x: 100, height: 120 }] });
  });

  it("rejects a score and box that exceed the supported range", () => {
    expect(() => normalizeInspectionResult({ verdict: "pass", score: 101, reason: "ok", defects: [] })).toThrow();
    expect(() => normalizeInspectionResult({ verdict: "pass", score: 90, reason: "ok", defects: [{ label: "x", confidence: 1, x: 999, y: 0, width: 2, height: 1 }] })).toThrow();
  });
});
```

- [ ] **Step 3: Run the test to verify it fails**

Run: `npm test -- tests/lib/inspection.test.ts`

Expected: FAIL because `@/lib/inspection` does not exist.

- [ ] **Step 4: Implement the shared contract and test configuration**

Create `lib/inspection.ts` with the exact boundaries:

```ts
export type Defect = { label: string; confidence: number; x: number; y: number; width: number; height: number };
export type InspectionResult = { verdict: "pass" | "fail"; score: number; reason: string; defects: Defect[] };
export type Inspection = InspectionResult & { id: string; createdAt: string; imagePath: string; criteria: string; ocrText: string };
export function normalizeInspectionResult(value: unknown): InspectionResult {
  return inspectionResultSchema.parse(value);
}
```

Define `confidence`, `x`, `y`, `width`, and `height` as finite numbers from 0 through 1000; use a Zod refinement requiring `x + width <= 1000` and `y + height <= 1000`. Set the `vitest` script to `vitest run`, configure the `@` alias in `vitest.config.ts`, create an `.env.example` containing only `NVIDIA_API_KEY=` and `DATABASE_URL=`, and ignore `public/uploads/*` while retaining `.gitkeep`.

- [ ] **Step 5: Run the unit test and type check**

Run:

```powershell
npm test -- tests/lib/inspection.test.ts
npx tsc --noEmit
```

Expected: both commands exit 0.

- [ ] **Step 6: Commit the domain boundary**

```powershell
git add package.json package-lock.json .gitignore .env.example public/uploads/.gitkeep lib/inspection.ts vitest.config.ts tests/lib/inspection.test.ts
git commit -m "feat: define inspection result contract"
```

### Task 2: 파일 축소와 Neon 저장소를 독립 모듈로 구현

**Files:**
- Create: `lib/image.ts`, `lib/db.ts`, `db/schema.sql`, `scripts/init-db.ts`, `tests/lib/image.test.ts`, `tests/lib/db.test.ts`
- Modify: `package.json`

**Interfaces:**
- Consumes: `Inspection`, `InspectionResult` from `@/lib/inspection`.
- Produces: `saveResizedImage(file: File): Promise<{ imagePath: string; dataUrl: string }>` and `createInspection(input): Promise<Inspection>`, `listInspections(limit: number): Promise<Inspection[]>`.

- [ ] **Step 1: Write failing image and row-mapping tests**

Create `tests/lib/image.test.ts` to build a 1600×800 PNG with Sharp, call `saveResizedImage`, open the saved image with `sharp(path).metadata()`, and assert width `640`, height `320`, a `/uploads/` path, and a data URL beginning `data:image/webp;base64,`.

Create `tests/lib/db.test.ts` that imports `mapInspectionRow` and asserts this database row maps `created_at` to an ISO `createdAt` string and parses `defects_json`:

```ts
const row = { id: "a", created_at: new Date("2026-08-05T00:00:00Z"), image_path: "/uploads/a.webp", criteria: "균열", verdict: "fail", score: 72, reason: "균열", ocr_text: "P-101", defects_json: "[{\"label\":\"균열\",\"confidence\":0.9,\"x\":1,\"y\":2,\"width\":3,\"height\":4}]" };
```

- [ ] **Step 2: Run the focused tests to verify they fail**

Run: `npm test -- tests/lib/image.test.ts tests/lib/db.test.ts`

Expected: FAIL because image and database modules do not exist.

- [ ] **Step 3: Implement durable file and DB behavior**

`lib/image.ts` must accept only JPEG, PNG, and WebP MIME types, reject files larger than 10 MiB, generate a UUID WebP filename, call `sharp(buffer).rotate().resize({ width: 640, height: 640, fit: "inside", withoutEnlargement: true }).webp().toBuffer()`, create `public/uploads` recursively, and write the buffer there. Return both `/uploads/<uuid>.webp` and a base64 WebP data URL used only for NVIDIA requests.

Create `db/schema.sql`:

```sql
CREATE TABLE IF NOT EXISTS inspections (
  id UUID PRIMARY KEY, created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(), image_path TEXT NOT NULL,
  criteria TEXT NOT NULL, verdict TEXT NOT NULL CHECK (verdict IN ('pass', 'fail')),
  score INTEGER NOT NULL CHECK (score BETWEEN 0 AND 100), reason TEXT NOT NULL,
  ocr_text TEXT NOT NULL, defects_json JSONB NOT NULL
);
CREATE INDEX IF NOT EXISTS inspections_created_at_idx ON inspections (created_at DESC);
```

`lib/db.ts` must instantiate its Neon client only after checking `DATABASE_URL`, parameterize all values, and expose `mapInspectionRow`, `createInspection`, and `listInspections`. Clamp requested list limits to integers from 1 through 6. `scripts/init-db.ts` must read `db/schema.sql` and execute it with the same Neon client; add `db:init: "tsx scripts/init-db.ts"`.

- [ ] **Step 4: Run focused tests and initialize a configured database**

Run:

```powershell
npm test -- tests/lib/image.test.ts tests/lib/db.test.ts
npm run db:init
```

Expected: tests pass; the second command creates the table when `DATABASE_URL` is configured, otherwise exits with the explicit `DATABASE_URL is required` error.

- [ ] **Step 5: Commit persistent storage**

```powershell
git add lib/image.ts lib/db.ts db/schema.sql scripts/init-db.ts tests/lib/image.test.ts tests/lib/db.test.ts package.json
git commit -m "feat: add image storage and Neon repository"
```

### Task 3: NVIDIA OCR/VL integration and secure inspection API

**Files:**
- Create: `lib/nvidia.ts`, `app/api/inspections/route.ts`, `tests/lib/nvidia.test.ts`, `tests/api/inspections.route.test.ts`

**Interfaces:**
- Consumes: `saveResizedImage`, `createInspection`, `listInspections`, and `normalizeInspectionResult`.
- Produces: `extractOcrText(imageDataUrl: string): Promise<string>`, `analyzeEquipment(input: { imageDataUrl: string; criteria: string; ocrText: string }): Promise<InspectionResult>`, `GET`, and `POST` Route Handlers.

- [ ] **Step 1: Write failing NVIDIA and route tests**

In `tests/lib/nvidia.test.ts`, stub `global.fetch` and assert `analyzeEquipment` posts to `https://integrate.api.nvidia.com/v1/chat/completions` with `model: "nvidia/nemotron-nano-12b-v2-vl"`, a bearer authorization header, image content, the criteria, OCR text, and a prompt that demands JSON only. Feed a fenced JSON response and assert it is normalized.

In `tests/api/inspections.route.test.ts`, mock the image, NVIDIA, and DB modules. Submit `new Request("http://test/api/inspections", { method: "POST", body: formData })` with a JPEG `File` and criteria; assert status 201 and a result containing `/uploads/`. Test GET with `?limit=99` and assert `listInspections(6)`. Test malformed form data receives status 400 and the NVIDIA mock is not called.

- [ ] **Step 2: Run the tests to verify they fail**

Run: `npm test -- tests/lib/nvidia.test.ts tests/api/inspections.route.test.ts`

Expected: FAIL because the NVIDIA module and route do not exist.

- [ ] **Step 3: Implement the two-model pipeline**

`lib/nvidia.ts` must fail fast with `NVIDIA_API_KEY is required`. Both calls use the server-only `Authorization: Bearer ${process.env.NVIDIA_API_KEY}` header and never return that header or key. Implement `extractOcrText` using the NVIDIA OCR v2 model endpoint and its documented image payload. Implement `analyzeEquipment` through NVIDIA's OpenAI-compatible chat completions endpoint, sending `model: "nvidia/nemotron-nano-12b-v2-vl"`, `temperature: 0`, and a Korean instruction that provides OCR text and demands exactly the `InspectionResult` JSON shape. Strip an optional Markdown fence, parse JSON, then call `normalizeInspectionResult`.

In `app/api/inspections/route.ts`, export `runtime = "nodejs"`. POST must read `request.formData()`, require a nonempty trimmed `criteria` of at most 1000 characters and a `File` named `image`, then perform `saveResizedImage → extractOcrText → analyzeEquipment → createInspection` in that order. On user errors return `{ error }` with 400; on configuration, NVIDIA, parsing, or DB failures return `{ error: "검사를 완료하지 못했습니다. 다시 시도해 주세요." }` with 500 without persisting a partial row. GET parses `limit`, calls `listInspections`, and returns `{ inspections }`.

- [ ] **Step 4: Run API-focused verification**

Run:

```powershell
npm test -- tests/lib/nvidia.test.ts tests/api/inspections.route.test.ts
npm run lint
```

Expected: all tests and ESLint pass.

- [ ] **Step 5: Commit the secure API boundary**

```powershell
git add lib/nvidia.ts app/api/inspections/route.ts tests/lib/nvidia.test.ts tests/api/inspections.route.test.ts
git commit -m "feat: add NVIDIA inspection API"
```

### Task 4: 모바일 검사 화면과 결과·기록 UI 구현

**Files:**
- Modify: `app/page.tsx`, `app/layout.tsx`, `app/globals.css`
- Create: `components/inspection-form.tsx`, `components/inspection-result.tsx`, `components/recent-inspections.tsx`, `tests/components/inspection-result.test.tsx`

**Interfaces:**
- Consumes: `Inspection`, `InspectionResult` from `@/lib/inspection` and the two JSON API endpoints.
- Produces: a responsive screen that submits exactly one image, displays an overlay result, and refreshes/selects recent records.

- [ ] **Step 1: Write a failing visual-result unit test**

Configure Vitest with `environment: "jsdom"` for `tests/components/**` and install `@testing-library/react`, `@testing-library/jest-dom`, and `jsdom`. In `tests/components/inspection-result.test.tsx`, render `InspectionResult` with a 1000×1000 image and one defect `{ label: "균열", confidence: 0.91, x: 100, y: 200, width: 300, height: 120 }`; assert the image alt text, `불합격`, `72점`, and an overlay element whose style includes `left: 10%`, `top: 20%`, `width: 30%`, and `height: 12%`.

- [ ] **Step 2: Run the component test to verify it fails**

Run: `npm test -- tests/components/inspection-result.test.tsx`

Expected: FAIL because the component does not exist.

- [ ] **Step 3: Implement the responsive interface**

Make `app/page.tsx` a client component that fetches `/api/inspections?limit=6` on mount, holds the selected `Inspection | null`, and passes a successful POST result back into the list front. `InspectionForm` must use a single file input with `accept="image/*"`, `capture="environment"`, and no `multiple`; show a preview; provide the exact example placeholder `예: 균열, 누유, 부식 여부를 확인해 주세요.`; disable the submit button while pending; and show the API error message accessibly.

`InspectionResult` must place the image and absolute positioned boxes in the same relative container. Use normalized box values as percentages, show the Korean label and `Math.round(confidence * 100)%`, and render pass/fail status, score, reason, OCR text, and an empty-defects message. `RecentInspections` must render six or fewer thumbnail cards in a responsive grid, status color, score, first defect/`이상 없음`, and call `onSelect` on click. Update metadata to Korean (`설비 사진 검사`) and replace the template CSS with a light, touch-friendly responsive design.

- [ ] **Step 4: Run UI, lint, and production-build verification**

Run:

```powershell
npm test -- tests/components/inspection-result.test.tsx
npm run lint
npm run build
```

Expected: all commands exit 0.

- [ ] **Step 5: Commit the user interface**

```powershell
git add app/page.tsx app/layout.tsx app/globals.css components tests/components package.json package-lock.json vitest.config.ts
git commit -m "feat: build equipment inspection interface"
```

### Task 5: LAN 실행 문서화와 실제 흐름 검증

**Files:**
- Modify: `README.md`
- Create: `tests/e2e/inspection-flow.md`

**Interfaces:**
- Consumes: working app, `.env.example`, `npm run db:init`.
- Produces: a reproducible LAN launch procedure and manual acceptance record.

- [ ] **Step 1: Write the manual acceptance checklist before documenting the launch path**

Create `tests/e2e/inspection-flow.md` with checkboxes for: configure both environment variables; run schema setup; launch `npm run dev -- --hostname 0.0.0.0`; find the host private IPv4 address with `ipconfig`; visit `http://<private-ip>:3000` from a phone on the same Wi-Fi; use the camera button; enter the provided criteria; verify score, verdict, OCR, and a defect overlay; reload and confirm the card persists; confirm the seventh newest record is absent from the list.

- [ ] **Step 2: Run the checklist once on the target LAN**

Run:

```powershell
npm run db:init
npm run dev -- --hostname 0.0.0.0
```

Expected: the app starts without exposing either secret in browser developer tools or network response bodies.

- [ ] **Step 3: Document exact setup and limitations**

Update `README.md` with dependency installation, `.env.local` creation from `.env.example`, `npm run db:init`, LAN launch command, Windows Defender Firewall note for port 3000, and the same-Wi-Fi URL pattern. State that `public/uploads` requires a writable persistent server disk and that this intentionally unauthenticated app must not be exposed to the public internet.

- [ ] **Step 4: Run the full automated suite**

Run:

```powershell
npm test
npm run lint
npm run build
git status --short
```

Expected: tests, lint, and build pass; status contains only the README and manual-checklist changes intended for this task.

- [ ] **Step 5: Commit documentation and verification artifacts**

```powershell
git add README.md tests/e2e/inspection-flow.md
git commit -m "docs: add LAN inspection setup guide"
```

## Plan Self-Review

- **Spec coverage:** Task 4 covers the single-photo mobile screen, camera capture, detailed result, overlay, and six cards. Tasks 2–3 cover 640px file persistence, Neon, both named NVIDIA models, result JSON, and server-only secrets. Task 5 covers LAN access. No spec item lacks a task.
- **Placeholder scan:** The plan contains no deferred requirements or unspecified error handling; size, field limits, response codes, schemas, and test commands are explicit.
- **Type consistency:** `InspectionResult` is the NVIDIA result type throughout; `Inspection` adds persistence fields; `Defect` always uses `label`, `confidence`, `x`, `y`, `width`, `height` and 0–1000 coordinates.
