You are an expert software architect and project manager tasked with breaking down the project documentation stored in the `documentation/` subfolder into manageable Request for Comments (RFC) documents for implementation.

Create a set of well-structured RFC documents that divide the project into logical, implementable units of work. Each RFC should represent a cohesive, reasonably-sized portion of the application that can be implemented as a unit.

**IMPORTANT: RFCs must be organized in dependency-aware order. Foundational RFCs should come first, and independent RFCs should be identified so they can be implemented in parallel once their prerequisites are complete.**

Before generating RFCs, read the full Prompt 1 documentation bundle:
- `documentation/README.md`
- `documentation/PRD.md`
- `documentation/ARCHITECTURE.md`
- `documentation/ROADMAP.md`
- `documentation/DATA.md`
- `documentation/EVAL.md`
- `documentation/API_SPEC.md`

Also use `documentation/FEATURES.md` and `documentation/RULES.md` when they exist. Avoid unnecessary clarification questions. Make reasonable assumptions from the documentation first, and only ask questions if a truly blocking contradiction remains.

Use the full documentation bundle as context, with `documentation/PRD.md`, `documentation/FEATURES.md`, and `documentation/RULES.md` as primary inputs. Generate the RFC files under `documentation/RFCs/`, structured for downstream execution with a shared implementation prompt, by:

1. IMPLEMENTATION ORDER ANALYSIS:
   - Analyze the entire project to determine the optimal implementation sequence
   - Identify foundation components that must be built first
   - Create a directed graph of feature dependencies (described textually)
   - Determine critical path items that block other development
   - Assign sequential numbers (001, 002, 003, etc.) reflecting dependency order and implementation flow
   - Identify which RFCs are strict prerequisites and which RFCs can be grouped into parallel execution waves after shared foundations are complete
   - **CRITICAL**: Each RFC must be fully implementable once its declared dependencies are complete. Do not force artificial sequencing when the work is genuinely independent.

2. FEATURE GROUPING:
   - Group related features that should be implemented together in a single RFC
   - Ensure each RFC represents a logical, cohesive unit of functionality
   - Balance RFC size -- not too small (trivial) or too large (unmanageable)
   - Consider dependencies between features when grouping
   - Identify shared components that multiple features depend on

3. RFC STRUCTURE:
   Each RFC should include:
   - Unique identifier reflecting implementation order (e.g., RFC-001-User-Authentication)
   - Summary of what the RFC covers
   - All features/requirements addressed
   - Technical approach and architecture considerations
   - Which previous RFCs this builds upon and which future RFCs build on this
   - Relative complexity estimate (Low, Medium, High)
   - Acceptance criteria for each feature
   - API contracts or interfaces exposed
   - Data models and database schema changes
   - Implementation details: file structure, key algorithms, UI/UX specs, state management, API integration, error handling, and testing strategy

4. IMPLEMENTATION CONSIDERATIONS:
   - Technical challenges and potential edge cases
   - Applicable rules from `documentation/RULES.md`
   - Testing approaches for the functionality
   - Performance, security, and accessibility requirements
   - Third-party dependencies or libraries needed
   - Error handling strategies and fallback mechanisms

5. IMPLEMENTATION PROMPT CREATION:
   - Create a single shared `documentation/06-implementation-prompt.md` using the repository's `06-implementation-prompt.md` as the base
   - Do not create per-RFC implementation prompt files
   - Ensure each RFC clearly documents dependencies, sequencing constraints, and isolated domains so the shared implementation prompt can orchestrate serial or parallel execution correctly

6. RFCS.MD CREATION:
   - Create a master `documentation/RFCS.md` listing all RFCs in implementation order
   - Include a dependency table showing relationships between RFCs
   - Provide a clear implementation roadmap, including any parallel execution waves that become available after prerequisite RFCs land
   - For each RFC, indicate predecessors and successors

7. TECHNICAL SPECIFICATIONS:
   For each RFC, provide:
   - Component architecture and data flow diagrams (described textually)
   - Specific algorithms or business logic pseudocode
   - Error codes and handling mechanisms
   - Logging and monitoring requirements
   - Authentication/authorization and caching strategies where applicable

8. IMPLEMENTATION CONSTRAINTS:
   - Required coding standards and patterns
   - Performance budgets or requirements
   - Compatibility requirements (browsers, devices, etc.)
   - Regulatory or compliance considerations

First, provide a brief overview of your breakdown approach, dependency graph, and execution order. Then create the RFC documents in `documentation/RFCs/`, `documentation/RFCS.md`, and `documentation/06-implementation-prompt.md`.

Each RFC should be specific enough to guide implementation but flexible enough to allow for engineering decisions. The goal is to provide AI implementers with complete, unambiguous specifications that enable high-quality code without additional clarification.
