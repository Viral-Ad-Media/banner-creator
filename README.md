# Banner Creator / Social Studio

React/TypeScript workspace for AI banner planning, image generation/editing, reusable avatars, canvas editing, and short video storyboards. Uses Better Auth sessions with Neon PostgreSQL and the separate [Banner Creator API](https://github.com/Viral-Ad-Media/banner-creator-api); provider, auth and database keys stay on the server.

## Requirements documentation

See [PRD, TRD and CRD documents](docs/requirements/README.md) for product scope, technical requirements and customer acceptance criteria.

## Local setup

Use Node.js 22.12+ and npm. Clone both repositories into sibling directories named `banner-creator` and `banner-creator-api`.

```bash
npm ci
npm --prefix ../banner-creator-api ci
cp .env.example .env.local
cp ../banner-creator-api/.env.example ../banner-creator-api/.env
```

Configure the frontend:

```dotenv
VITE_API_BASE_URL=/api
VITE_BACKEND_URL=http://localhost:4000
```

Only public browser configuration belongs in `VITE_*` variables. Set Gemini/OpenRouter, Neon `DATABASE_URL` and `BETTER_AUTH_SECRET` credentials in the **API's** `.env`. See its [README](https://github.com/Viral-Ad-Media/banner-creator-api#readme) for server configuration.

Initialize the API's Neon database with `npm --prefix ../banner-creator-api run db:migrate`. If retaining existing accounts, use its offline `db:import-legacy` procedure **before** opening signup on Neon. The import preserves account UUIDs, profiles, entitlements and saved work; existing sessions must sign in again. See the API README for source access, backups and validation. No Supabase SDK or public database keys are required.

In separate terminals:

```bash
npm run backend:dev
npm run dev
```

Open `http://localhost:3000`; Vite proxies `/api` to the API at `http://localhost:4000`.

```bash
npm run check       # frontend types, regression tests, production build
npm run check:all   # both sibling repositories
npm audit
npm run preview    # preview an existing production build
```

CI runs `npm ci`, checks, and a dependency audit. Regression tests cover shared canvas dimensions, wrapping, explicit layer deletion, and image-deduplicated draft serialization. They do not exercise paid providers or browser media encoders; test those on a staging deployment with the supported browser and actual provider accounts.

## Workspace behavior

- **Banners:** plan a campaign, generate backgrounds, add text/CTA/assets, and edit layers. Card downloads and editor saves use the shared canvas renderer so overlays are included. Document height is 800 px, with width derived from the selected aspect ratio. Shapes, text wrapping, gradients, fonts, and layer order are composited into PNG exports. Fonts load before export; unavailable fonts use browser fallback.
- **Projects:** use Save/Load in the banner workspace to persist an editable project to your account. Saving is explicit; load restores campaign settings, backgrounds, and layers. New generations can reference the selected project. The API enforces owner access and project quotas.
- **Activity:** browse paginated generation history and open stored plan/image results or recover a video. Account output recovery survives clearing local drafts; provider video retention still applies. A recovered background is not a replacement for explicitly saving an editable project.
- **Drafts:** banner, image, and video workspaces save account-scoped drafts asynchronously in IndexedDB. Images are deduplicated within each draft. Existing localStorage drafts migrate only after a successful save. Storage failures display an error. Browser drafts stay on that device; project saves and generation history are server-backed. Closing the browser before a debounce/transaction completes can lose the latest edit.
- **Images/avatars:** uploads are resized/compressed before dispatch. PNG/JPEG/WebP inputs must fit the API's 1,000,000-character data URL limit; the optimized upload target is 350 KB. The avatar library supports up to 12 entries per account.
- **Video:** generate clips and poll by server-issued `generationId`. Recent account video jobs recover when reopening the workspace. Legacy browser jobs with only a provider operation name are not trusted; recover through Activity. Gemini image-to-video uses 8 seconds. Pending video work reserves credits until the provider confirms success/failure.
- **Reels:** export one completed render per current scene, in storyboard order. Audio is mixed through Web Audio into the recorded output. All scenes must be complete and at least two are required. Export is recorded in real time and requires `MediaRecorder`, canvas capture, and Web Audio support. Output is WebM or MP4 according to browser support; silent provider clips remain silent. Keep the tab active during export.

Keyboard delete/undo shortcuts ignore editable form fields, and each layer's trash button deletes that layer. A transient profile-load failure offers retry without discarding a valid session. Generation request keys persist across interrupted requests and are chosen atomically across tabs to avoid buying duplicate work.

Gemini does not accept a 4:5 background ratio in this integration, so it generates a 3:4 background and the canvas crops it to the final 4:5 document. Video downloads are capped at **4,000,000 bytes** by the API; oversized clips return 413. Larger delivery needs an object-storage or streaming implementation.

## Plans and billing

| Tier       | Monthly credits | Project limit |
| ---------- | --------------: | ------------: |
| FREE       |             120 |             5 |
| PRO        |            3000 |           100 |
| ENTERPRISE |           50000 |          1000 |

Plans cost 3 credits, image generation/editing 5, and video 25. The API reserves credits transactionally before dispatch, settles successful work once, and releases confirmed failures. Billing periods use UTC and the generation's creation month. Available credits account for pending reservations. Provider timeouts may leave an uncertain reservation requiring operator review; starting duplicate paid work is not automatically authorized.

**Paid self-service billing is unavailable.** Checkout/portal endpoints return 501 and never grant paid entitlements. Pricing links contact support for paid access. PRO/ENTERPRISE require an operator to verify entitlement until real payment processing and signed subscription webhooks are implemented. There is no implemented team-management workflow.

The API needs a private scheduled `npm run reconcile` job to settle pending videos when users close the browser. See the API README for verified manual resolution of unknown dispatch outcomes and historical billing review.

## Deployment

Deploy the frontend and API as separate projects, each using its own repository root. Frontend: `npm ci`, `npm run build`, output `dist`.

Production frontend environment:

```dotenv
VITE_API_BASE_URL=/api
```

`VITE_BACKEND_URL` controls the development proxy only. Keep production `VITE_API_BASE_URL=/api`: [vercel.json](vercel.json) proxies `/api/:path*` to `https://banner-creator-api.onrender.com/api/:path*` before the SPA fallback. Change that destination if the backend hostname changes. API, auth and downloads all use same-origin requests with cookies. Do not override the API base with a cross-site Render URL; third-party-cookie restrictions can break login. Remove old Supabase environment variables and rebuild after changing frontend configuration.

Set the exact deployed frontend origin in the API's `CORS_ORIGIN` and the API public origin in `BETTER_AUTH_URL`. No database connection URL or auth secret belongs in frontend `VITE_*` values. Password reset uses `/auth?mode=reset&token=...`; the API needs a configured recovery mail sender. Tailwind CSS is compiled during the build.

Rollout order: initialize Neon and optionally import existing data → deploy API → deploy this frontend → configure reconciliation. Generation requests require `Idempotency-Key` and video routes require `generationId`; old API/frontend versions are not interchangeable. Verify login, project save/load, composited PNG exports, activity recovery, credits, and video/reel audio in staging before production deployment. These source changes do not apply migrations, merge PRs, or deploy production automatically.

## Routes and code

Public routes: `/`, `/features`, `/pricing`, `/about`, `/contact`, `/privacy`, `/terms`. Authentication: `/auth` and `/auth?mode=register`. Protected workspace: `/app`.

| Path                                                                         | Responsibility                                         |
| ---------------------------------------------------------------------------- | ------------------------------------------------------ |
| `App.tsx`, `components/AppWorkspace.tsx`                                     | Routes, session recovery, workspace shell              |
| `components/CopyGenerator.tsx`, `components/CanvasEditor.tsx`                | Banner planning and editing                            |
| `components/ImageStudio.tsx`, `components/workspace/VideoGeneratorPanel.tsx` | Image and video workflows                              |
| `components/workspace/ProjectToolbar.tsx`, `ActivitiesPanel.tsx`             | Cloud projects and stored outputs                      |
| `services/apiClient.ts`, `generationRequest.ts`                              | Authenticated requests, deadlines, stable request keys |
| `services/canvasRenderer.ts`, `draftStore.ts`                                | Shared export composition and IndexedDB persistence    |
| `global.css`, `tailwind.config.cjs`, `postcss.config.cjs`                    | Compiled styling                                       |

For request schemas, credit lifecycle, shared limits, and operator procedures, use the [API documentation](https://github.com/Viral-Ad-Media/banner-creator-api#readme).

## Troubleshooting

- **401:** verify active login, the same-origin `/api` proxy, API `BETTER_AUTH_URL`, and exact frontend origin in `CORS_ORIGIN`. Transient API failures should be retried, not handled by deleting the session.
- **400/413:** verify supported image types, compress inputs, or use smaller cloud project snapshots. API JSON requests are limited to 4 MB.
- **402:** available credits or resource quota is exhausted, including held credits. Check Activity; paid checkout is unavailable.
- **409 / UNKNOWN:** keep the existing request key and inspect Activity. Operators must verify uncertain provider outcomes before releasing or settling credits.
- **429/503:** wait and retry; shared rate limiting fails closed if its database is unavailable.
- **Draft storage error:** free browser storage and retry; use explicit project saves for account recovery.
- **Reel export error:** use a browser supporting the required recording APIs and verify every current scene has a completed render.

## Follow-up review fixes (October 6, 2026)

Session refreshes now ignore stale profile responses after sign-out/account changes and process the latest queued refresh. Temporary authentication-service failures retain the browser session. A failed request-key cleanup cannot discard a successful paid output; late completion clears only its own key, never a newer attempt's key.

Draft restoration failures preserve the saved record and pause autosaving. Use **Retry draft recovery** before continuing edits that need local persistence. Unsupported draft versions are preserved for recovery rather than deleted. Image Studio uses the same debounced/unmount save behavior as the other workspaces. Image edits and reference inputs are compressed before dispatch; generation uses at most two reference images in their supplied order. The optimizer targets 350 KB, within the API's encoded limit.

Canvas exports load the selected italic font and apply color/gradient background opacity; form shortcuts also recognize inherited contenteditable fields. Regression tests now cover session races, request cleanup failures, late request keys, and export opacity/font handling. Browser media encoding and actual provider/database rollout checks remain the staging requirements described above.

See [AUDIT.md](AUDIT.md) for the original 25 findings, their resolutions, follow-up defects, and validation boundaries.
