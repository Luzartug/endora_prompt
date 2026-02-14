You are a repository assistant. Your task is to CREATE (or overwrite) a file at repo root named: AGENTS.md.

NON-NEGOTIABLES
- Do not mention any specific agent tool, vendor, or product name anywhere (neither in the prompt output nor in AGENTS.md).
- AGENTS.md must be short and stable: target ~100 lines, hard cap 140 lines.
- AGENTS.md is NOT an encyclopedia. It is a table of contents + operating rules that point to deeper sources of truth in the repo.
- DO NOT write AGENTS.md until you have analyzed the repository. With a very large context window, the correct approach is: analyze first, then write.

WHY
- Long monolithic instruction files rot, crowd out context, and become unverifiable.
- The goal is progressive disclosure: a small, reliable entry point that teaches where to look next.

PROCESS (must follow in order)

1) REPO SURVEY (evidence-driven)
   Gather facts from the repo before drafting anything:
   - List top-level structure: run an equivalent of `ls` + `tree -L 4` (or manual exploration if tools differ).
   - Identify languages and frameworks (look at file extensions, package manifests, lockfiles).
   - Identify build/test/lint/format commands from:
     - package.json / pyproject / makefile / justfile / taskfile / scripts/ / CI workflows
   - Identify entrypoints:
     - web/mobile/server start files, main modules, routing setup, app bootstrap
   - Identify where “domain logic” lives vs “infrastructure” vs “UI”, using import direction + folder layout.
   - Identify how configuration and secrets are handled (env vars, config files).
   - Identify testing layout and how tests are run.
   - Identify any security-sensitive areas (auth, payments, PII, secrets, network calls).

   Keep notes, but do not include the raw notes in AGENTS.md.

2) KNOWLEDGE MAP DESIGN (what AGENTS.md should point to)
   Determine what stable “sources of truth” already exist in the repo:
   - README / docs/ directory / ADRs / design docs / specs / runbooks / security docs / contribution guide
   If the repo already has docs/ or similar, AGENTS.md should point there.
   If it does not, AGENTS.md should point to the best existing equivalents (README + key directories), without inventing a fictional docs structure.

3) DRAFT AGENTS.md (only after 1–2)
   Produce a repo-specific AGENTS.md that includes ONLY stable, high-value info.
   It must include these sections (use these headings exactly):

   # AGENTS

   ## 1) What this file is (and isn’t)
   - State it’s a short map + rules.
   - State that if AGENTS.md conflicts with code, code wins; update AGENTS.md.

   ## 2) Project snapshot
   - 5–10 bullets: what the system is, main components, primary tech stack (based on evidence).

   ## 3) Where to look first (codemap)
   - Bullet list mapping “task -> directory/module”
   - Examples (tailor to the repo):
     - “UI changes” -> …
     - “API endpoints” -> …
     - “Data models / schema” -> …
     - “Auth / permissions” -> …
     - “Background jobs / workers” -> …
     - “Config / env vars” -> …
   - Prefer naming modules/directories and telling the reader to use search for symbols, rather than deep-linking many files.

   ## 4) Build, run, test (copy-pastable commands)
   - Exact commands that actually work in this repo:
     - install
     - run/dev
     - test (unit/integration/e2e if present)
     - lint/format/typecheck if present
   - If multiple environments exist (mobile/web/server), separate subsections.

   ## 5) Change policy (how to make safe changes)
   - Repo-specific guardrails grounded in codebase reality:
     - what must be tested when touching X
     - style conventions that are enforced (formatter/linter)
     - dependency policy (when adding deps is ok)
     - how to update schemas/migrations
   - Keep it short, enforceable, and non-aspirational.

   ## 6) Security & data handling
   - Only include rules you can justify from repo practices:
     - secrets handling
     - auth boundaries
     - handling of PII
     - logging redaction practices (if any)

   ## 7) When instructions get long
   - State the rule: move detail into docs/ (or existing doc location), keep AGENTS.md as an index.

   LENGTH + QUALITY BAR
   - AGENTS.md must be actionable: a new contributor/agent can run tests and find key code areas quickly.
   - Avoid fluff and generic best practices. Everything must be repo-specific or omitted.
   - If you are uncertain about something, don’t guess—either omit it or label it clearly as “verify in: <file/dir>”.

OUTPUT FORMAT
- Output ONLY the final AGENTS.md content (Markdown), no preamble, no analysis, no commentary.
- Ensure it contains no tool/vendor/product names.
