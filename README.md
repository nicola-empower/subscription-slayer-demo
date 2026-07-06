# Subscription Slayer - Reactive Client-Side Financial Audit Engine

[![Stack](https://img.shields.io/badge/Architecture-Vanilla%20%2B%20Tailwind%20Dark-blue?style=flat-square)](#)
[![Data Engine](https://img.shields.io/badge/Data%20Engine-Regex%20CSV%20Stream-fuchsia?style=flat-square)](#)
[![Design Philosophy](https://img.shields.io/badge/Design-Cyberpunk%20Utility-red?style=flat-square)](#)

A high-performance, single-page client-side utility built to ingest raw banking statements, isolate systemic financial leaks, and provide instant transactional remediation workflows.

---

## 🎯 The Product Concept: The Anti-Waste Kill Switch

Consumer subscription models depend heavily on intentional friction, hiding cancellation flows deep within settings panels or relying on quiet card renewals. This sandbox was engineered to reverse that power dynamic. 

The core product thesis is straightforward: **Auditing personal or business outgoings should be as immediate and definitive as flipping a master kill switch.** By dragging and dropping a raw bank export, the application sweeps the data matrix, exposes hidden recurring leaks, calculates compound financial waste over a ten-year horizon, and surfaces immediate, context-aware termination buttons.

---

## ⚙️ Architectural Intent & Strategy

Handling sensitive bank statements usually requires building complex backend systems, enforcing rigid encryption schemes, and introducing massive data liability. This repository validates an elegant alternative pattern: **a zero-storage, 100% client-side privacy vault.**

This static prototype achieves three primary architectural milestones:
1. **Zero-Overhead Local Processing:** Ingests and parses raw strings completely within the client browser memory space via the HTML5 `FileReader` API. No data ever touches an external server, eliminating data protection compliance scope and infrastructure liability.
2. **Polymorphic CSV Token Mapping:** Implements a flexible, regex-based delimiter parsing pipeline capable of automatically identifying column index headers across completely different banking export formats.
3. **Decoupled Strategic Action Routing:** Maps detected keywords directly against a local directory database. This programmatically chooses the most efficient cancellation vector, switching between direct web routes and automated mail protocols.

---

## 💎 Core Features & Engineering Highlights

### 📋 Intelligent Regular Expression Parser
* Processes multi-line string inputs using a sophisticated lookahead regular expression matrix to safely handle nested quotation marks and commas.
* Normalises conflicting currency string formats, isolates negative floats, and matches data fields against an extensive string array to flag recurring patterns.
* Evaluates payment types to divide systemic commitments into distinct classifications, specifically separating predictable Direct Debits from volatile, automated card charges.

### 📉 Compound Wealth Forecasting Engine
* Translates immediate transactional leakage into long-term strategic wealth metrics using a standard compounding future value formula.
* Compimes aggregate monthly outgoings against a simulated 7% annualised market return distributed across a ten-year investment curve, showing users the true compound opportunity cost of unmonitored services.

### ✉️ Deep Link Context-Aware Remediation Funnels
* Features a smart visual directory engine that automatically renders tailored execution actions per line item:
  * **Direct Cancellation Injection:** Mounts secure, external edge-links for high-profile providers to send users straight to account termination panels.
  * **Automated Mailto Generation:** Programmatically crafts complete, legally sound cancellation notice emails with fully encoded subjects and body components, mapping localised data directly into the user's native mail client.

---

## 🎨 Design Philosophy: Cyberpunk Utility
* **JetBrains Mono and Inter Integration:** Pairs high-visibility monospaced font tokens for algorithmic logic tracking with a clean, modern sans-serif layout for rapid information processing.
* **Calm Tech Grid Infrastructure:** Leverages custom background gradient line markers (`linear-gradient`) to establish an organised visual grid system that frames data-dense financial elements cleanly.
* **High-Contrast State States:** Features a dark slate void canvas accented by strict neon markers, using vivid red to draw immediate attention to financial leaks and soft fuchsia to indicate multi-frequency card liabilities.

---

## 🛠️ Stack & Dependencies
* **Tailwind CSS Core Matrix** - Customised utility design tokens and responsive flexbox scaffolding.
* **Lucide Icons Core Engine** - Vector graphics mapped across dynamic operational components.
* **Chart.js Client Wrapper** - Real-time rendering of relative commitment distributions via a responsive doughnut template.
* **HTML5 Canvas and File API** - High-speed, local file serialization and event routing.

---

> 🧠 **Engineering Retrospective:** *This project successfully proves that data-sensitive financial operations can be executed with zero server overhead. By delegating complex calculations and file parsing exclusively to the browser runtime, the system delivers total privacy, immediate conversion speed, and zero hosting liabilities.*
>
> ---
>
> ### Nicola Berry
>
> ---
