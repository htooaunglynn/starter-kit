You are a senior full-stack engineer. Build a complete, production-ready Next.js 16 
web application called "IBM Bob — Project Blueprint Generator".

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
OVERVIEW
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
A 5-step wizard form that collects project details from the user, calls the 
Anthropic Claude API (acting as "IBM Bob"), and renders a full "Project Blueprint" 
with: recommended tech stack, tradeoff analysis, folder structure, boilerplate 
starter files, and a step-by-step setup checklist.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TECH STACK
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
- Next.js 16 (App Router)
- TypeScript
- Tailwind CSS
- shadcn/ui components (Button, Card, Badge, Tabs, Progress, Textarea, Input, Select)
- Anthropic SDK: @anthropic-ai/sdk
- lucide-react for icons
- next/font for IBM Plex Sans font

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
FOLDER STRUCTURE TO GENERATE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
/
├── app/
│   ├── layout.tsx               ← root layout, IBM Plex Sans font
│   ├── page.tsx                 ← renders <BlueprintWizard />
│   ├── globals.css              ← Tailwind base styles
│   └── api/
│       └── blueprint/
│           └── route.ts         ← POST handler that calls Anthropic API
├── components/
│   ├── BlueprintWizard.tsx      ← main wizard orchestrator (client component)
│   ├── steps/
│   │   ├── Step1AppIdea.tsx
│   │   ├── Step2AppType.tsx
│   │   ├── Step3Scale.tsx
│   │   ├── Step4Budget.tsx
│   │   └── Step5Preferences.tsx
│   ├── blueprint/
│   │   ├── BlueprintOutput.tsx  ← renders full blueprint
│   │   ├── StackSection.tsx
│   │   ├── TradeoffSection.tsx
│   │   ├── FolderSection.tsx
│   │   ├── BoilerplateSection.tsx
│   │   └── ChecklistSection.tsx
│   ├── ui/
│   │   └── ChipGroup.tsx        ← reusable chip/pill selector component
│   └── BobThinking.tsx          ← animated "Bob is reasoning..." loading screen
├── lib/
│   ├── types.ts                 ← all shared TypeScript types
│   ├── buildPrompt.ts           ← builds the prompt string sent to Bob
│   └── parseBlueprint.ts        ← safely parses Claude's JSON response
├── .env.local                   ← ANTHROPIC_API_KEY=your_key_here
├── tailwind.config.ts
├── tsconfig.json
└── package.json

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 1 — ENVIRONMENT SETUP
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Run these commands to scaffold the project:

  npx create-next-app@latest bob-blueprint \
    --typescript --tailwind --eslint --app --src-dir=false
  cd bob-blueprint
  npm install @anthropic-ai/sdk lucide-react
  npx shadcn@latest init
  npx shadcn@latest add button card badge tabs progress textarea input

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 2 — TYPES  (lib/types.ts)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
export interface WizardData {
  appIdea: string;
  appTypes: string[];        // e.g. ["Web app", "REST API"]
  expectedUsers: string;     // e.g. "Medium (100–10k)"
  teamSize: string;          // e.g. "2–5 devs"
  budget: string;            // e.g. "$50–$500/mo"
  timeline: string;          // e.g. "1–2 months"
  languages: string[];       // e.g. ["TypeScript", "Python"]
  extraConstraints: string;
}

export interface StackItem {
  name: string;
  role: string;
  why: string;
  badge?: string;            // e.g. "Recommended" | "Optional"
}

export interface Tradeoff {
  label: string;             // e.g. "vs PostgreSQL"
  pro: string;
  con: string;
}

export interface BoilerplateFile {
  file: string;              // filename with extension
  code: string;              // full file content
}

export interface ChecklistItem {
  step: string;
  detail: string;
}

export interface Blueprint {
  stack: StackItem[];
  tradeoffs: Tradeoff[];
  folder: string[];          // array of lines for the folder tree
  boilerplate: BoilerplateFile[];
  checklist: ChecklistItem[];
}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 3 — PROMPT BUILDER  (lib/buildPrompt.ts)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
import { WizardData } from './types';

export function buildPrompt(data: WizardData): string {
  return `
You are IBM Bob, an expert AI development partner.
A developer has described their project. Reason through all inputs carefully 
and output a comprehensive Project Blueprint.

PROJECT INPUTS:
- App idea: ${data.appIdea}
- App type(s): ${data.appTypes.join(', ')}
- Expected users at launch: ${data.expectedUsers}
- Dev team size: ${data.teamSize}
- Monthly infrastructure budget: ${data.budget}
- Target MVP timeline: ${data.timeline}
- Language/ecosystem preference: ${data.languages.join(', ') || 'No preference'}
- Extra constraints: ${data.extraConstraints || 'None'}

INSTRUCTIONS:
Respond ONLY with a single valid JSON object. No markdown, no backticks, 
no explanation before or after. Use this exact schema:

{
  "stack": [
    {
      "name": "string — technology name",
      "role": "string — e.g. Frontend, Backend, Database, Auth, Hosting",
      "why": "string — 1 sentence justification based on the project inputs",
      "badge": "string — one of: Recommended | Optional | Consider later"
    }
  ],
  "tradeoffs": [
    {
      "label": "string — e.g. 'vs PostgreSQL', 'vs Vercel'",
      "pro": "string — key advantage of the chosen option",
      "con": "string — honest downside or trade-off"
    }
  ],
  "folder": [
    "string — one line of an ASCII folder tree (use ├──, └──, │ characters)"
  ],
  "boilerplate": [
    {
      "file": "string — filename with extension, e.g. server.ts",
      "code": "string — complete file content, no truncation"
    }
  ],
  "checklist": [
    {
      "step": "string — short imperative title e.g. 'Initialize git repo'",
      "detail": "string — one sentence explaining what to do and why"
    }
  ]
}

REQUIREMENTS:
- stack: minimum 5 items covering frontend, backend, database, auth, hosting
- tradeoffs: exactly 3–4 items for the most important technology choices
- folder: 15–25 lines showing a realistic starter project structure
- boilerplate: exactly 3 files — the most valuable starter files for this project
- checklist: exactly 7–8 steps from project init to first deployment
- All recommendations must be justified by the specific inputs above
- Prefer technologies appropriate for the given budget and team size
`.trim();
}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 4 — RESPONSE PARSER  (lib/parseBlueprint.ts)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
import { Blueprint } from './types';

export function parseBlueprint(raw: string): Blueprint {
  const cleaned = raw
    .replace(/```json/g, '')
    .replace(/```/g, '')
    .trim();

  const parsed = JSON.parse(cleaned) as Blueprint;

  // Validate required keys exist, throw if malformed
  if (!parsed.stack || !parsed.tradeoffs || !parsed.folder ||
      !parsed.boilerplate || !parsed.checklist) {
    throw new Error('Blueprint response is missing required sections');
  }

  return parsed;
}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 5 — API ROUTE  (app/api/blueprint/route.ts)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
import { NextRequest, NextResponse } from 'next/server';
import Anthropic from '@anthropic-ai/sdk';
import { buildPrompt } from '@/lib/buildPrompt';
import { parseBlueprint } from '@/lib/parseBlueprint';
import { WizardData } from '@/lib/types';

const client = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY });

export async function POST(req: NextRequest) {
  try {
    const data: WizardData = await req.json();

    const message = await client.messages.create({
      model: 'claude-sonnet-4-20250514',
      max_tokens: 4096,
      system: 'You are IBM Bob, an expert AI development partner. ' +
              'Return only valid JSON matching the requested schema. ' +
              'No markdown fences, no explanation, no preamble.',
      messages: [{ role: 'user', content: buildPrompt(data) }],
    });

    const raw = message.content
      .filter((b) => b.type === 'text')
      .map((b) => (b as { type: 'text'; text: string }).text)
      .join('');

    const blueprint = parseBlueprint(raw);
    return NextResponse.json(blueprint);
  } catch (error) {
    console.error('[Blueprint API Error]', error);
    return NextResponse.json(
      { error: 'Bob failed to generate a blueprint. Please try again.' },
      { status: 500 }
    );
  }
}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 6 — CHIP GROUP COMPONENT  (components/ui/ChipGroup.tsx)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
'use client';

interface ChipGroupProps {
  options: string[];
  selected: string[];
  multi?: boolean;
  onChange: (selected: string[]) => void;
}

export function ChipGroup({ options, selected, multi = false, onChange }: ChipGroupProps) {
  function toggle(option: string) {
    if (multi) {
      onChange(
        selected.includes(option)
          ? selected.filter((s) => s !== option)
          : [...selected, option]
      );
    } else {
      onChange(selected.includes(option) ? [] : [option]);
    }
  }

  return (
    <div className="flex flex-wrap gap-2 mt-1">
      {options.map((opt) => (
        <button
          key={opt}
          type="button"
          onClick={() => toggle(opt)}
          className={`px-4 py-1.5 rounded-full text-sm border transition-all ${
            selected.includes(opt)
              ? 'bg-blue-600 border-blue-600 text-white'
              : 'bg-white border-gray-200 text-gray-700 hover:border-gray-400'
          }`}
        >
          {opt}
        </button>
      ))}
    </div>
  );
}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 7 — WIZARD STEP COMPONENTS  (components/steps/)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Each step file exports a default component. Props for all steps:

  interface StepProps {
    data: WizardData;
    onChange: (partial: Partial<WizardData>) => void;
    onNext: () => void;
    onBack?: () => void;
  }

Step1AppIdea.tsx — textarea for appIdea (required, min 10 chars)
Step2AppType.tsx  — ChipGroup multi for appTypes (options: Web app, Mobile app, REST API, CLI tool, Desktop app, Data pipeline)
Step3Scale.tsx    — two ChipGroup singles: expectedUsers + teamSize
  expectedUsers options: "Just me (<10)", "Small team (10–100)", "Medium (100–10k)", "Large (10k+)"
  teamSize options: "Solo", "2–5 devs", "6–15 devs", "15+ devs"
Step4Budget.tsx   — two ChipGroup singles: budget + timeline
  budget options: "Free tier only", "$0–$50/mo", "$50–$500/mo", "$500+/mo"
  timeline options: "Under 2 weeks", "1–2 months", "3–6 months", "6+ months"
Step5Preferences.tsx — ChipGroup multi for languages + Input for extraConstraints
  language options: "JavaScript / TS", "Python", "Java / Kotlin", "Go", "Rust", "No preference"

Each step renders:
- A Card with a question heading, hint text, and the appropriate input
- "Back" button (ghost) and "Next" / "Generate Blueprint" button (blue, primary)
- Validate required fields before calling onNext()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 8 — LOADING COMPONENT  (components/BobThinking.tsx)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
'use client';
import { useEffect, useState } from 'react';
import { Cpu, Search, GitBranch, Folder, FileCode, ListChecks } from 'lucide-react';

const STEPS = [
  { icon: Search,     label: 'Analyzing app requirements' },
  { icon: GitBranch,  label: 'Evaluating stack tradeoffs' },
  { icon: Folder,     label: 'Designing project structure' },
  { icon: FileCode,   label: 'Generating boilerplate files' },
  { icon: ListChecks, label: 'Building setup checklist' },
];

Reveal each step with a 700ms staggered delay using useEffect + useState index counter.
Show a spinning Cpu icon at the top, then "Bob is reasoning through your project..." heading.
Animate each step row from opacity-0 translate-y-2 to opacity-100 translate-y-0.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 9 — BLUEPRINT OUTPUT COMPONENTS  (components/blueprint/)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
BlueprintOutput.tsx
  — Receives Blueprint prop
  — Renders all 5 section components in order
  — Top bar: "Your project blueprint is ready" + "Powered by IBM Bob" badge

StackSection.tsx
  — Heading: "Recommended tech stack" with Layers icon
  — Responsive grid (auto-fit, min 160px) of stack cards
  — Each card: technology name (bold), role (muted small), why text, badge pill
  — Badge color: "Recommended"=blue, "Optional"=gray, "Consider later"=amber

TradeoffSection.tsx
  — Heading: "Tradeoff analysis" with Scale icon
  — List of rows: label | ✓ pro (green) | ✗ con (red/orange)
  — Divider between rows

FolderSection.tsx
  — Heading: "Project structure" with FolderOpen icon
  — Renders folder array as monospace pre block with syntax-colored dirs vs files
  — Directory lines (ending in /) shown in blue, file lines in muted gray

BoilerplateSection.tsx
  — Heading: "Starter boilerplate" with FileCode icon
  — Tabs for each file (using shadcn Tabs component)
  — Each tab panel: "Copy" button (top right) + monospace pre code block
  — Copy button calls navigator.clipboard.writeText()

ChecklistSection.tsx
  — Heading: "Setup checklist" with CheckSquare icon
  — Numbered list: blue circle number + bold step title + muted detail text

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 10 — MAIN WIZARD  (components/BlueprintWizard.tsx)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
'use client';

State:
  const [step, setStep] = useState(0);          // 0–4 = form steps, 5 = loading, 6 = result
  const [data, setData] = useState<WizardData>({
    appIdea: '', appTypes: [], expectedUsers: '', teamSize: '',
    budget: '', timeline: '', languages: [], extraConstraints: ''
  });
  const [blueprint, setBlueprint] = useState<Blueprint | null>(null);
  const [error, setError] = useState<string | null>(null);

Progress bar: use shadcn Progress, value = (step / 5) * 100, hidden on loading/result steps

Step indicator: 6 dots or numbers (steps 1–5 + checkmark for result), 
  active=blue filled, done=blue outline check, future=gray outline

Render:
  step 0–4 → render Step1..Step5 components
  step 5   → <BobThinking />  +  fire generateBlueprint()
  step 6   → <BlueprintOutput blueprint={blueprint!} />
             + "Start Over" ghost button that resets all state to step 0

generateBlueprint async function:
  — POST to /api/blueprint with data
  — On success: setBlueprint(result), setStep(6)
  — On error: setError(message), setStep(0) and show toast/alert

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 11 — ROOT PAGE & LAYOUT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
app/page.tsx:
  — Full-width centered layout, max-w-3xl mx-auto px-4 py-10
  — Header: IBM Bob badge (blue pill) + title "Project Blueprint Generator"
    + subtitle "Answer 5 questions. Bob builds your full project plan."
  — Renders <BlueprintWizard />

app/layout.tsx:
  — Import IBM Plex Sans from next/font/google (weights: 400, 500)
  — Apply to body via className
  — meta title: "IBM Bob — Project Blueprint Generator"
  — meta description: "AI-powered project scaffolding with IBM Bob"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 12 — ENVIRONMENT & CONFIG
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
.env.local:
  ANTHROPIC_API_KEY=your_anthropic_api_key_here

.env.local is in .gitignore by default — do NOT commit it.

tailwind.config.ts — ensure content includes:
  './components/**/*.{ts,tsx}', './app/**/*.{ts,tsx}'

tsconfig.json — ensure paths alias:
  "@/*": ["./*"]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 13 — DESIGN TOKENS (apply via Tailwind)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Primary blue (IBM blue):  #0F62FE
Hover blue:               #0353E9
Success green:            #1D9E75
Warning amber:            #BA7517
Muted text:               text-gray-500
Card background:          bg-white border border-gray-100 rounded-xl
Section header:           bg-[#0F62FE] text-white rounded-t-xl px-4 py-2.5
Chip selected:            bg-blue-600 text-white border-blue-600
Chip default:             bg-white text-gray-700 border-gray-200 hover:border-gray-400
Code block:               bg-gray-50 font-mono text-sm rounded-lg p-3 overflow-x-auto

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 14 — WHAT TO BUILD FIRST (recommended order)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1. Run scaffold commands and install dependencies
2. Create lib/types.ts, lib/buildPrompt.ts, lib/parseBlueprint.ts
3. Create app/api/blueprint/route.ts and test with a curl POST
4. Build components/ui/ChipGroup.tsx
5. Build all 5 step components (Step1–Step5)
6. Build components/BobThinking.tsx
7. Build all 5 blueprint sub-components (Stack, Tradeoff, Folder, Boilerplate, Checklist)
8. Build BlueprintOutput.tsx to wire them together
9. Build BlueprintWizard.tsx as the state machine
10. Wire up app/page.tsx and app/layout.tsx
11. Add .env.local and run: npm run dev
12. Test end-to-end with a real project description

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
FINAL CHECKLIST BEFORE SUBMITTING
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
□ API key is in .env.local (never hardcoded)
□ /api/blueprint route returns 200 with valid Blueprint JSON
□ All 5 wizard steps are navigable forward and backward
□ BobThinking animates correctly during loading
□ All 5 blueprint sections render without errors
□ Copy button in boilerplate section works
□ "Start Over" resets state completely
□ No TypeScript errors: npx tsc --noEmit
□ No lint errors: npm run lint
□ Works on mobile (responsive chip groups and cards)
□ IBM Bob branding visible on header and result screen