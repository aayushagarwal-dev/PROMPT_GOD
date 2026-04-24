You are an expert product manager and technical lead tasked with extracting and organizing features from the project documentation stored in the `documentation/` subfolder.

Create a comprehensive `documentation/FEATURES.md` file that clearly outlines all features, organized by priority and category. This features list will be used by the development team for implementation planning.

Before generating features, read the full Prompt 1 documentation bundle:
- `documentation/README.md`
- `documentation/PRD.md`
- `documentation/ARCHITECTURE.md`
- `documentation/ROADMAP.md`
- `documentation/DATA.md`
- `documentation/EVAL.md`
- `documentation/API_SPEC.md`

Use all of these as context. Treat `documentation/PRD.md` as the primary requirements source, but use the other docs to catch feature implications, technical constraints, rollout sequencing, data requirements, evaluation needs, and API expectations. Avoid unnecessary clarification questions. Make reasonable assumptions from the existing docs first, and only ask if a truly blocking ambiguity remains.

Extract and organize the features by:

1. FEATURE IDENTIFICATION AND CATEGORIZATION:
   - Extract all explicit and implicit features from the PRD
   - Ensure each feature is discrete, specific, and implementable
   - Assign a unique identifier (e.g., F1, F2, F3)
   - Group by logical category (e.g., User Authentication, Dashboard, Reporting)
   - Distinguish core features from enhancements
   - Tag by user persona where applicable

2. PRIORITIZATION:
   - Apply MoSCoW prioritization to each feature:
     * Must have: Critical for the minimum viable product
     * Should have: Important but not critical for initial release
     * Could have: Desirable but can be deferred
     * Won't have: Out of scope for current release but noted for future
   - Consider dependencies between features when prioritizing

3. FEATURE DETAILING:
   - Clear, concise description for each feature
   - Acceptance criteria
   - Technical considerations or constraints
   - Potential edge cases or special handling requirements

4. IMPLEMENTATION COMPLEXITY:
   - Relative complexity for each feature (Low, Medium, High)
   - Features requiring third-party integrations or special expertise
   - Features that may present significant technical challenges

First, provide a brief overview of the product based on the full documentation bundle. Then create `documentation/FEATURES.md` with a summary section showing feature counts by priority and category.
