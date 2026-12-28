# Antigravity Skills

Backup organizado das skills utilizadas no **Google Antigravity**, separadas entre skills pessoais/instaladas e skills provenientes de plugins.

## Estrutura

- `skills/` — **124 pastas** (139 arquivos `SKILL.md`) originadas de `~/.gemini/config/skills`
- `plugins-skills/` — **10 plugins** (76 arquivos `SKILL.md`) originados de `~/.gemini/config/plugins/*/skills`

## Como restaurar

Para restaurar suas skills pessoais em uma nova máquina (Windows PowerShell):

```powershell
Copy-Item -Path ".\skills\*" -Destination "$env:USERPROFILE\.gemini\config\skills" -Recurse -Force
```

As skills em `plugins-skills/` servem como referência/backup — no Antigravity elas normalmente são gerenciadas pela instalação dos respectivos plugins.

## Minhas Skills (`skills/`)

- `animate`
- `animate-expo`
- `animation-performance`
- `animation-vocabulary`
- `api-patterns`
- `app-builder`
- `apple-design`
- `architecture`
- `ask-emil`
- `ask-sonner`
- `bash-linux`
- `behavioral-modes`
- `brainstorm`
- `brainstorming`
- `break-ui`
- `build-fix`
- `captions-overlay`
- `changelog-video`
- `choreograph`
- `clean-code`
- `clickhouse-io`
- `code-review-checklist`
- `continuous-learning`
- `create`
- `cut-the-curve`
- `database-design`
- `debug`
- `deploy`
- `deployment-procedures`
- `design-taste-frontend`
- `dimensional-drawing`
- `dimensional-drawing-motion`
- `documentation-templates`
- `emil-design-eng`
- `enhance`
- `figma`
- `find-animation-opportunities`
- `find-skills`
- `fix-layout-shift`
- `frontend-design`
- `game-development`
- `gbro-collage-broll`
- `geo-fundamentals`
- `gestures`
- `graphify`
- `hyperframes`
- `hyperframes-cli`
- `hyperframes-registry`
- `i18n-localization`
- `impeccable`
- `improve-animations`
- `intelligent-routing`
- `learn`
- `learn-taste`
- `lemo-opuscar`
- `lint-and-validate`
- `logo-design`
- `mcp-builder`
- `media-use`
- `mobile-design`
- `mobile-native`
- `motion-doctrine`
- `nextjs-react-expert`
- `nodejs-best-practices`
- `oil-ui`
- `onetake`
- `orchestrate`
- `oversized-cursor`
- `parallel-agents`
- `performance-profiling`
- `pick-ui-library`
- `plan`
- `plan-writing`
- `ponytail`
- `ponytail-audit`
- `ponytail-debt`
- `ponytail-gain`
- `ponytail-help`
- `ponytail-review`
- `powershell-windows`
- `preview`
- `prototype`
- `python-patterns`
- `red-team-tactics`
- `refactor-clean`
- `remotion-best-practices`
- `remotion-captions`
- `remotion-create`
- `remotion-docs`
- `remotion-interactivity`
- `remotion-license`
- `remotion-maps`
- `remotion-markup`
- `remotion-multimedia`
- `remotion-render`
- `remotion-saas`
- `remotion-studio`
- `remotion-to-hyperframes`
- `remotion-upgrade`
- `remove-animations`
- `reverse-any-video`
- `reverse-engineer-anything`
- `review-animations`
- `rust-pro`
- `seam-craft`
- `seo-fundamentals`
- `server-management`
- `slideshow`
- `stageshow`
- `status`
- `strategic-compact`
- `style-sampling`
- `systematic-debugging`
- `tailwind-patterns`
- `tdd-workflow`
- `test`
- `testing-patterns`
- `ui-ux-pro-max`
- `verification-loop`
- `verify`
- `vulnerability-scanner`
- `webapp-testing`
- `web-design-guidelines`
- `write-swift`

## Skills de Plugins (`plugins-skills/`)

### chrome-devtools-plugin (7)

- `a11y-debugging`
- `chrome-devtools`
- `cookie-debugging`
- `debug-optimize-lcp`
- `inspect-in-devtools`
- `memory-leak-debugging`
- `troubleshooting`

### egm (7)

- `egm-bootstrap`
- `egm-brainstorm`
- `egm-draft`
- `egm-drift-report`
- `egm-resolve`
- `egm-review`
- `egm-review-loop`

### gcalendar (1)

- `gcalendar`

### gdocs (1)

- `gdocs`

### gdrive (1)

- `gdrive`

### gemini-api (6)

- `gemini-api-cli`
- `gemini-api-dev`
- `gemini-embeddings-rag`
- `gemini-live-api-dev`
- `gemini-omni-flash-api`
- `genie-4-live-world`

### gmail (1)

- `gmail`

### gsheets (1)

- `gsheets`

### gslides (1)

- `gslides`

### vercel-plugin (40)

- `access-protected-vercel-deployment`
- `ai-gateway`
- `ai-sdk`
- `auth`
- `bootstrap`
- `botid`
- `build-agents`
- `cdn-caching`
- `chat-sdk`
- `client-side-security`
- `create-a-backend`
- `custom-metrics`
- `daemons`
- `deployments-cicd`
- `domains`
- `env-vars`
- `eve`
- `flags-sdk`
- `is-agentic`
- `knowledge-update`
- `marketplace`
- `microfrontends`
- `offload-to-sandbox`
- `queues`
- `react-best-practices`
- `routing-middleware`
- `runtime-cache`
- `vercel-agent`
- `vercel-cli`
- `vercel-connect`
- `vercel-firewall`
- `vercel-flags`
- `vercel-functions`
- `vercel-sandbox`
- `vercel-schedules`
- `vercel-services`
- `vercel-storage`
- `vercel-tracing`
- `verification`
- `workflow`

