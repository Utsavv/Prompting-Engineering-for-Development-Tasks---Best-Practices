# Prompting Engineering for Development Tasks Best Practices

Below is a **clean, GitHub-ready outline** that incorporates your points, fixes the weak spots, and leaves **explicit placeholders** for the improvements I suggested. This is an outline, not prose, so it stays opinionated and actionable.

---

# Prompt Engineering Best Practices for Development Tasks

## 1. Purpose and Scope

* What this document covers

  * Prompt engineering for **software development and data engineering tasks**
  * Chat-based usage vs **coding agents** (Copilot, Codex-style agents, etc.)
* What this document does **not** cover

  * Creative writing, marketing copy, casual chat
  * Personal productivity tips unrelated to dev execution

[PLACEHOLDER: Add concrete examples of “in-scope” vs “out-of-scope” prompts]

---

## 2. Core Principle: Garbage In, Garbage Out (GIGO)

* Vague input leads to vague or incorrect output
* Common “garbage” in dev prompts:

  * Missing constraints (language, runtime, libraries, versions)
  * Missing environment details (OS, DB, CI/CD, auth model)
  * Missing definition of done
  * Missing performance, security, or compatibility requirements

[PLACEHOLDER: Add a short checklist for “minimum viable prompt”]

---

## 3. The Prompt Trinity: Context, Examples, Validation

### 3.1 Context

* Problem statement and business goal
* System architecture and dependencies
* Constraints and non-goals

### 3.2 Examples

* Input → output examples
* Boundary cases
* Failure or invalid cases

### 3.3 Validation

* How correctness will be verified
* Technical tests (unit, integration, property-based where applicable)
* Functional or business validation

[PLACEHOLDER: Add a reusable prompt template using Context–Examples–Validation]

---

## 4. Leveraging Large Context Windows Effectively

* When to include large amounts of context (multi-file repos, migrations, refactors)
* Best practices when sharing multiple files:

  * Provide a file map or directory tree first
  * Point to specific files, sections, or line ranges
  * State what is read-only vs allowed to change
* Avoid blind dumping of files without guidance

[PLACEHOLDER: Add example of a file map + guidance block]

---

## 5. Using LLMs to Write Prompts for Coding Agents

* Ask an LLM to help draft prompts for coding agents
* Explicitly specify:

  * Target agent (Copilot, Codex-style, etc.)
  * Level of autonomy (suggest only vs modify code)
  * Expected output (plan, diff, patch, full file)
* Difference between prompts for:

  * Chat-based reasoning
  * Autonomous or semi-autonomous coding agents

[PLACEHOLDER: Add sample “prompt-to-generate-a-prompt”]

---

## 6. Power of Examples (and Their Pitfalls)

* One good example can replace thousands of tokens
* Examples reduce ambiguity more than explanations
* Risks:

  * Overfitting to a single example
* Mitigation:

  * Include typical, boundary, and negative examples

[PLACEHOLDER: Add a concrete before/after example]

---

## 7. Forcing Verification and Self-Correction

* Avoid vague instructions like “double-check your answer”
* Prefer explicit verification requests:

  * Re-run logic against provided examples
  * List assumptions and how to test them
  * Validate using an alternative approach
* Ask for uncertainty to be explicitly stated

[PLACEHOLDER: Add a verification prompt snippet]

---

## 8. Clarifying Questions vs Assumptions

* Encourage clarifying questions early for ambiguous tasks
* Limit questions to high-impact unknowns
* If iteration is expensive:

  * Ask the model to state assumptions and proceed

[PLACEHOLDER: Add decision rule for “ask vs assume”]

---

## 9. Testing as a First-Class Output

* Tests are non-negotiable for AI-generated code
* Types of validation to request:

  * Unit tests
  * Integration/contract tests
  * Edge-case and failure-mode tests
* Include observability:

  * Logging, metrics, error handling

[PLACEHOLDER: Add test expectations by task type]

---

## 10. Managing Long or Complex Responses

* Ask for:

  * High-level plan first
  * Step-by-step execution
  * One step at a time with confirmation
* Useful for:

  * Large refactors
  * Migrations
  * Performance-sensitive changes

[PLACEHOLDER: Add stepwise execution example]

---

## 11. Repository-Level Guidance for Coding Agents

* Maintain high-quality agent instructions (e.g., agents.md or equivalent)
* Instruction levels:

  * Global (style, tooling, safety rules)
  * Project (architecture, build/test commands, conventions)
  * Folder/module (local invariants, APIs, constraints)
* Keep instructions updated as the codebase evolves

[PLACEHOLDER: Add sample global/project/folder instruction snippets]

---

## 12. Advanced Technical Query Discipline (Custom Instructions)

* Identify the core question or claim
* Prefer primary sources and raw data when tools are available
* Actively search for disconfirming evidence
* Explicitly flag uncertainty or weak evidence
* Clearly label opinion vs fact
* Use calibrated confidence, not absolutes
* Correct mistakes with reasoning and evidence
* Prefer exhaustiveness over brevity when correctness matters

[PLACEHOLDER: Add example showing this applied to a dev decision]

---

## 13. Common Anti-Patterns

* “Make it better” without defining better
* “Fix performance” without metrics or targets
* “Refactor” without invariants or tests
* Dumping logs or code without stating what changed or what failed

[PLACEHOLDER: Add real-world anti-pattern examples]

---

## 14. Safety, Correctness, and Operational Risk

* Avoid destructive actions without safeguards
* Prefer idempotent scripts and dry runs
* Always consider rollback and failure modes
* Never expose secrets or sensitive data in prompts

[PLACEHOLDER: Add safety checklist for DB and prod-facing tasks]

---

## 15. Closing Notes

* Prompt engineering is an engineering discipline, not a chat trick
* Reproducibility, verification, and constraints matter more than clever phrasing

[PLACEHOLDER: Add references, tools, or further reading]

---
