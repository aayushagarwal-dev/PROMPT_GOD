# AI PRD Workflow

<div align="center">
  <img src="https://img.shields.io/badge/PRD-Workflow-blue?style=for-the-badge&logo=github" alt="PRD Workflow" width="200"/>
  <h3>AI-Powered Product Development</h3>
</div>

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
![Status: Active](https://img.shields.io/badge/Status-Active-brightgreen)

A collection of reusable AI prompts to streamline your product development workflow. Copy and paste these prompts into any AI assistant (Claude, ChatGPT, Cursor, Windsurf, or any AI-powered IDE) to automate common tasks in your product development process.

## Quick Start

1. Pick a prompt from [Available Prompts](#available-prompts) below
2. Copy its contents
3. Paste into any AI assistant with your project context attached

New here? Check the [examples/url-shortener](examples/url-shortener/) folder for sample outputs from every step.

> [!TIP]
> **Why PRD & RFC Driven Development?** This approach significantly improves AI collaboration by providing clear boundaries, reducing hallucinations, and ensuring consistent understanding between humans and AI. [Jump to full benefits](#benefits-of-prd--rfc-driven-development)

## Table of Contents
- [Benefits of PRD & RFC Driven Development](#benefits-of-prd--rfc-driven-development)
- [Available Prompts](#available-prompts)
- [Recommended Workflow](#recommended-workflow)
- [Examples](#examples)
- [How to Use](#how-to-use)
- [Compatibility](#compatibility)
- [Quick Tips](#quick-tips)
- [Contributing](#contributing)
- [License](#license)

## Benefits of PRD & RFC Driven Development

Following a structured PRD & RFC driven development approach offers significant advantages, especially when collaborating with AI tools:

<div align="center">
  <table>
    <tr>
      <td align="center"><b>Enhanced AI<br>Collaboration</b></td>
      <td align="center"><b>Improved<br>Development</b></td>
      <td align="center"><b>Business<br>Benefits</b></td>
      <td align="center"><b>AI-Specific<br>Advantages</b></td>
    </tr>
  </table>
</div>

### Enhanced AI Collaboration
- **Clearer Instructions**: Well-defined PRDs and RFCs provide AI with precise context, resulting in more accurate implementations
- **Reduced Hallucinations**: Structured documentation minimizes AI's tendency to fill in gaps with incorrect assumptions
- **Consistent Mental Model**: Both humans and AI work from the same documented understanding

### Improved Development Process
- **Boundary Setting**: Clearly defined scope prevents AI from implementing unwanted features
- **Incremental Verification**: Breaking work into RFCs allows validation at each step
- **Traceability**: Each implementation traces back to specific requirements
- **Reduced Rework**: Clear specifications minimize major revisions

### Business Benefits
- **Predictable Outcomes**: Structured approach leads to more predictable timelines and results
- **Knowledge Preservation**: Documentation persists even as team members or AI tools change
- **Stakeholder Alignment**: PRDs create shared understanding between business, technical teams, and AI
- **Faster Onboarding**: New team members or AI tools quickly understand goals and constraints

### AI-Specific Advantages
- **Context Window Optimization**: Focused RFCs help AI work within context window limitations
- **Targeted Expertise**: Different aspects can be directed to specialized AI models or prompts
- **Quality Control**: Structured documentation provides clear criteria for AI to self-evaluate

## Available Prompts

| Prompt | Description |
|--------|-------------|
| [01 Project Foundation](01-project-foundation-prompt.md) | Ask for one product description and generate starter project docs in `documentation/`, including `README.md`, `PRD.md`, `ARCHITECTURE.md`, `ROADMAP.md`, `DATA.md`, `EVAL.md`, and `API_SPEC.md` |
| [02 PRD Comprehensive Verification](02-prd-comprehensive-verification-prompt.md) | Verify and improve your PRD by identifying gaps and quality issues |
| [03 PRD to Features Extraction](03-prd-to-features-prompt.md) | Extract and organize features from your PRD |
| [04 PRD to Rules](04-prd-to-rules-prompt.md) | Generate technical guidelines and standards for development |
| [05 PRD to RFCs](05-prd-to-rfcs-prompt.md) | Break down your PRD into manageable implementation units |
| [06 Implementation Prompt](06-implementation-prompt.md) | Coordinate and implement assigned RFCs end to end with dependency-aware subagents |
| [07 Code Review](07-code-review-prompt.md) | Review all RFC implementations end to end with dependency-aware subagents and consolidated findings |
| [08 Testing Strategy](08-testing-strategy-prompt.md) | Generate comprehensive test plan from features and RFCs |
| [09 PRD Change Management](09-prd-change-management-prompt.md) | Manage changes to your PRD during development |
| [10 Master New Project](10-master-new-project-prompt.md) | One-shot Codex workflow that merges prompts 1-7 to create docs, RFCs, implementation, and review for a new project |
| [11 Master Product Update](11-master-product-update-prompt.md) | One-shot Codex workflow that merges prompts 1-7 for product updates using user instructions or `documentation/UPDATE.md` |
| [12 Master Codebase Remediation](12-master-codebase-remediation-prompt.md) | One-shot Codex workflow to read all docs in `documentation/`, audit the existing codebase, fix gaps, clean up stale paths, and harden validation until the implementation matches the docs |
| [13 Documentation Implementation Completion](13-documentation-implementation-completion-prompt.md) | Verify the current code against all docs in `documentation/`, build a gap ledger, complete missing or partial implementation, clean up stale paths, and validate the result |
| [14 Error Markdown Auto-Fix](14-error-md-auto-fix-prompt.md) | Read an error or failed-test markdown file such as `ERRORS_TO_FIX.md`, trace each failure to root cause, fix the code automatically, and rerun validations |

## Recommended Workflow

Run the prompts in numeric order. The numbered filenames below are the source of truth for workflow sequence. All project documentation created by the workflow should live inside a `documentation/` subfolder, not the repo root.

<div align="center">
  <pre>
  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
  │  Create  │   │  Verify  │   │ Extract  │   │  Create  │   │ Generate │   │Implement │   │  Code    │   │ Testing  │
  │   PRD    │──>│   PRD    │──>│ Features │──>│  Rules   │──>│   RFCs   │──>│   RFCs   │──>│  Review  │──>│ Strategy │
  └──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘
  </pre>
</div>

### Initial Development
1. **01 Project Foundation** - Use `01-project-foundation-prompt.md` to turn one short product description into the initial `documentation/` document set
2. **02 Verify PRD** - Use `02-prd-comprehensive-verification-prompt.md` to strengthen `documentation/PRD.md`
3. **03 Extract Features** - Use `03-prd-to-features-prompt.md` to create `documentation/FEATURES.md`
4. **04 Create Rules** - Use `04-prd-to-rules-prompt.md` to create `documentation/RULES.md`
5. **05 Generate RFCs** - Use `05-prd-to-rfcs-prompt.md` to create `documentation/RFCs/`, `documentation/RFCS.md`, and the shared implementation prompt copy
6. **06 Implement RFCs** - Use `06-implementation-prompt.md` to orchestrate dependency-aware RFC delivery using `documentation/` as the primary documentation source
7. **07 Code Review** - Use `07-code-review-prompt.md` to review the full RFC implementation chain in `documentation/` with dependency-aware subagents
8. **08 Testing Strategy** - Use `08-testing-strategy-prompt.md` to generate the project test plan from the docs in `documentation/`

### Managing Changes
When new requirements or changes arise during development:
1. **09 Analyze Changes** - Use `09-prd-change-management-prompt.md` to assess impact and integration strategy
2. **Update Documents** - Revise the affected files inside `documentation/` based on the analysis
3. **Continue Implementation** - Resume development with the updated documentation

## Master Prompts

If you want Codex to handle documentation, RFC generation, implementation, and review in a single run instead of step by step:

1. Use `10-master-new-project-prompt.md` for a new project from scratch, while still reusing any useful pre-existing docs or repo context
2. Use `11-master-product-update-prompt.md` for updates to an existing product, driven by direct user instructions or `documentation/UPDATE.md`
3. Use `12-master-codebase-remediation-prompt.md` to repair and harden an existing codebase against the full `documentation/` bundle
4. Use `13-documentation-implementation-completion-prompt.md` when you specifically want a docs-vs-code verification pass that completes whatever implementation is still missing and reports the evidence
5. Use `14-error-md-auto-fix-prompt.md` when you have a markdown error report, failed test summary, or `ERRORS_TO_FIX.md` file and want Codex to repair the code automatically

## Examples

The [examples/](examples/) folder contains complete sample outputs for a URL shortener project, demonstrating each step of the workflow:

- [PRD](examples/url-shortener/PRD.md) - Product Requirements Document
- [Features](examples/url-shortener/FEATURES.md) - Extracted features with MoSCoW prioritization
- [Rules](examples/url-shortener/RULES.md) - Development standards and guidelines
- [RFCs](examples/url-shortener/RFCs/) - Implementation units (3 RFCs)

Use these as a reference for what each prompt produces.

For actual project use, place the generated docs in a `documentation/` subfolder even if the bundled examples use a flatter layout.

## How to Use

1. Open the desired prompt file
2. Copy the entire contents
3. Paste into your AI assistant
4. For Prompt 1, give the AI a short description of the product you want to build
5. For later prompts, attach the relevant files from the `documentation/` folder created in earlier steps
   The default bundle is `documentation/README.md`, `documentation/PRD.md`, `documentation/ARCHITECTURE.md`, `documentation/ROADMAP.md`, `documentation/DATA.md`, `documentation/EVAL.md`, and `documentation/API_SPEC.md`, plus any later generated docs such as `FEATURES.md`, `RULES.md`, `RFCS.md`, and `RFCs/`
6. Let the AI process your request

## Compatibility

These prompts work with any modern LLM, including:
- **Claude** (Anthropic) - Claude 3.5, Claude 4.x
- **GPT-4 / ChatGPT** (OpenAI) - GPT-4, GPT-4o, GPT-4.5
- **Gemini** (Google) - Gemini 1.5, Gemini 2.x
- **Local models** - Llama, Mistral, etc. (with sufficient context windows)

They also work in AI-powered IDEs like **Cursor**, **Windsurf**, **Cline**, and **GitHub Copilot**.

## Quick Tips

- Provide complete documents when possible
- Keep all generated project docs inside a `documentation/` subfolder rather than the repo root
- For Prompt 1, keep your input simple: describe what you want to build in plain language
- Review and customize AI outputs before implementation
- Use the prompts in sequence for best results
- For complex projects, iterate through prompts as needed

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on submitting new prompts, quality standards, and testing approach.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<p align="center">Made with care for better product development with AI</p>
