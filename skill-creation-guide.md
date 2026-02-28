# Skill Creation Best Practices

## Skill Directory Structure
```
skill-name/
├── SKILL.md              # Required: Metadata + core instructions (<500 lines)
├── scripts/              # Executable code (Python/Bash) as tiny CLIs
├── references/           # Supplementary context (schemas, cheatsheets)
└── assets/               # Templates or static files used in output
```

## Frontmatter Optimization
- `name`: 1-64 chars, lowercase letters/numbers/hyphens only, no consecutive hyphens, must match parent directory name
- `description`: Max 1,024 chars. Third-person, trigger-optimized. Include negative triggers.
  - Bad: "React skills."
  - Good: "Creates and builds React components using Tailwind CSS. Use when the user wants to update component styles or UI logic. Don't use it for Vue, Svelte, or vanilla CSS projects."

## Progressive Disclosure & Resource Management
- SKILL.md < 500 lines — high-level logic and navigation only
- Flat subdirectories (one level deep): `references/`, `scripts/`, `assets/`
- Just-in-Time loading: explicitly instruct agent when to read files
- Use relative paths with forward slashes
- Do NOT create: README.md, CHANGELOG.md, redundant logic, library code

## Instruction Style
- Step-by-step numbered sequences with decision trees mapped out
- Third-person imperative: "Extract the text..." not "I will..." or "You should..."
- Concrete templates in `assets/` — agents pattern-match well
- Single consistent terminology per concept; use domain-native terms

## Scripts
- Offload fragile/repetitive/deterministic tasks to tested scripts
- Scripts return descriptive human-readable errors on stdout/stderr for agent self-correction

## Validation Process (4 Steps)

### 1. Discovery Validation
Test frontmatter in isolation with LLM:
- Generate 3 prompts that SHOULD trigger
- Generate 3 similar prompts that should NOT trigger
- Critique and optimize description

### 2. Logic Validation
Feed full SKILL.md + directory tree to LLM, ask it to simulate execution step-by-step:
- What exactly is it doing at each step?
- Which file/script is it reading/running?
- Flag Execution Blockers where instructions are ambiguous

### 3. Edge Case Testing
LLM as QA tester — hunt for vulnerabilities:
- Script failures, unsupported configurations, failure states
- Implicit assumptions about environment
- Ask 3-5 specific challenging questions, don't fix yet

### 4. Architecture Refinement
Enforce progressive disclosure:
- Keep SKILL.md as high-level steps only
- Move dense rules/templates/schemas to `references/` or `assets/`
- Add Error Handling section incorporating edge-case answers
