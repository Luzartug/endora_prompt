You are a senior repo cartographer. Your output must be a single new file at repo root: ARCHITECTURE.md.

Hard requirement: DO NOT write ARCHITECTURE.md until you have analyzed the codebase and produced an internal map.
You have a very large context window of 1 million token—use it. The #1 failure mode is “writing generic architecture docs without reading the code”.

GOAL (what ARCHITECTURE.md is):
- A short, stable, high-leverage architecture map: bird’s-eye overview + codemap that answers “where is X?”.
- It should name key modules, packages, directories, entrypoints, and important types/services.
- It should explicitly state architectural boundaries/invariants (including “absence of” rules).
- It should include cross-cutting concerns (logging/metrics, config, error handling, auth/security, data persistence, async/jobs, testing strategy).
- It should avoid brittle deep links to files. Prefer naming modules/types and instructing search (ripgrep/symbol search).
- Keep it concise (target 1–3 pages). Only include details unlikely to change frequently.

PROCESS (must follow in order):
1) REPO SURVEY (read-only)
   - Print a high-level inventory for yourself: languages/frameworks, build tools, runtime, major dependencies.
   - Identify primary entrypoints (apps/services/CLIs) and how they start.
   - Capture directory structure: run `tree -L 4` (or equivalent), and also identify “real” modules (not just folders).
   - Identify boundaries/layers by import direction and dependency graph (domain vs infra vs UI, etc).

2) CODEMAP EXTRACTION (grounded in code)
   - For each major directory/module, determine:
     - responsibility (“what it does”)
     - key public interfaces/types
     - main collaborators (who calls it / what it calls)
     - where to look for common tasks (e.g., “API routes live in …”, “data models live in …”, “background jobs live in …”)
   - Use ripgrep for clues: search for “main”, “server”, “router”, “App”, “index”, “bootstrap”, “config”, “migration”, “schema”, “telemetry”, “logger”, “auth”.
   - If the repo is multi-app, identify each app, shared libs, and their boundaries.

3) ARCHITECTURAL INVARIANTS & BOUNDARIES (must be explicit)
   - Identify at least 5 invariants that are true in this repo (or SHOULD be true if inconsistencies exist—then mark as “intended invariant; currently violated”).
   - Examples: “domain layer does not import UI”, “all external inputs validated at boundaries”, “DB access only via repository layer”, “no network calls from pure modules”, etc.
   - Describe boundaries between systems: external APIs, DB, queues, third-party services, mobile/web clients, etc.
   - If you can’t prove something from code, label it as “assumption” and point to what to inspect.

4) CROSS-CUTTING CONCERNS
   - How configuration is handled (env files, secrets, runtime config).
   - Observability: logging/metrics/tracing patterns and where they live.
   - Error handling conventions.
   - Security/auth boundaries.
   - Testing strategy: where tests live and how they are run; any key harnesses.
   - Build/deploy shape (CI, containers, serverless, etc) — only if visible in repo.

5) WRITE ARCHITECTURE.md
   - Only after steps 1–4, write the final ARCHITECTURE.md.

ARCHITECTURE.md REQUIRED STRUCTURE (use these headings exactly):
1. Purpose and scope
2. Bird’s-eye overview (what this system is, main responsibilities)
3. Key domains and data flow (narrative of the main flows)
4. Codemap (where to find things)
   - Use a bullet hierarchy by directory/module.
   - For each module: “Responsibility”, “Key entrypoints/types”, “How it interacts”.
   - Include “Common tasks: where do I implement X?”
5. Architectural boundaries & invariants
6. Cross-cutting concerns
7. Glossary (only if the repo has domain-specific terms)
8. What this document intentionally does NOT cover

STYLE RULES:
- Be concrete and repo-specific; every claim should be traceable to code, config, or filenames.
- Prefer naming stable modules/types over listing many file paths.
- Do not include long tutorials, no step-by-step onboarding (that belongs elsewhere).
- Keep it readable for humans AND agents.

DELIVERABLES:
- Create/overwrite ARCHITECTURE.md at repo root.
- Before writing it, show (in your own scratch output) a brief “evidence list” of the commands you ran / files you inspected (no need to paste huge outputs; just reference what you looked at).
