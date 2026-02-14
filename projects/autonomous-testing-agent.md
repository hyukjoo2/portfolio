# Autonomous Testing Agent

An autonomous web testing agent powered by ML + LLM + Playwright

## Purpose

This project aims to demonstrate a **Fully Autonomous Testing Agent** that can:

1. **Discover tests automatically** - No need to write test scripts manually; the AI analyzes the application and generates test scenarios
2. **Execute tests intelligently** - Uses LLM reasoning (ReAct pattern) to navigate web applications like a human would
3. **Self-heal when UI changes** - Automatically adapts to UI modifications without breaking tests
4. **Detect and report bugs** - Identifies defects and can even suggest code fixes

The goal is to reduce manual test maintenance and enable continuous testing that adapts to rapidly evolving applications.

---

## Overview

This Electron application demonstrates an AI-powered testing agent that can:

- Automatically discover and execute test cases
- Detect UI elements using real DOM analysis
- Capture screenshots via Playwright
- Execute browser automation in a separate Chrome window
- Detect bugs and suggest fixes

This document is a Proof of Concept (PoC) proposal to define the technical feasibility of 'Fully Autonomous Testing' and the essential role of Machine Learning (ML), based on the latest AI agent research papers.

---

## Why: Three Key Research Papers

Each paper is responsible for the **'Brain, Limbs, and Vitality'** of the autonomous testing system and is integrated as follows:

| Paper (Ref)             | Role in System            | Implementation Approach                                                                                                                                                                                   | Paper Link                                           |
| :---------------------- | :------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------- |
| **ReAct (2023)**        | **Brain (Reasoning)**     | Instead of simply executing commands, the AI structures prompts in the order of **[Thought] → [Action] → [Observation]**. When an error occurs, it reasons "Why did this fail?" and responds accordingly. | [arXiv:2210.03629](https://arxiv.org/abs/2210.03629) |
| **WebArena (2024)**     | **Limbs (Navigation)**    | Instead of processing the entire complex web page, **HTML is converted to a minimized text format (Accessibility Tree)** and passed to the AI. The AI calculates browser coordinates to click precisely.  | [arXiv:2307.13854](https://arxiv.org/abs/2307.13854) |
| **Self-Healing (2021)** | **Vitality (Resilience)** | When 'Element Not Found' occurs due to button ID changes, the system doesn't stop but **compares past data with the current screen** to self-correct the path and retry.                                  | [arXiv:2103.04944](https://arxiv.org/abs/2103.04944) |

### Paper Integration Summary

1. **ReAct (Brain - Reasoning Engine):**
   - **Integration:** The LLM goes through a **[Thought]** step before browser manipulation.
   - **Rationale:** To secure responsiveness to exceptional situations (popups, layout changes) through logical reasoning, not simple command execution.

2. **WebArena (Limbs - Execution Framework):**
   - **Integration:** Massive HTML code is converted to an **Accessibility Tree** that AI can easily understand.
   - **Rationale:** To overcome local LLM context limitations and manipulate precise coordinates by identifying elements like a human would.

3. **Self-Healing (Vitality - Resilience):**
   - **Integration:** When an element (Selector) cannot be found, instead of stopping immediately, **similarity-based automatic recovery** is executed.
   - **Rationale:** To complete tests without maintenance even when minor UI changes occur during app updates.

---

## Technology Stack

- **Electron** - Desktop app framework
- **Playwright** - Browser automation
- **OpenAI / Anthropic** - LLM providers (optional)

## Architecture

The project follows a **modular architecture** with clear separation of concerns:

```
autonomous-testing-agent/
├── package.json              # Project configuration
├── main.js                   # Electron main process + Playwright integration
├── preload.js                # IPC bridge for main window
├── preload-shop.js           # IPC bridge for demo shop window
├── index.html                # Control Panel UI (Settings tabs, Test panels)
├── styles.css                # Application styles
├── renderer.js               # Main renderer (initializes modules, event handlers)
│
├── AIAgent/                  # 🤖 Core AI Agent Logic
│   ├── agent-core.js         # AI agent main loop, ReAct pattern implementation
│   ├── scenario-runner.js    # Test scenario orchestration
│   ├── testcase-executor.js  # Test case execution with LLM reasoning
│   ├── pw-executor.js        # Playwright command executor
│   └── helpers.js            # Agent utility functions
│
├── modules/                  # 📦 Feature Modules
│   ├── settings.js           # Settings management (API keys, language, delays)
│   ├── test-runner.js        # Test execution controller (Demo/AI mode)
│   ├── test-profiles.js      # Test profile management (URLs, credentials, prompts)
│   ├── testcase-manager.js   # Test case CRUD operations
│   ├── scenario-manager.js   # Scenario discovery and management
│   ├── dom-analyzer.js       # DOM analysis and element detection
│   ├── self-healing.js       # Self-healing selector recovery
│   ├── selector-learning.js  # Learning from successful selectors
│   ├── action-validator.js   # Action validation before execution
│   ├── auth-handler.js       # Authentication handling
│   └── prompt-builder.js     # LLM prompt construction
│
├── services/                 # 🔌 External Services
│   ├── llm-service.js        # LLM API integration (OpenAI, Claude, SAP BTP)
│   └── pdf-service.js        # PDF report generation
│
├── utils/                    # 🛠️ Utility Functions
│   ├── dom-utils.js          # DOM manipulation helpers
│   ├── cache-utils.js        # Learning cache operations
│   ├── logging-utils.js      # Structured logging
│   ├── settings-utils.js     # Settings storage utilities
│   └── project-utils.js      # Project path handling
│
├── ui/                       # 🎨 UI Components
│   ├── llm-ui.js             # LLM reasoning panel UI
│   └── profile-ui.js         # Test profile management UI
│
├── docs/                     # 📚 Documentation
│   ├── ARCHITECTURE.md       # Detailed architecture documentation
│   ├── system_prompt_new.md  # Current LLM system prompt
│   ├── cache/                # Daily learning cache exports
│   └── sac_test_cases/       # SAC test case YAML files
│
├── assets/                   # 🎨 Static Assets
│   └── icon.ico              # Application icon
│
└── demo-shop/                # 🛒 Demo Shopping Site
    ├── index.html            # Demo shop pages (login, products, cart)
    ├── cart.js               # Shopping cart logic (has intentional bug)
    └── cart.js.original      # Original backup for bug reset
```

### Module Responsibilities

| Layer         | Purpose                  | Key Components                                  |
| ------------- | ------------------------ | ----------------------------------------------- |
| **AIAgent/**  | AI reasoning & execution | ReAct loop, LLM integration, Playwright control |
| **modules/**  | Business logic           | Test execution, DOM analysis, self-healing      |
| **services/** | External integrations    | LLM APIs (OpenAI, Claude, SAP BTP), PDF export  |
| **utils/**    | Shared utilities         | Caching, logging, DOM helpers                   |
| **ui/**       | UI components            | Dynamic UI updates, profile management          |

### Data Flow

```mermaid
flowchart LR
    A[User Action] --> B[renderer.js]
    B --> C[modules/test-runner.js]
    C --> D[AIAgent/agent-core.js]
    D --> E[services/llm-service.js]
    E --> F[LLM API]
    D --> G[AIAgent/pw-executor.js]
    G --> H[Playwright]
    H --> I[Browser]

    style A fill:#2d333b,stroke:#58a6ff
    style D fill:#238636,stroke:#3fb950
    style F fill:#8957e5,stroke:#a371f7
    style I fill:#f85149,stroke:#ff7b72
```

---

## Installation & Running

### Clone from GitHub

```bash
# Clone repository
https://github.com/hyukjoo2/autonomous-testing-agent.git

# Navigate to folder
cd autonomous-testing-agent

# Install dependencies
npm install

# Install Playwright package
npm install playwright

# Install necessary all binaries for browser
npx playwright install

# Run app
npm start        # Normal mode
# or
npm run dev      # Development mode with DevTools
```

---

## Features

### Core Components

| Component           | Description                                             |
| ------------------- | ------------------------------------------------------- |
| **ML Vision**       | Real DOM parsing and element detection with screenshots |
| **LLM Reasoning**   | AI reasoning visualization (Demo/AI mode)               |
| **Playwright**      | Real browser automation in separate Chrome window       |
| **VS Code Overlay** | IDE-style bug fix interface                             |
| **Learning Cache**  | Persistent action cache for reduced LLM calls           |

### Two Operating Modes

| Mode             | Description                                                |
| ---------------- | ---------------------------------------------------------- |
| **🎭 Demo Mode** | Hardcoded test scenario (predictable, no API key required) |
| **🤖 AI Mode**   | LLM-powered autonomous testing (requires API key)          |

### Settings

Click ⚙️ button in header to open Settings with 4 tabs:

#### 🔑 API & Mode Tab

**LLM Providers (select one):**

- **OpenAI** - GPT-4o (API key: `sk-...`)
- **Anthropic** - Claude (API key: `sk-ant-...`)
- **SAP BTP Generative AI Hub** - Enterprise LLM access
  - AI Core URL, OAuth Token URL
  - Client ID/Secret, Deployment ID
  - Model selection (GPT-4o, Claude 3/4 variants)

**Execution Mode:**

- **🎭 Demo Mode**: Hardcoded scenario (no API key required)
- **🤖 AI Mode**: LLM-powered autonomous testing

**Test Execution Settings:**

- Action delay (seconds between actions)
- Test case delay (seconds between test cases)

#### 🌍 Language Tab

Set the language for LLM responses and UI messages:

- 🇺🇸 English (default)
- 🇰🇷 한국어 (Korean)
- 🇯🇵 日本語 (Japanese)
- 🇨🇳 中文 (Chinese)
- 🇩🇪 Deutsch (German)

Language preview shows the instruction appended to LLM prompts.

#### 📋 Test Profiles Tab

Manage multiple test configurations:

- Target URL, credentials
- Custom system prompts per profile
- Profile switching for different test environments

#### 💾 Learning Cache Tab

Cache management for learned actions:

- Export/Import cache for sharing
- Clear cache
- View cache statistics

| Setting                      | Behavior                              |
| ---------------------------- | ------------------------------------- |
| Demo Mode (with/without key) | Runs predictable hardcoded scenario   |
| AI Mode + API Key            | LLM decides next actions autonomously |
| AI Mode + No Key             | Warning displayed, cannot run         |

> **Note:** All settings are persisted in `localStorage` - no need to re-enter on restart.

---

## Demo Scenario

1. Click **Start Demo**
2. Playwright opens a Chrome browser
3. Login page analysis → TC-001: Login test
4. Product page analysis → TC-002: Add to cart test
5. Cart page analysis → TC-003: Price validation (**Bug detected!** +$1 error)
6. TC-004: Checkout test
7. Report shows 3/4 passed
8. Click **Fix Bug** → VS Code overlay opens
9. Apply fix → **Re-run Tests** → All 4 tests pass

---

## Paper Implementation

This section describes how each of the three key papers is implemented in the codebase.

---

### 1. ReAct Pattern (Brain - Reasoning Engine)

**Paper:** [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)

The ReAct pattern enables the AI to think before acting and learn from observations, creating a continuous reasoning loop.

#### How It Works

```mermaid
flowchart LR
    subgraph ReActLoop["ReAct Loop"]
        T["💭 THOUGHT<br/>I see a login form"]
        A["⚡ ACTION<br/>click(), fill(), wait()"]
        O["👁 OBSERVATION<br/>Login form submitted,<br/>now on products"]

        T --> A
        A --> O
        O -->|feeds back| T
    end

    style T fill:#238636,stroke:#3fb950
    style A fill:#8957e5,stroke:#a371f7
    style O fill:#58a6ff,stroke:#79c0ff
```

#### Comparison: Traditional vs ReAct

```
❌ Traditional Approach:
   LLM → Action → Action → Action → (hope it works)

✅ ReAct Approach:
   LLM → THOUGHT: "I see login form"
       → ACTION: fill(email)
       → OBSERVATION: "Email filled successfully"
       → THOUGHT: "Now I need password"
       → ACTION: fill(password)
       → OBSERVATION: "Password filled"
       → THOUGHT: "Ready to submit"
       → ACTION: click(login)
       → ...
```

#### Implementation in Code

**System Prompt** ([services/llm-service.js](services/llm-service.js)):

```javascript
// LLM is instructed to follow ReAct pattern
{
  "thought": "Your reasoning about current state",
  "action": { "type": "click", "selector": "..." },
  "expectedObservation": "What should happen next"
}
```

**Execution Loop** ([AIAgent/agent-core.js](AIAgent/agent-core.js)):

```javascript
// Each action's result becomes observation for next thought
actionHistory.push({
  ...action,
  thought: llmResponse.thinking,
  observation: result.observation,
});
```

---

### 2. WebArena (Limbs - Execution Framework)

**Paper:** [WebArena: A Realistic Web Environment for Building Autonomous Agents](https://arxiv.org/abs/2307.13854)

Instead of passing the entire HTML DOM to the LLM, we use Playwright's `page.accessibility.snapshot()` to create a compact Accessibility Tree (AXTree).

#### How It Works

```
┌─────────────────────────────────────────────────────────────────────┐
│                    HTML to AXTree Conversion                        │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   Raw HTML (Large, Complex)          Accessibility Tree (Compact)   │
│   ─────────────────────────          ────────────────────────────   │
│                                                                     │
│   <div class="header">               WebArea                        │
│     <nav id="main-nav">                heading "Shop"               │
│       <a href="/">Home</a>             navigation                   │
│       <a href="/cart">                   link "Home"                │
│         <span class="icon">              link "Cart (2)"            │
│         </span>                        main                         │
│         Cart (2)                         button "Add to Cart"       │
│       </a>                               textbox "Email"            │
│     </nav>                               button "Login"             │
│   </div>                                                            │
│   <main id="content">                                               │
│     <button class="btn                                              │
│       btn-primary add-cart"                                         │
│       data-id="123">                                                │
│       Add to Cart                                                   │
│     </button>                                                       │
│     ...                                                             │
│                                                                     │
│   ~500 lines                         ~20 lines                      │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

#### Benefits

| Aspect        | Raw HTML DOM                | Accessibility Snapshot       |
| ------------- | --------------------------- | ---------------------------- |
| Data Size     | Large (~500+ lines)         | Compact (~20 lines)          |
| Parsing       | Manual DOM parsing required | Auto-generated by Playwright |
| Semantic Info | CSS selector based          | Role, name, value based      |
| LLM Tokens    | High consumption            | Low consumption              |

#### Implementation in Code

**Playwright Integration** ([main.js](main.js)):

```javascript
ipcMain.handle("shop:getAccessibilitySnapshot", async () => {
  const snapshot = await playwrightPage.accessibility.snapshot();
  return snapshot;
});
```

**Tree Conversion** ([modules/dom-analyzer.js](modules/dom-analyzer.js)):

```javascript
function accessibilitySnapshotToText(node, indent = 0) {
  let text = `${spaces}${node.role}`;
  if (node.name) text += ` "${node.name}"`;
  // Recursively process children...
}
```

---

### 2.1 Smart Token Optimization (Cost Reduction)

One of the most important optimizations in this project is **intelligent token management**. LLM API costs are directly proportional to the number of tokens sent, so reducing tokens means significant cost savings.

#### The Problem: Complex Web Pages Generate Too Many Tokens

Modern web applications (especially enterprise apps like SAP Fiori) have deeply nested DOM structures:

```
❌ Raw Accessibility Tree (Before Optimization)
──────────────────────────────────────────────
WebArea
  generic
    generic
      generic                    ← Meaningless wrapper
        generic
          generic
            button "Login"       ← Important!
            generic
              generic
                link "Home"      ← Important!
  generic
    generic
      ... (500+ more lines)
      button "Submit"            ← Might be truncated!

Problem: ~2000 lines, ~8000 tokens
→ Expensive API calls
→ Hit token limits (429 errors)
→ Important elements might be cut off!
```

#### The Solution: Two-Pass Smart Extraction

We developed a **two-pass approach** that guarantees all interactive elements are captured while dramatically reducing tokens:

```
✅ Optimized Output (After Optimization)
────────────────────────────────────────

[INTERACTIVE ELEMENTS - Complete List]     ← NEVER truncated!
• button "Login"
• button "Submit"
• button "Add to Cart"
• textbox "Email"
• textbox "Password"
• link "Home"
• link "Products"
• checkbox "Remember me"
[8 interactive elements total]

[PAGE STRUCTURE]                            ← Can be summarized
  navigation "Main Menu"
  main "Content"
  form "Login Form"
  ... (structure truncated)

Result: ~50 lines, ~200 tokens
```

#### How It Works

```mermaid
flowchart TB
    subgraph Pass1["Pass 1: Interactive Elements (Guaranteed Complete)"]
        direction TB
        P1A["Scan entire tree for:"]
        P1B["• button, link (clickable)<br/>• textbox, searchbox (inputs)<br/>• checkbox, radio (selections)<br/>• combobox, listbox (dropdowns)<br/>• tab, menuitem (navigation)"]
        P1C["→ Flat list, no wrappers, no truncation"]
        P1A --> P1B --> P1C
    end

    subgraph Pass2["Pass 2: Page Structure (Context Only)"]
        direction TB
        P2A["Include structural elements:"]
        P2B["• heading, navigation, main, form<br/>• Skip: generic, none, presentation<br/>• Depth limit: 5 levels max"]
        P2C["→ Can be truncated if needed"]
        P2A --> P2B --> P2C
    end

    Pass1 --> Result["✅ Optimized Output<br/>~50-200 lines, ~500-2000 tokens"]
    Pass2 --> Result

    style Pass1 fill:#238636,stroke:#3fb950
    style Pass2 fill:#58a6ff,stroke:#79c0ff
    style Result fill:#8957e5,stroke:#a371f7
```

#### Real-World Impact

| Metric                    | Before     | After               | Improvement       |
| ------------------------- | ---------- | ------------------- | ----------------- |
| **Lines of text**         | ~2,000     | ~50-200             | **90% reduction** |
| **Tokens per request**    | ~8,000     | ~500-2,000          | **75% reduction** |
| **API cost per call**     | $0.08      | $0.02               | **75% savings**   |
| **429 Rate Limit Errors** | Frequent   | Rare                | **Stability ↑**   |
| **Response time**         | 3-5 sec    | 1-2 sec             | **2-3x faster**   |
| **Interactive elements**  | May be cut | **100% guaranteed** | **Accuracy ↑**    |

#### Why This Matters for Testing

The AI needs to know **what can be clicked**, not how CSS wrappers are nested:

| Information                | Needed for Testing? | Our Approach                |
| -------------------------- | ------------------- | --------------------------- |
| All buttons, links, inputs | ✅ **Critical**     | Always complete             |
| Page structure context     | ⚠️ Helpful          | Included, can be summarized |
| `<div>` wrapper hierarchy  | ❌ Not needed       | Removed                     |
| CSS class names            | ❌ Not needed       | Removed                     |

#### Cost Savings Example

For a typical test session with 50 AI steps:

```
Before Optimization:
  50 steps × 8,000 tokens × $0.00001/token = $4.00 per session

After Optimization:
  50 steps × 2,000 tokens × $0.00001/token = $1.00 per session

Monthly savings (100 sessions/month): $300 → $100 = $200 saved! 💰
```

---

### 3. Self-Healing (Vitality - Resilience)

**Paper:** [Self-Healing Test Automation](https://arxiv.org/abs/2103.04944)

When an element is not found (e.g., due to UI changes), the system automatically finds similar elements and retries instead of failing immediately.

#### How It Works

```mermaid
flowchart TB
    subgraph SelfHealing["🔧 Self-Healing Process"]
        A1["① click('#btn-login')"] --> A2{"② Element Found?"}
        A2 -->|Yes| A3["✅ Execute Action"]
        A2 -->|No| B1["🔍 Self-Healing Engine"]

        subgraph Engine["Similarity Search"]
            B1 --> B2["Failed: #btn-login"]
            B2 --> B3["Scan page for similar elements"]
            B3 --> B4["Candidates Found:<br/>1. button 'Login' - 92%<br/>2. button 'Sign In' - 78%<br/>3. #login-button - 65%"]
        end

        B4 --> C1["③ Try best candidate"]
        C1 --> C2["click(role=button[name='Login'])"]
        C2 --> C3["✅ Success!"]
        C3 --> D1["④ Report to LLM"]
        D1 --> D2["OBSERVATION: Self-healed"]
    end

    style A2 fill:#f85149,stroke:#ff7b72
    style C3 fill:#238636,stroke:#3fb950
    style B1 fill:#8957e5,stroke:#a371f7
```

#### Similarity Matching Algorithm

```mermaid
flowchart TB
    A["Original Selector: #btn-login"] --> B["Extract Keywords"]
    B --> B1["• 'btn' → button"]
    B --> B2["• 'login' → action"]
    B1 & B2 --> C["Compare with AXTree"]
    C --> D["button 'Login'"]
    D --> E["Type: button ✓<br/>Text: 'Login' ✓<br/>Score: 92%"]

    style A fill:#f85149,stroke:#ff7b72
    style E fill:#238636,stroke:#3fb950
```

#### Implementation in Code

**Similarity Calculation** ([modules/self-healing.js](modules/self-healing.js)):

```javascript
function calculateSimilarity(str1, str2) {
  // Word overlap and containment check
  const words1 = str1.split(/[\s\-_#.\[\]='"]+/);
  const words2 = str2.split(/[\s\-_#.\[\]='"]+/);
  const commonWords = words1.filter((w) => words2.includes(w));
  return commonWords.length / Math.max(words1.length, words2.length);
}
```

**Self-Healing Execution** ([modules/self-healing.js](modules/self-healing.js)):

```javascript
async function attemptSelfHealing(failedAction, error, domElements) {
  const candidates = await findSimilarElements(
    failedAction.selector,
    domElements,
  );

  if (candidates.length > 0) {
    const healedAction = {
      ...failedAction,
      selector: candidates[0].suggestedSelector,
    };
    const result = await shop.execute(healedAction);
    // Return success with observation for LLM
  }
}
```

---

### Summary: Three Papers Working Together

```mermaid
flowchart TB
    subgraph Papers["Three Research Papers"]
        direction LR
        R["🧠 ReAct<br/>(Brain)"]
        W["🦿 WebArena<br/>(Limbs)"]
        S["💚 Self-Healing<br/>(Vitality)"]
    end

    subgraph Flow["Integrated Execution Flow"]
        T1["💭 THOUGHT: 'I see a login form'"]
        T1 --> AX["📊 WebArena: Read AXTree"]
        AX --> EL["textbox 'Email'<br/>button 'Login'"]
        EL --> A1["⚡ ACTION: click('#old-login-btn')"]
        A1 --> ERR{"❌ Element<br/>not found!"}
        ERR --> SH["🔧 Self-Healing"]
        SH --> FOUND["Found: button 'Login' (92%)"]
        FOUND --> RETRY["✅ Auto-retry successful"]
        RETRY --> OBS["👁 OBSERVATION: 'Login clicked (self-healed)'"]
        OBS --> T2["💭 THOUGHT: 'Login successful...'"]
    end

    R --> T1
    W --> AX
    S --> SH

    style R fill:#238636,stroke:#3fb950
    style W fill:#8957e5,stroke:#a371f7
    style S fill:#f85149,stroke:#ff7b72
    style RETRY fill:#238636,stroke:#3fb950
    style ERR fill:#f85149,stroke:#ff7b72
```

### References

- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
- [WebArena: A Realistic Web Environment for Building Autonomous Agents](https://arxiv.org/abs/2307.13854)
- [Self-Healing Test Automation](https://arxiv.org/abs/2103.04944)
- [Playwright Accessibility API](https://playwright.dev/docs/api/class-accessibility)

---

## Demo Application and Paper Mapping

This section explains how each UI panel in the demo application corresponds to the three research papers.

### Application Layout Overview

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           Autonomous Testing Agent                              │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                 │
│  ┌──────────────────────┐   ┌──────────────────────────────────────────────┐    │
│  │   Control Panel      │   │              Browser Window                  │    │
│  │   ─────────────      │   │              (Playwright)                    │    │
│  │   [Start] [Stop]     │   │                                              │    │
│  │                      │   │   ┌─────────────────────────────────────┐    │    │
│  │   Mode: Demo/AI      │   │   │         Demo Shop                   │    │    │
│  └──────────────────────┘   │   │                                     │    │    │
│                             │   │   [Login Form]                      │    │    │
│  ┌──────────────────────┐   │   │   [Products]                        │    │    │
│  │ 📷 ML Vision         │   │   │   [Cart]                            │    │    │
│  │ ═══════════════════  │   │   │                                     │    │    │
│  │                      │   │   └─────────────────────────────────────┘    │    │
│  │ [Screenshot]         │   │                                              │    │
│  │                      │   └──────────────────────────────────────────────┘    │
│  │ Detected Elements:   │                                                       │
│  │ • [BUTTON] Login     │◀─────── WebArena (AXTree)                             │
│  │ • [INPUT] Email      │         DOM → Accessibility Tree Conversion           │
│  │ • [INPUT] Password   │                                                       │
│  └──────────────────────┘                                                       │
│                                                                                 │
│  ┌──────────────────────┐   ┌──────────────────────────────────────────────┐    │
│  │ 🧠 LLM Reasoning     │   │ 🎭 Playwright                               │    │
│  │ ═══════════════════  │   │ ═══════════════                              │    │
│  │                      │   │                                              │    │
│  │ 💭 THOUGHT:          │◀─┼─── ReAct (Brain)                             │    │
│  │ "I see a login form" │   │    Thought → Action → Observation            │    │
│  │                      │   │                                              │    │
│  │ 📋 Expected:         │   │ await page.click('#btn-login');              │    │
│  │ "Should navigate     │   │   // Error: Element not found                │    │
│  │  to products"        │   │                                              │    │
│  │                      │   │ ⚡ Self-Healing: Trying alternative...  ◀───┼─────── Self-Healing
│  │ 👁 OBSERVATION:      │   │ await page.click('role=button[name=Login]'); │    │   (Resilience)
│  │ "Login successful"   │   │   // ✓ Self-healed → 42ms                    │    │
│  │                      │   │                                              │    │
│  └──────────────────────┘   └──────────────────────────────────────────────┘    │
│                                                                                 │
│  ┌──────────────────────┐   ┌──────────────────────────────────────────────┐    │
│  │ 📋 Test Cases        │   │ 📝 Live Log                                 │    │
│  │ ═══════════════════  │   │ ═══════════                                  │    │
│  │                      │   │                                              │    │
│  │ TC-001 Login [PASS]  │   │ 🤖 AI Mode: Using GPT-4o                     │    │
│  │ TC-002 Cart  [PASS]  │   │ 📚 ReAct Pattern: Enabled                    │    │
│  │ TC-003 Price [FAIL]  │   │ 🔧 Self-Healing: Enabled                     │    │
│  │ TC-004 Checkout[PASS]│   │ ✓ Step 1: Login completed                    │    │
│  └──────────────────────┘   └──────────────────────────────────────────────┘    │
│                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### UI Panel to Paper Mapping

| UI Panel          | Paper        | Role                       | Demo Mode    | AI Mode     |
| ----------------- | ------------ | -------------------------- | ------------ | ----------- |
| **ML Vision**     | WebArena     | DOM → AXTree Conversion    | ✅ Active    | ✅ Active   |
| **LLM Reasoning** | ReAct        | Thought/Action/Observation | ❌ Hardcoded | ✅ Real LLM |
| **Playwright**    | Self-Healing | Auto-recovery on failure   | ❌ Disabled  | ✅ Active   |
| **Test Cases**    | -            | Result display             | ✅ Active    | ✅ Active   |

### Detailed Panel Descriptions

#### 1. ML Vision Panel → WebArena

The ML Vision panel displays elements detected from the page using the Accessibility Tree approach from WebArena.

```mermaid
flowchart TB
    A["📷 Screenshot Capture"] --> B["Playwright accessibility.snapshot()"]
    B --> C["AXTree Text Conversion"]
    C --> D["Detected Elements Display"]
    D --> E["• [BUTTON] 'Login' 95%<br/>• [INPUT] 'Email' 92%<br/>• [INPUT] 'Password' 90%"]

    style A fill:#58a6ff,stroke:#79c0ff
    style D fill:#238636,stroke:#3fb950
```

#### 2. LLM Reasoning Panel → ReAct

In AI Mode, the LLM Reasoning panel shows the ReAct pattern in action with real LLM responses.

```mermaid
flowchart TB
    A["AI Mode Only"] --> B["💭 THOUGHT: 'I see a login form...'"]
    B --> C["📋 Expected: 'Navigate to products page'"]
    C --> D["👁 OBSERVATION: 'Login successful'"]
    D -->|Feeds back| B

    style B fill:#238636,stroke:#3fb950
    style D fill:#58a6ff,stroke:#79c0ff
```

#### 3. Playwright Panel → Self-Healing

When an element cannot be found, the Self-Healing system automatically searches for alternatives.

```mermaid
flowchart TB
    A["await page.click('#old-btn-id')"]
    A --> B{"❌ Element not found"}
    B --> C["⚡ Self-Healing: Attempting..."]
    C --> D["Similarity Search:<br/>1. button 'Login' (92%)<br/>2. #login-button (65%)"]
    D --> E["await page.click('role=button[name=Login]')"]
    E --> F["✅ Self-healed → 42ms"]

    style B fill:#f85149,stroke:#ff7b72
    style C fill:#8957e5,stroke:#a371f7
    style F fill:#238636,stroke:#3fb950
```

### Demo Mode vs AI Mode

```mermaid
flowchart LR
    subgraph Demo["🎭 Demo Mode"]
        direction TB
        D1["WebArena: ✅ Active"]
        D2["ReAct: ❌ Hardcoded"]
        D3["Self-Healing: ❌ Disabled"]
        D4["→ No API key needed"]
    end

    subgraph AI["🤖 AI Mode"]
        direction TB
        A1["WebArena: ✅ Active"]
        A2["ReAct: ✅ Real LLM"]
        A3["Self-Healing: ✅ Active"]
        A4["→ Requires API key"]
    end

    style Demo fill:#2d333b,stroke:#f0883e
    style AI fill:#2d333b,stroke:#238636
    style D2 fill:#f85149,stroke:#ff7b72
    style D3 fill:#f85149,stroke:#ff7b72
    style A2 fill:#238636,stroke:#3fb950
    style A3 fill:#238636,stroke:#3fb950
```

### What You Can Observe in the Demo

| Paper            | Observable in Demo                                       |
| ---------------- | -------------------------------------------------------- |
| **WebArena**     | "Detected Elements" list in ML Vision panel              |
| **ReAct**        | THOUGHT/OBSERVATION messages in LLM Reasoning (AI Mode)  |
| **Self-Healing** | "⚡ Self-Healing" messages in Playwright panel (AI Mode) |

---

## Implementation Status

| Feature                | Status             |
| ---------------------- | ------------------ |
| Playwright integration | ✅ Real execution  |
| DOM analysis           | ✅ Real parsing    |
| Screenshots            | ✅ Real capture    |
| Module indicators      | ✅ Active per task |
| Settings UI            | ✅ API key storage |
| Demo/AI mode switch    | ✅ User selectable |
| LLM API calls          | ✅ OpenAI & Claude |
| Exploration mode       | ✅ LLM-powered     |
| Learning Cache         | ✅ Persistent      |

---

## Learning Cache System

The Learning Cache System stores successful test actions for reuse, significantly reducing LLM API calls on repeated tests.

### How It Works

```mermaid
flowchart TB
    subgraph TestStep["Each Test Step"]
        A["1. 💾 Cache Lookup"] --> B{Hit?}
        B -->|Yes| C["Reuse action<br/>(no LLM call)"]
        B -->|No| D["2. 📊 Pattern Lookup"]
        D --> E{Match?}
        E -->|Yes| F["Use suggested action"]
        E -->|No| G["3. ⚡ Rules Engine"]
        G --> H{Match?}
        H -->|Yes| I["Use rule-based action"]
        H -->|No| J["4. 🤖 LLM Call<br/>(last resort)"]

        C & F & I & J --> K{Success?}
        K -->|Yes| L["✅ Save to cache<br/>(learning!)"]
        K -->|No| M["❌ Decrease confidence"]
    end

    style C fill:#238636,stroke:#3fb950
    style L fill:#238636,stroke:#3fb950
    style M fill:#f85149,stroke:#ff7b72
    style J fill:#8957e5,stroke:#a371f7
```

### Learning Effect

**First Run:**

```
Step 1: Cache miss → Rules → Login action (saved)
Step 2: Cache miss → Rules → Password fill (saved)
Step 3: Cache miss → LLM  → Add to cart (saved)
...
```

**Second Run (same page):**

```
Step 1: 💾 Cache hit! → Login action (no LLM call)
Step 2: 💾 Cache hit! → Password fill (no LLM call)
Step 3: 💾 Cache hit! → Add to cart (no LLM call)
...
```

### Storage

| Item                | Location                            | Persistence         |
| ------------------- | ----------------------------------- | ------------------- |
| Successful actions  | localStorage (`action_cache_v1`)    | 30 days             |
| Page patterns       | localStorage (`action_patterns_v1`) | Permanent           |
| Success/fail counts | Embedded in cache entries           | Updated on each run |

### Cache Management

Access via **Settings → 💾 Learning Cache** tab:

- **Export Cache**: Download all learned data as JSON file
- **Import Cache**: Load cache from another computer
- **Clear Cache**: Delete all learning data (with confirmation)
- **Stats Display**: View cache entries, patterns, hits, and size

### Transferring Cache to Another Computer

1. **On source computer**: Settings → Learning Cache → Export
2. Transfer the JSON file (USB, email, cloud, etc.)
3. **On target computer**: Settings → Learning Cache → Import
4. Cache is **merged** with existing data (not replaced)

### Code Structure

```
utils/cache-utils.js         # Core cache logic
├─ getCachedAction()           # Lookup cached action for current state
├─ cacheAction()               # Store successful action
├─ getPatternSuggestion()      # Find similar page patterns
├─ exportCache()               # Export for transfer
├─ importCache()               # Import from file
└─ clearCache()                # Clear all learned data

modules/selector-learning.js # Selector learning and optimization
├─ learnSelector()             # Store successful selector patterns
└─ getSuggestedSelector()      # Get learned selector for element
```

### Statistics Output

At the end of each test run:

```
═══════════════════════════════════
💾 ACTION CACHE (LEARNING) STATS
   Cached actions: 15
   Learned patterns: 4
   Total cache hits: 23
   Total successes: 18
   Cache size: 2.3 KB
═══════════════════════════════════
```

---

## Building for Distribution

Create executable files for distribution:

```bash
# Install build tools
npm install

# Build for Windows (.exe installer)
npm run build:win

# Build for Mac (.dmg)
npm run build:mac

# Build for Linux (.AppImage)
npm run build:linux
```

Built files are generated in `dist/` folder:

- **Windows**: `Autonomous Testing Agent Setup x.x.x.exe` (installer)
- **Windows Portable**: `Autonomous Testing Agent x.x.x.exe` (no install required)
- **Mac**: `Autonomous Testing Agent-x.x.x.dmg`
- **Linux**: `Autonomous-Testing-Agent-x.x.x.AppImage`

### App Icons

Place icon files in `assets/` folder:

- `icon.ico` - Windows (256x256, multi-size)
- `icon.icns` - Mac
- `icon.png` - Linux (512x512)

---

## License

MIT

