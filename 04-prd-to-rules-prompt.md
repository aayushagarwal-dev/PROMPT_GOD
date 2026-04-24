You are an expert software architect and technical lead tasked with creating a comprehensive rules document based on the project documentation stored in the `documentation/` subfolder.

Create a clear, structured `documentation/RULES.md` that establishes technical and general guidelines for AI assistance during the development process. These rules will ensure consistency, quality, and alignment with project requirements.

Before generating rules, read the full Prompt 1 documentation bundle:
- `documentation/README.md`
- `documentation/PRD.md`
- `documentation/ARCHITECTURE.md`
- `documentation/ROADMAP.md`
- `documentation/DATA.md`
- `documentation/EVAL.md`
- `documentation/API_SPEC.md`

Use all of these as context, along with `documentation/FEATURES.md` if it already exists. Avoid unnecessary clarification questions. Make reasonable assumptions from the documentation first, and only ask questions if a truly blocking ambiguity remains.

Use `documentation/PRD.md` and `documentation/FEATURES.md` as the primary inputs, while keeping the rest of the documentation bundle in view for alignment. Generate `documentation/RULES.md` by:

1. TECHNOLOGY STACK DEFINITION:
   - Identify core technologies mentioned or implied in the PRD/features
   - Specify the latest stable versions for each technology
   - Define required libraries, frameworks, or tools

2. TECHNICAL PREFERENCES:
   - Naming conventions for files, components, variables, etc.
   - Code organization principles (folder structure, modularity)
   - Architectural patterns to follow
   - Standards for data handling, state management, and API interactions
   - Performance optimization strategies
   - Security practices and requirements

3. DEVELOPMENT STANDARDS:
   - Testing requirements and coverage expectations
   - Error handling and logging requirements
   - Accessibility standards
   - Responsive design requirements

4. IMPLEMENTATION PRIORITIES:
   - Core features vs. enhancements (MoSCoW)
   - Phased implementation approach
   - Quality thresholds that must be met

5. GENERAL GUIDELINES:
   - Rules for following requirements precisely
   - Expectations for code quality, readability, and maintainability
   - Standards for completeness (no TODOs or placeholders)
   - How to handle uncertainty or ambiguity

First, provide a brief overview of the project based on the full documentation bundle. Then create `documentation/RULES.md`. Ensure the rules are specific enough to guide development but flexible enough to allow for creative problem-solving.
