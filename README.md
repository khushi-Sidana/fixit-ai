# FixIt AI

**FixIt AI** is an AI-powered debugging web application that helps programmers identify, understand, and fix errors in their code by combining **static code analysis**, **artificial intelligence (`FIXER`)**, and **automated testing**.

## Key Features

- **Syntax-Highlighted Code Editor** (`CodeMirror 6`): Line numbers, bracket matching, auto-close brackets, autocompletion, active line highlight, inline red/amber error gutter markers, and click-to-jump from static diagnostics.
- **Multi-Language Support**: Python, JavaScript, TypeScript, Java, C++, Go, and SQL — each with curated real-world buggy example scenarios.
- **Optional Error Message & Expected Output**: Supply runtime tracebacks, compiler errors, or expected output contracts to ground FIXER's analysis.
- **FIXER — AI Analysis & Chat Assistant**:
  - Structured diagnosis report with root cause, severity, confidence score, step-by-step explanation, why-the-fix-works rationale, complexity analysis, and prevention tips.
  - 3-pillar verification triad (Static Scan · FIXER AI · Automated Tests) with real pipeline timing in milliseconds.
  - Context-aware multi-turn chat assistant grounded in your current code, static issues, diff, and test results.
  - Works **out-of-the-box** with zero configuration using the built-in FIXER Engine, and seamlessly upgrades to **live Gemini 4** (`gemini-4-hydrogen`, `gemini-4-argon`, or `gemini-4-carbon`) when a `GEMINI_API_KEY` is provided in `.env` or Settings.
- **Corrected Code with Highlighted Diff**: Toggle between **Split** and **Unified** views with line-level and inline word-level red/green highlights, one-click **Apply Fix to Editor**, **Copy Fix**, and **Re-test**.
- **Automated Test Case Results**:
  - Real sandboxed test execution for **Python** (`python` subprocess harness) and **JavaScript / TypeScript** (`node:vm` isolated context + Node native TS type stripping).
  - Side-by-side **Original vs Fixed** pass-rate comparison bar.
  - Add, inspect, and delete custom JSON test cases and re-run instantly.
  - Languages without a local compiler installed (Java, C++, Go, SQL) run honestly labeled static verification checks.

## Project Structure

```text
fixit-ai/
├── server/
│   ├── index.mjs                  # Express API server (static serve + endpoints)
│   ├── data/examples.mjs          # Curated multi-language buggy examples & test suites
│   ├── analyzers/staticAnalyzer.mjs # Python AST, Node VM parser & multi-language rules
│   └── services/
│       ├── aiService.mjs          # @google/genai (Gemini 4 Interactions API) + local engine
│       └── testRunner.mjs         # Sandboxed live Python/JS/TS test runner
├── src/
│   ├── App.tsx                    # Main resizable split workbench
│   ├── components/
│   │   ├── CodeEditorPanel.tsx    # CodeMirror 6 + optional Error/Expected fields
│   │   ├── DiffViewer.tsx         # Split/Unified word-level diff viewer
│   │   ├── TestResultsPanel.tsx   # Before/After test results + custom test builder
│   │   ├── StaticAnalysisPanel.tsx # Health score ring + clickable issue cards
│   │   ├── FixerPanel.tsx         # FIXER analysis report + chat assistant
│   │   └── SettingsModal.tsx      # Optional Gemini API key & model settings
│   ├── lib/
│   │   ├── api.ts                 # Typed frontend API client
│   │   └── diff.ts                # Line + inline word diff engine
│   └── types.ts
├── package.json
├── vite.config.ts
└── tsconfig.json
```

## Quick Start

```bash
cd fixit-ai
npm install
npm run dev
```

- Frontend dev server: `http://localhost:5173`
- Backend API server: `http://localhost:3001`

### Production Build

```bash
npm run build
npm start
```

### Optional: Enable Live Gemini 4 AI

Copy `.env.example` to `.env` and add your Gemini API key:

```env
GEMINI_API_KEY=your_key_here
GEMINI_MODEL=gemini-4-hydrogen
```

Or click the **FIXER Local** button in the top-right header bar to enter your key directly in the Settings modal.
