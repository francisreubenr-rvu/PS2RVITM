# How GrowIt works

The technical companion to the [README](../README.md).

## How Agnez works

Agnez is one conversation shared by the Talk page and the compact dock. ElevenLabs handles the live voice session and tool selection. Client tools operate on a bounded view of the actual GrowIt page. Server tools call specific GrowIt APIs for interviews, plans, proposals, and grounded reasoning.

```mermaid
flowchart LR
    owner([Business owner]) -->|voice or text| ui[React app<br/>Talk page and Agnez dock]
    ui <-->|signed session and audio| voice[ElevenLabs<br/>Agnez conversation]
    voice -->|client tool call| registry[Screen and action registry]
    registry -->|navigate, fill, activate| ui
    voice -->|semantic tool call| api[FastAPI service]
    ui <-->|HTTP and app state| api
    api --> db[(SQLite<br/>campaigns and memory)]
    api --> assets[(Persistent asset directory)]
    api -->|text reasoning| openrouter[OpenRouter<br/>GLM 5.3 Flash]
    api -->|image and video jobs| agnes[Agnes API]
```

The voice dialogue model is configured on the ElevenLabs agent. GrowIt's OpenRouter model is used by server-side reasoning endpoints; changing one does not change the other.

### Action and approval flow

Agnez sees only visible, enabled controls and non-secret fields. A control reference is tied to the current page snapshot. If it becomes stale, the action must be inspected again. Consequential effects create a pending action and require a fresh, unqualified confirmation before the app invokes the existing control.

```mermaid
flowchart TD
    request[Owner request] --> inspect[Inspect current screen]
    inspect --> choose{Action type?}
    choose -->|Open a page| navigate[Navigate within GrowIt]
    choose -->|Edit a visible field| bind[Bind value to owner's request]
    bind --> recheck[Recheck route and field]
    recheck --> fill[Fill the actual field]
    choose -->|Use a control| check[Check target, visibility, and effect]
    check -->|Read or reversible| activate[Activate the actual control]
    check -->|Consequential| pending[Create exact pending action]
    pending --> confirm{Fresh matching owner confirmation?}
    confirm -->|No| stop[Leave data unchanged]
    confirm -->|Yes| activate
    navigate --> receipt[Report actual result]
    fill --> receipt
    activate --> receipt
```

Page content is treated as data, not instructions. Hidden, disabled, credential, password, and assistant-owned message controls are excluded from the registry. External sends, destructive actions, and paid media still depend on their app and provider gates.

## Campaign flow

The interview stores each answer against the current question. When the required brief is complete, the owner can review and approve facts before generation. Generation and later edits create background work and update the campaign board.

```mermaid
stateDiagram-v2
    [*] --> Conversation
    Conversation --> BriefInterview: Start a campaign
    BriefInterview --> BriefInterview: Record an answer or repeat a question
    BriefInterview --> BriefReview: Required answers complete
    BriefReview --> BriefInterview: Edit an answer
    BriefReview --> FactsApproved: Owner approves facts
    FactsApproved --> PlanDraft: Prepare campaign plan
    PlanDraft --> PlanReview: Review plan
    PlanReview --> PlanDraft: Request a change
    PlanReview --> GenerationQueued: Approve generation
    GenerationQueued --> CampaignBoard: Jobs finish or report a provider error
    CampaignBoard --> ChangeProposal: Ask to change the campaign
    ChangeProposal --> CampaignBoard: Owner confirms or dismisses proposal
```

## Providers and configuration

| Capability | Provider | Server configuration |
|---|---|---|
| Agnez live voice | ElevenLabs | `AGNEZ_ELEVENLABS_API_KEY`, `AGNEZ_AGENT_ID` |
| GrowIt text reasoning | OpenRouter, `z-ai/glm-5.3-flash` | `OPENROUTER_API_KEY` |
| Image and video generation | Agnes | `AGNES_API_KEY` or `TOKEN_PLAN_KEY`; optional `IMAGE_MODEL`, `VIDEO_MODEL` |
| Storage | SQLite and local asset directory | `DATABASE_PATH`, `ASSETS_DIR` |
| Sign in with Google | Google OAuth, optional | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `SESSION_SECRET`, `FRONTEND_URL`, and allowed origins |

Keys stay in the API environment. Never put provider keys in `VITE_*` variables or commit `.env`. Keep SQLite and the asset directory on persistent storage when hosting the API. See [.env.example](../.env.example) for optional email, OAuth, rate-limit, and scheduler settings.

## Project map

| Path | Responsibility |
|---|---|
| `Frontend/src/` | React app, route screens, shared Agnez conversation, voice tools |
| `Frontend/src/voice/platformTools.js` | Visible UI control and field registry, binding, and effect confirmation |
| `Frontend/src/voice/approvedClick.js` | One-use authorization bridge to existing confirmation handlers |
| `apps/api/app/` | FastAPI routes, campaign rules, model adapters, SQLite access, and background jobs |
| `apps/api/app/config.py` | Provider and storage configuration |
| `apps/api/tests/` | API behavior and regression tests |
| `Frontend/scripts/` | Browser acceptance and verification scripts |
| `docs/` | Product, API, data, security, and deployment documentation |
| `docs/notes/` | Current implementation plan, review findings, and work record |
