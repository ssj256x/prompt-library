# AI Prompt Library

A curated collection of reusable prompt templates for research, software engineering, investing, learning, writing, and decision-making.

The goal of this repository is to treat prompts like software artifacts:

- Prompts are source code.
- Prompt versions are releases.
- Examples are test cases.
- Evaluations are benchmarks.
- Documentation explains design decisions and usage.

---

## Repository Structure

text ai-prompts/ │ ├── docs/ ├── finance/ ├── software-engineering/ ├── writing/ ├── research/ ├── templates/ ├── examples/ └── evaluations/ 

### Categories

| Category | Description |
|-----------|-------------|
| Finance | Equity research, trading, investing, portfolio analysis |
| Software Engineering | Architecture reviews, code reviews, system design |
| Research | Industry, technology, company, and competitor analysis |
| Writing | Blog posts, LinkedIn content, technical documentation |
| Learning | Structured learning and study prompts |
| Decision Support | Frameworks for evaluating alternatives and trade-offs |

---

## Design Principles

Every prompt in this repository should:

1. Be reusable.
2. Produce consistent outputs.
3. Minimize hallucinations.
4. Prefer evidence over speculation.
5. Clearly define objectives and evaluation criteria.
6. Include version history when prompts evolve significantly.

---

## Prompt Metadata

Prompts may include metadata similar to:

yaml --- title: Indian Equity Research version: 2.0 status: active tags:   - finance   - investing   - research requires:   - Web Search --- 

This helps track versions, capabilities, and dependencies.

---

## Versioning

Prompts are versioned rather than overwritten.

Example:

text finance/stocks/ ├── indian-equity-research-v1.md ├── indian-equity-research-v2.md └── indian-equity-research-v3.md 

The objective is to preserve historical iterations and learn from prompt evolution over time.

---

## Examples

Many prompts include companion examples showing:

- Example input
- Example output
- Expected structure
- Notes and observations

Examples help validate prompt quality and consistency across different models.

---

## Evaluations

The evaluations/ directory contains comparisons of prompt performance across different AI models.

Example:

text evaluations/ ├── chatgpt/ ├── claude/ ├── gemini/ └── perplexity/ 

The purpose is to understand:

- Which models perform best for specific domains.
- Where prompts require refinement.
- How output quality varies across providers.

---

## Contributing

This repository is maintained as a personal knowledge base and prompt engineering playground.

When adding a new prompt:

1. Define a clear objective.
2. Specify required data sources.
3. Add examples where possible.
4. Version major changes.
5. Document important assumptions.

---

## Disclaimer

Prompts in this repository are intended for educational and productivity purposes only.

Any finance, investing, legal, medical, or other specialized prompts should not be treated as professional advice. Always verify outputs independently and consult qualified professionals where appropriate.
