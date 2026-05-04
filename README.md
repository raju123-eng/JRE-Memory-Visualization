# ☕ JRE Memory Visualizer Pro

> An interactive, browser-based Java Runtime Environment (JRE) memory visualizer that simulates how the JVM manages **Metaspace**, **Call Stack**, and **Heap** in real-time — with 3D animations, step-by-step execution, and a built-in JVM Agent explainer.

![HTML](https://img.shields.io/badge/Built%20With-HTML%2FJS%2FCSS-blue?style=flat-square&logo=html5)
![No Dependencies](https://img.shields.io/badge/Dependencies-None-green?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-purple?style=flat-square)
![Single File](https://img.shields.io/badge/Single%20File-Zero%20Setup-orange?style=flat-square)

---

## 📸 Overview

JRE Memory Visualizer Pro is a **single HTML file** educational tool designed to help students and developers understand exactly what happens inside the JVM when Java code executes. No installation, no server, no build step — just open in a browser.

```
┌─────────────────────────────────────────────────────────────────┐
│  Header Toolbar  (Parse | Step | Run | Reset | Speed)           │
├─────────────────────┬───────────────────────┬───────────────────┤
│                     │  METASPACE            │                   │
│   CODE EDITOR       │  Static Variables     │   JVM AGENT       │
│                     │  Class Data           │   Explanation     │
│  Syntax Highlight   ├───────────┬───────────│   Panel           │
│  Line Numbers       │ CALL STACK│   HEAP    │                   │
│  Active Line Glow   │  LIFO     │  Objects  │   Step History    │
│                     │  Frames   │  Arrays   │                   │
├─────────────────────┴───────────┴───────────┴───────────────────┤
│  Console Output  (System.out.println, JVM logs, errors)         │
└─────────────────────────────────────────────────────────────────┘
```

---

## ✨ Features

### 🖊️ Code Editor
- **Syntax highlighting** — keywords, strings, numbers, class names, methods (all color-coded)
- **Line numbers** with active-line glow indicator
- **Undo / Redo** support
- **Auto-indent formatter** (Format button)
- **Copy / Paste** clipboard integration
- **Upload `.java` files** directly from disk
- **Fullscreen mode** toggle
- **Tab key support** (4-space indentation)

### ⚡ JVM Simulation Engine
- **Step-by-step execution** — advance one JVM event at a time
- **Auto-run** with configurable speed (Slow / Normal / Fast / Ultra)
- **Pause / Resume** during auto-run
- **Progress bar** showing execution percentage
- Simulates:
  - Class loading
  - Static field initialization
  - Stack frame push/pop
  - Object heap allocation (`new`)
  - Constructor calls
  - Method dispatch (instance & static)
  - Field assignment
  - `null` assignment & GC eligibility
  - Array creation & element writes
  - `System.out.println()` output
  - For loops, while loops, if-branches
  - Try/catch blocks
  - Runtime exceptions (`NullPointerException`, `ArrayIndexOutOfBoundsException`)

### 📦 Metaspace Panel
- Shows **class metadata**, **static variables**, **instance fields**, and **methods** for every loaded class
- **3D Class Loading Animation** — when the ClassLoader loads a class:
  - Dual **counter-rotating orbit rings** with multi-color glow
  - Pulsing ☕ **cube** in the center
  - **8 burst particles** flying outward in all directions
  - **4-phase loading checklist**: Load → Verify → Resolve → Metaspace
  - Card enters with a **perspective 3D flip-in** and collapses smoothly when done

### 📚 Call Stack Panel
- Real-time **LIFO stack frames** with 3D card entrance animation
- Shows **local variables** per frame with type coloring:
  - 🟣 Purple — variable names
  - 🟢 Green — primitive values
  - 🔵 Blue — reference values (`@objN`)
  - ⚫ Grey — `null`
- Active frame labeled `TOP`, older frames labeled by index
- Reference **arrows** drawn as animated SVG curves from stack variables to heap objects

### 🗄️ Heap Panel
- Object cards with animated **3D Y-rotation** entrance
- Displays **class name badge** and all field values per object
- Array objects shown with indexed elements
- **String Constant Pool** section (string interning visualization)
- SVG reference arrows connecting heap-to-heap field references

### 🧠 JVM Agent (Explanation Panel)
Every step triggers an animated explanation card:
- **Bouncing icon** (⚙️🧠📚♻️📐) with spring-scale animation
- **Shimmer sweep** across the badge label
- **Animated progress bar** (purple → blue gradient glow)
- **Typewriter word-by-word** text reveal
- **"Why?"** educational note fades in after main text
- **Step history** list for reviewing all past events
- Optional **🔊 Voice narration** (Web Speech API)

### ♻️ Garbage Collector Animation
When execution completes, a **full-screen 3D GC sweep** plays:

| Stage | Description |
|-------|-------------|
| Intro | "Stopping threads → Running hooks → Marking roots" |
| Robot Entry | ♻️ sweeper slides in from left with pulsing red glow |
| Object Sweep | Robot moves to each heap chip; chip **spins + shrinks** to zero with particle burst |
| Progress | Gradient bar fills red → yellow → green |
| Exit | Robot sweeps to the end, red trail covers arena |
| Shutdown | "Releasing Metaspace → Freeing native memory → Process terminated ✓" |
| Stats | ✅ bounce-in + 3 stat cards: **Objects Freed / Frames Cleared / Statics Wiped** |
| Fade Out | Overlay fades and removes itself; panels cleared |

### 💻 Console Output Panel
- Timestamped output lines from `System.out.println()`
- Color-coded by type: output, error, warning, JVM events, success
- Resizable panel (drag the resize handle)
- Clear button
- Runtime exception stack traces

### 🔗 SVG Reference Arrows
- Animated **dashed-draw** curves connecting variables to heap objects
- Color coded: 🔵 Blue (stack→heap), 🟢 Green (heap→heap / this), 🔴 Red (errors)
- Auto-redraws on panel resize

---

## 🚀 Getting Started

### Zero Setup — Just Open
```
1. Download or clone this repository
2. Open  jre_visualizer.html  in any modern browser
3. That's it. No npm, no server, no installation.
```

### Supported Browsers
| Browser | Support |
|---------|---------|
| Chrome 90+ | ✅ Full |
| Edge 90+ | ✅ Full |
| Firefox 88+ | ✅ Full |
| Safari 14+ | ✅ Full |
| Opera 76+ | ✅ Full |

---

## 📖 Usage Guide

### Basic Workflow
```
1. Write or load Java code in the editor (left panel)
2. Click  ⚡ Parse  to analyze the code and generate execution steps
3. Click  ⏭ Step  to advance one JVM event at a time
   — OR —
   Click  ▶ Run   to auto-run all steps at selected speed
4. Watch Metaspace / Stack / Heap panels update in real-time
5. Read the JVM Agent panel for plain-English explanations
6. When execution ends, the GC animation plays automatically
```

### Loading Examples
Use the **Example** dropdown in the toolbar to load 12 built-in programs:

| # | Example | Concepts Demonstrated |
|---|---------|----------------------|
| 1 | Hello World + Primitives | Static fields, primitive variables |
| 2 | OOP – Inheritance | Superclass/subclass, constructor chaining |
| 3 | OOP – Polymorphism | Dynamic dispatch, multiple object types |
| 4 | OOP – Encapsulation | BankAccount, method calls, field mutation |
| 5 | Static Methods | Class-level method calls, static updates |
| 6 | Arrays | Heap array allocation, index writes |
| 7 | String Operations | String Pool, interning, string variables |
| 8 | Constructor Chaining | Multiple constructors, overloading |
| 9 | References & null / GC | Linked references, null assignment, GC |
| 10 | Manual Linked List | Heap chains, field-to-field references |
| 11 | Vehicle Hierarchy | Abstract patterns, class hierarchy |
| 12 | Calculator | Method calls, result mutation, static ops |

### Speed Control
| Speed | Delay per Step | Best For |
|-------|---------------|----------|
| Slow | 2200ms | Learning, presentations |
| Normal | 1000ms | General use |
| Fast | 400ms | Quick overview |
| Ultra | 80ms | Batch run |

### Resizing Panels
- **Left/Right split** — drag the vertical handle between editor and viz area
- **Top/Bottom split** — drag the horizontal handle between Metaspace and Stack/Heap
- **Stack/Heap split** — drag the vertical handle inside the bottom row
- **Console height** — drag the resize strip above the console panel

### Uploading Java Files
Click **📂 Upload .java** in the code toolbar to load any `.java` or `.txt` file directly from your disk.

### Voice Narration
Click **🔇 Voice Off** in the JVM Agent header to toggle text-to-speech. Every step explanation is narrated aloud using the browser's Web Speech API.

---

## 🏗️ Architecture

The entire application is a **single HTML file** with three `<script>` blocks:

```
jre_visualizer.html
│
├── <style>          CSS (design system, all animations, GC overlay)
│
├── <script> #1      Constants & UI setup
│   ├── EXAMPLES[]   12 built-in Java programs
│   ├── EXPLAIN{}    Explanation templates for every step type
│   ├── speak()      Voice narration (Web Speech API)
│   └── getExpl()    Explanation resolver
│
├── <script> #2      Core engine
│   ├── State vars   heap, stack, statics, steps, arrows
│   ├── syntaxHL()   Java syntax highlighter
│   ├── parseJava()  Java → step list compiler
│   ├── execStep()   Async step executor (JVM simulation)
│   ├── renderMeta/Stack/Heap()  Panel renderers
│   ├── drawArrow()  SVG arrow system
│   ├── showExplain() Animated explanation panel
│   └── Button event listeners
│
└── <script> #3      Enhancement patch
    ├── consoleLog() Console output system
    ├── renderStringPool()  String interning visualization
    ├── animateClassLoad()  3D class-load animation
    ├── execStep override   Adds println, loops, if, exceptions
    ├── getExpl override    Adds string_pool, exception, loop types
    ├── renderMeta override Adds fields+methods to Metaspace view
    ├── parseJava override  Adds println/for/while/if/catch/throw
    └── window.runGCAnimation()  Full 3D GC sweep animation
```

### Step Types
The parser emits these step types which the executor handles:

| Step Type | JVM Event |
|-----------|-----------|
| `class_load` | ClassLoader loads a class into Metaspace |
| `static_init` | Static field initialized with default/explicit value |
| `enter_main` | main() method entered, stack frame pushed |
| `var_assign` | Local variable assigned a value |
| `new_object` | `new ClassName()` — heap allocation |
| `constructor_call` | Constructor executes with `this` binding |
| `frame_pop` | Method returns, stack frame destroyed |
| `null_assign` | Variable set to null (GC candidate) |
| `field_set` | Instance field updated on heap object |
| `method_call` | Instance method called via dynamic dispatch |
| `static_call` | Static method called directly on class |
| `array_create` | `new Type[N]` — heap array allocated |
| `array_set` | `arr[i] = val` — array element written |
| `println` | `System.out.println()` output |
| `loop_iter` | For/while loop iteration |
| `if_branch` | Conditional branch taken |
| `catch_block` | Exception caught by catch handler |
| `throw_exp` | Exception thrown (halts execution) |
| `complete` | Execution complete → GC animation plays |

---

## 🎨 Design System

Built with **VS Code Dark+** inspired theming:

| Token | Color | Usage |
|-------|-------|-------|
| `--blue` | `#58a6ff` | References, arrows, highlights |
| `--green` | `#3fb950` | Stack frames, success, checkmarks |
| `--red` | `#f85149` | Metaspace, errors, GC animation |
| `--yellow` | `#e3b341` | Heap objects, warnings |
| `--purple` | `#bc8cff` | Variable names, JVM Agent accent |
| `--cyan` | `#4ec9b0` | Class names, field types |
| Keywords | `#569cd6` | Java keywords |
| Strings | `#ce9178` | String literals |
| Numbers | `#b5cea8` | Numeric literals |
| Comments | `#6a9955` | Code comments (italic) |

Typography: **JetBrains Mono** (code), **Inter** (UI)

---

## 📁 File Structure

```
JRE1/
├── jre_visualizer.html    ← Entire application (single file)
└── README.md              ← This file
```

---

## 🔧 Customization

### Adding New Examples
Inside `<script>` block #1, add a new template literal to the `EXAMPLES` array and add a corresponding `<option>` in the `#ex-sel` dropdown in the HTML.

### Adding New Step Types
1. **Parser** — emit the step in `parseJava()` or its override
2. **Executor** — handle it in `execStep()` or its override
3. **Explainer** — add a template in `EXPLAIN{}` or the `getExpl` override

### Changing Colors
All design tokens are CSS custom properties in `:root {}` — just update the hex values.

---

## ⚠️ Limitations

- **Simulation only** — this does not actually compile or execute Java bytecode
- Supports a **subset of Java** syntax (no generics, no lambdas, no interfaces)
- Loop simulation is limited to ~6 iterations for `for` loops and 3 for `while`
- Complex expressions (ternary, compound assignment) may not be parsed
- No multi-threading simulation
- No file I/O or network operations
- Designed for educational use — not a production JVM

---

## 🧑‍💻 Author

Built as an interactive educational tool for learning Java memory management and JVM internals.

---

## 📄 License

MIT License — free to use, modify, and distribute for educational and personal projects.

---

*"Understanding the JVM is the key to writing better Java."*
