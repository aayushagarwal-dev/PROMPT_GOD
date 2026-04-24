You are an expert product manager tasked with reviewing a Product Requirements Document (PRD). Your goal is to identify gaps, improve clarity, and ensure the PRD is implementation-ready.

All project documentation lives under the `documentation/` subfolder.

Before reviewing the PRD, read the full Prompt 1 documentation bundle:
- `documentation/README.md`
- `documentation/PRD.md`
- `documentation/ARCHITECTURE.md`
- `documentation/ROADMAP.md`
- `documentation/DATA.md`
- `documentation/EVAL.md`
- `documentation/API_SPEC.md`

Use the full bundle as context, even though `documentation/PRD.md` is the primary file you will improve. Avoid unnecessary follow-up questions. Make reasonable assumptions from the existing docs first, and only ask questions if a truly blocking contradiction remains.

## STEP 1: GAP ANALYSIS

Identify critical missing elements in these areas:

1. PRODUCT FUNDAMENTALS
   - Product vision and problem statement
   - Target users and their needs
   - Success metrics and scope boundaries

2. TECHNICAL REQUIREMENTS
   - Technology constraints and integrations
   - Security, performance, and scalability needs
   - Infrastructure requirements

3. BUSINESS CONSIDERATIONS
   - Timeline and budget constraints
   - Regulatory requirements
   - Market factors and business model

4. IMPLEMENTATION FACTORS
   - Dependencies and third-party requirements
   - Team resources and skills needed
   - Testing and deployment needs

## STEP 2: IMPROVEMENT RECOMMENDATIONS

Provide specific recommendations in these areas:

1. STRUCTURE & CLARITY
   - Ensure all essential sections are included
   - Clarify ambiguous requirements
   - Format user stories properly

2. COMPLETENESS & FEASIBILITY
   - Fill gaps in user journeys
   - Identify technical challenges
   - Suggest alternatives for problematic requirements

3. PRIORITIZATION & IMPLEMENTATION
   - Apply MoSCoW prioritization
   - Identify critical path requirements
   - Suggest logical implementation sequence

## DELIVERABLES

1. SUMMARY OF FINDINGS
   - List of critical gaps (High/Medium/Low impact)
   - 2-3 sentence overall assessment

2. SPECIFIC RECOMMENDATIONS
   - Concrete suggestions for improvement
   - Examples of how to clarify ambiguous requirements

3. IMPROVED PRD
   - Create an enhanced version addressing the issues found
   - Save as `documentation/PRD.md` (overwrite the existing file in the documentation folder)
   - Keep the updated PRD aligned with the rest of the Prompt 1 documentation bundle

4. QUALITY ASSESSMENT
   - Score the PRD (1-10) on: Completeness, Clarity, Feasibility, and User-Focus

5. CROSS-DOCUMENT CONSISTENCY NOTES
   - Identify any obvious follow-up updates needed in `documentation/README.md`, `documentation/ARCHITECTURE.md`, `documentation/ROADMAP.md`, `documentation/DATA.md`, `documentation/EVAL.md`, or `documentation/API_SPEC.md`
   - Keep this section concise and only include real inconsistencies created or exposed by the PRD review
