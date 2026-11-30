# dom-primitive-engine

> **Browser-native, declarative, instruction-driven DOM extraction engine.**  
> Element in. Instruction pipeline runs. Clean JSON object out. Zero dependencies.

[![npm version](https://img.shields.io/npm/v/dom-primitive-engine.svg?style=flat-square)](https://www.npmjs.com/package/dom-primitive-engine)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

---

## 📦 NPM

```bash
npm install dom-primitive-engine
```

🔗 **[npmjs.com/package/dom-primitive-engine](https://www.npmjs.com/package/dom-primitive-engine)**

---

## 📖 Documentation

The full architectural story — why this exists, what each primitive does, and deep dives into every internal module — lives in the [`docs/`](./docs/) folder:

| Chapter | Folder | What you'll learn |
| :--- | :--- | :--- |
| Why | [docs/01-why/index.html](./docs/01-why/index.html) | The three failure modes of imperative DOM extraction |
| The Pipeline | [docs/02-pipeline/index.html](./docs/02-pipeline/index.html) | How instructions chain: root → previous → result |
| Find Primitives | [docs/03-find/index.html](./docs/03-find/index.html) | `closest` and `querySelectorAll` — navigation done declaratively |
| Read Primitives | [docs/04-read/index.html](./docs/04-read/index.html) | `readText`, `readValue`, `mapValues`, `mapNamedValues` |
| Table Readers | [docs/05-table-readers/index.html](./docs/05-table-readers/index.html) | High-level `readRow` and `readFooter` helpers |
| Architecture | [docs/06-architecture/index.html](./docs/06-architecture/index.html) | Full internal module map, data flow, and design decisions |

---

## 🎯 What This Package Does (and What It Doesn't)

**`dom-primitive-engine` is the Extraction Layer.**

It answers one question: *"Given this DOM element as a starting point, what structured data can I extract by following these declarative instructions?"*

It does **not**:
- Register event listeners (that's `dom-primitive-bindings`)
- Know which event fired or which user action triggered it
- Perform any application business logic or state mutations

```text
[ dom-primitive-controller resolves .ks-control element ]
                │
                │  matched element →
                ▼
┌──────────────────────────────────────────────────┐
│            dom-primitive-engine                  │  ← YOU ARE HERE
│                                                  │
│  runInstructions(element, instructions, data)    │
│                                                  │
│  Step 1: closest("tr")          → <tr>           │
│  Step 2: querySelectorAll("td") → [td, td, td]   │
│  Step 3: mapValues(columns)     → { id, name }   │
│                                                  │
│  Returns: { id: "1", name: "Hex Bolt", ... }     │
└──────────────────────────────────────────────────┘
                │
                │  plain JS object →
                ▼
       Application Logic (render, save, delete…)
```

---

## ⚡ Quick Start

### 1. Define the Pipeline (`instructions.json`)

```json
[
  {
    "narration":  "Find the row containing the clicked button.",
    "sourcePath": { "fileName": "root" },
    "func":       "closest",
    "arguments":  { "selector": "tr" }
  },
  {
    "narration":  "Collect all data cells from that row.",
    "sourcePath": { "fileName": "previous" },
    "func":       "querySelectorAll",
    "arguments":  { "selector": "td[data-field]" }
  },
  {
    "narration":  "Map cell text to column names.",
    "sourcePath": { "fileName": "previous" },
    "func":       "mapValues",
    "arguments":  { "read": "text" }
  }
]
```

### 2. Run It

```javascript
import { runInstructions } from "dom-primitive-engine";
import instructions        from "./instructions.json" with { type: "json" };

const clientData = { columns: ["id", "name", "category", "quantity"] };

const handleShow = (clickedElement) => {
  const rowData = runInstructions(clickedElement, instructions, clientData);
  // → { id: "1", name: "Hex Bolt", category: "Fasteners", quantity: "120" }
  console.log(rowData);
};
```

---

## 🧩 Available Primitives

All primitives follow the unified signature: `(input, args, clientData)`.

### Navigation — `find/`

| Primitive | Signature | Returns |
| :--- | :--- | :--- |
| `closest` | `(element, { selector })` | Nearest ancestor matching selector |
| `querySelectorAll` | `(element, { selector })` | Array of all matching descendants |

### Reading — `read/`

| Primitive | Signature | Returns |
| :--- | :--- | :--- |
| `readText` | `(element, { trim? })` | `.textContent`, optionally trimmed |
| `readValue` | `(element)` | Smart form value: checkbox→bool, radio→value, multi-select→array, else→`.value` |
| `mapValues` | `(elements[], { columns, read? }, clientData)` | `{ [column]: value }` mapped by index |
| `mapNamedValues` | `(elements[])` | `{ [name]: value }` mapped by control `name` attribute |

### High-Level Table Helpers — `tableReaders.js`

```javascript
import { readRow, readFooter } from "dom-primitive-engine";

// From any element inside a row:
const rowData = readRow(clickedElement, ["id", "name", "category", "quantity"]);

// From any element inside a tfoot:
const footerData = readFooter(clickedElement, ["name", "category", "quantity"]);
```

---

## 📐 Instruction Object Schema

Each step in an `instructions.json` array:

```json
{
  "narration":  "Human-readable description of this step (required, documents intent)",
  "sourcePath": { "fileName": "root | previous | clientData" },
  "func":       "closest | querySelectorAll | readText | readValue | mapValues | mapNamedValues",
  "arguments":  { }
}
```

| `sourcePath.fileName` | Meaning |
| :--- | :--- |
| `"root"` | The original starting element passed to `runInstructions` |
| `"previous"` | The output of the immediately preceding step |
| `"clientData"` | The `clientData` object passed to `runInstructions` |

---

## 🏗️ Internal Directory Structure

```
src/
├── index.js                    Entry point — re-exports from current version
└── v19/
    ├── index.js                Registers window.ks namespace + exports public API
    ├── runInstructions.js      Pipeline runner — chains steps sequentially
    ├── tableReaders.js         High-level readRow + readFooter helpers
    ├── find/
    │   ├── index.js            Public gateway
    │   ├── closest.js          closest(input, { selector })
    │   └── querySelectorAll.js querySelectorAll(input, { selector })
    ├── read/
    │   ├── index.js            Public gateway
    │   ├── readText.js         readText(input, { trim })
    │   ├── readValue.js        readValue(input)
    │   ├── mapValues.js        mapValues(elements, args, clientData)
    │   └── mapNamedValues.js   mapNamedValues(elements)
    ├── register/
    │   ├── index.js            Exposes window.ks.domPrimitiveEngine
    │   └── meta.js             { name, version }
    └── runInstruction/
        ├── index.js            Resolves source + calls primitive
        ├── getInput.js         Resolves sourcePath.fileName → actual value
        └── getArguments.js     Merges step arguments with clientData
```

---

## 🔗 Related Packages

| Package | Role | NPM |
| :--- | :--- | :--- |
| dom-primitive-bindings | Wiring Layer | [npmjs.com/package/dom-primitive-bindings](https://www.npmjs.com/package/dom-primitive-bindings) |
| dom-primitive-controller | Identification Layer | [npmjs.com/package/dom-primitive-controller](https://www.npmjs.com/package/dom-primitive-controller) |
| **dom-primitive-engine** ← *this* | Extraction Layer | [npmjs.com/package/dom-primitive-engine](https://www.npmjs.com/package/dom-primitive-engine) |

---

## 📄 License

MIT © KeshavSoft
