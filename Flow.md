### User Journey (Step by Step)

User lands on page
      │
      ▼
Step 1 — "What does your app do?"
  → Textarea input, free text, required
      │
      ▼
Step 2 — "What type of application?"
  → Multi-select chips: Web app / Mobile app / REST API / 
    CLI tool / Desktop app / Data pipeline
      │
      ▼
Step 3 — "Expected users & team size"
  → Two single-select chip groups:
    · Users: Just me / Small team / Medium / Large
    · Team:  Solo / 2–5 devs / 6–15 devs / 15+ devs
      │
      ▼
Step 4 — "Budget & timeline"
  → Two single-select chip groups:
    · Budget:   Free tier / $0–$50/mo / $50–$500/mo / $500+/mo
    · Timeline: Under 2 weeks / 1–2 months / 3–6 months / 6+ months
      │
      ▼
Step 5 — "Preferences & constraints"
  → Multi-select chips: JS/TS / Python / Java/Kotlin / Go / Rust / No preference
  → Optional free-text input for extra constraints
      │
      ▼
"Generate Blueprint" button clicked
      │
      ▼
Loading screen — "Bob is reasoning through your project..."
  → 5 animated steps appear one by one (700ms stagger):
    · Analyzing app requirements
    · Evaluating stack tradeoffs
    · Designing project structure
    · Generating boilerplate files
    · Building setup checklist
      │
      ▼ (API call completes)
Blueprint Output Screen — 5 sections:
  1. Recommended tech stack (cards grid)
  2. Tradeoff analysis (pro/con rows)
  3. Project folder structure (tree view)
  4. Starter boilerplate files (tabbed code blocks)
  5. Setup checklist (numbered steps)
      │
      ▼
"Start Over" button → resets everything back to Step 1


========================

### Data Flow (Technical)

BROWSER                          NEXT.JS SERVER              ANTHROPIC API
  │                                    │                           │
  │  User fills 5 steps                │                           │
  │  State: WizardData object          │                           │
  │                                    │                           │
  │── POST /api/blueprint ────────────>│                           │
  │   body: WizardData (JSON)          │                           │
  │                                    │── buildPrompt(data) ──>   │
  │                                    │   creates prompt string   │
  │                                    │                           │
  │                                    │── client.messages.create ─>
  │                                    │   model: claude-sonnet-4  │
  │                                    │   system: "You are Bob"   │
  │                                    │   user: [prompt string]   │
  │                                    │                           │
  │                                    │<── raw JSON string ───────│
  │                                    │                           │
  │                                    │── parseBlueprint(raw) ──> │
  │                                    │   strips fences           │
  │                                    │   JSON.parse()            │
  │                                    │   validates schema        │
  │                                    │                           │
  │<── 200 { Blueprint JSON } ─────────│                           │
  │                                    │                           │
  │  setBlueprint(result)              │                           │
  │  setStep(6) → show output          │                           │

===========================

### State Machine (BlueprintWizard)

States:
  0 = Step 1 form (App Idea)
  1 = Step 2 form (App Type)
  2 = Step 3 form (Scale)
  3 = Step 4 form (Budget)
  4 = Step 5 form (Preferences)
  5 = Loading (API call in flight)
  6 = Result (Blueprint rendered)

Transitions:
  0 → 1  : onNext() from Step1, validates appIdea not empty
  1 → 2  : onNext() from Step2
  2 → 3  : onNext() from Step3
  3 → 4  : onNext() from Step4
  4 → 5  : onNext() from Step5 → fires generateBlueprint()
  5 → 6  : API returns successfully → setBlueprint + setStep(6)
  5 → 0  : API fails → setError + reset to step 0, show error alert
  6 → 0  : User clicks "Start Over" → reset all state
  N → N-1: Any step's onBack() → setStep(step - 1)

Data shape (WizardData):
  {
    appIdea: string           // required
    appTypes: string[]        // min 1 recommended
    expectedUsers: string     // single value
    teamSize: string          // single value
    budget: string            // single value
    timeline: string          // single value
    languages: string[]       // can be empty
    extraConstraints: string  // optional
  }




============

  ### What Gets Sent to IBM Bob (The Prompt)

  System message:
  "You are IBM Bob, an expert AI development partner.
   Return only valid JSON matching the requested schema.
   No markdown fences, no explanation, no preamble."

User message (built by buildPrompt.ts):
  PROJECT INPUTS:
  - App idea: [user's textarea answer]
  - App type(s): [selected chips joined by comma]
  - Expected users at launch: [selected chip]
  - Dev team size: [selected chip]
  - Monthly infrastructure budget: [selected chip]
  - Target MVP timeline: [selected chip]
  - Language preference: [selected chips or "No preference"]
  - Extra constraints: [free text or "None"]

  INSTRUCTIONS:
  Respond ONLY with a single valid JSON object matching this schema:
  {
    "stack": [ { name, role, why, badge } × 5+ ],
    "tradeoffs": [ { label, pro, con } × 3–4 ],
    "folder": [ "string line of ASCII tree" × 15–25 ],
    "boilerplate": [ { file, code } × 3 ],
    "checklist": [ { step, detail } × 7–8 ]
  }

================


  ### What Bob Returns (Blueprint Schema)

  {
  stack: [
    {
      name: string,      // e.g. "Next.js"
      role: string,      // e.g. "Frontend Framework"
      why: string,       // 1-sentence justification
      badge: string      // "Recommended" | "Optional" | "Consider later"
    }
    // minimum 5 items: frontend, backend, database, auth, hosting
  ],

  tradeoffs: [
    {
      label: string,     // e.g. "vs PostgreSQL"
      pro: string,       // advantage of chosen option
      con: string        // honest trade-off
    }
    // 3–4 items
  ],

  folder: [
    // ASCII tree lines, e.g.:
    "my-app/",
    "├── src/",
    "│   ├── components/",
    "│   └── pages/",
    "└── package.json"
    // 15–25 lines
  ],

  boilerplate: [
    {
      file: string,      // e.g. "server.ts"
      code: string       // complete file content, no truncation
    }
    // exactly 3 files
  ],

  checklist: [
    {
      step: string,      // e.g. "Initialize git repository"
      detail: string     // e.g. "Run git init and create .gitignore"
    }
    // 7–8 steps
  ]
}

==============================

### Component Tree


app/page.tsx
└── <BlueprintWizard>              ← owns all state
    ├── <ProgressBar>              ← shadcn Progress, 0–100%
    ├── <StepIndicator>            ← 6 dots showing current position
    │
    ├── [step 0] <Step1AppIdea>
    ├── [step 1] <Step2AppType>
    ├── [step 2] <Step3Scale>
    ├── [step 3] <Step4Budget>
    ├── [step 4] <Step5Preferences>
    │           └── <ChipGroup>   ← reusable multi/single chip selector
    │
    ├── [step 5] <BobThinking>    ← animated loading, fires API call
    │
    └── [step 6] <BlueprintOutput>
        ├── <StackSection>         ← grid of tech stack cards
        ├── <TradeoffSection>      ← pro/con comparison rows
        ├── <FolderSection>        ← monospace ASCII tree
        ├── <BoilerplateSection>   ← tabbed code blocks + copy button
        └── <ChecklistSection>     ← numbered step 
        

======================

### Error Handling Rules

API call fails (network error, 500, timeout):
  → Log error to console
  → setError("Bob failed to generate a blueprint. Please try again.")
  → setStep(0) — send user back to start
  → Show error alert/toast above the form

JSON parse fails:
  → parseBlueprint throws
  → Caught by route.ts try/catch
  → Returns 500 with { error: "..." }

Missing required field in Blueprint:
  → parseBlueprint throws "Blueprint response is missing required sections"
  → Same 500 path above

User submits without required fields:
  → Each Step component validates before calling onNext()
  → Step1: appIdea must be non-empty (min 10 chars recommended)
  → Other steps: show inline warning but allow proceeding


=======================

  ###  IBM Bob Branding Requirements

  Every screen must show:
  → Blue pill badge: [CPU icon] "IBM Bob" in #0F62FE background, white text

Header (always visible):
  → IBM Bob badge + "Project Blueprint Generator" title
  → Subtitle: "Answer 5 questions. Bob builds your full project plan."

Loading screen:
  → Spinning CPU icon (blue)
  → "Bob is reasoning through your project..."

Result screen top bar:
  → "✓ Your project blueprint is ready"
  → "⚡ Powered by IBM Bob" (right-aligned, muted)

Result section headers:
  → Blue (#0F62FE) background bar with white icon + label

================

### Build Order for the Agent

Phase 1 — Foundation (no UI yet)
  1. Scaffold with create-next-app + install deps
  2. lib/types.ts
  3. lib/buildPrompt.ts
  4. lib/parseBlueprint.ts
  5. app/api/blueprint/route.ts
  → TEST: curl -X POST /api/blueprint with sample WizardData JSON
  → Expected: valid Blueprint JSON back from Bob

Phase 2 — Input UI
  6. components/ui/ChipGroup.tsx
  7. components/steps/Step1AppIdea.tsx
  8. components/steps/Step2AppType.tsx
  9. components/steps/Step3Scale.tsx
  10. components/steps/Step4Budget.tsx
  11. components/steps/Step5Preferences.tsx
  → TEST: each step renders, chips work, back/next navigates

Phase 3 — Output UI
  12. components/blueprint/StackSection.tsx
  13. components/blueprint/TradeoffSection.tsx
  14. components/blueprint/FolderSection.tsx
  15. components/blueprint/BoilerplateSection.tsx
  16. components/blueprint/ChecklistSection.tsx
  17. components/blueprint/BlueprintOutput.tsx
  → TEST: pass mock Blueprint JSON, all sections render correctly

Phase 4 — Wire everything together
  18. components/BobThinking.tsx
  19. components/BlueprintWizard.tsx
  20. app/page.tsx + app/layout.tsx
  → TEST: full end-to-end flow with real API call

Phase 5 — Polish
  21. Error states and alerts
  22. Mobile responsiveness check
  23. TypeScript: npx tsc --noEmit
  24. Lint: npm run lint

=====================

### Key Constraints to Never Violate

✗ Never hardcode the Anthropic API key — always read from process.env.ANTHROPIC_API_KEY
✗ Never call the Anthropic API from the browser/client — only from route.ts (server)
✗ Never render raw HTML from Bob's response — always parse as JSON first
✗ Never use <form> tags — use onClick handlers (Next.js App Router requirement)
✗ Never skip the parseBlueprint validation step — Bob can return malformed JSON
✗ Never show the loading screen without firing the API call at the same time
✗ Never let "Start Over" keep any previous blueprint or form data in state