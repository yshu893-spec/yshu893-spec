# Yu Shu

MSc in Artificial Intelligence at the University of Auckland  
BSc in Computer Science and Technology from Southwest University  
China Scholarship Council scholarship recipient

I study how large language models and multimodal systems make decisions under incomplete evidence. My work combines controlled benchmark design, agent-based evaluation, reproducible experiment pipelines, and statistical analysis.

## Research interests

- Reliable LLM agents and structured decision protocols
- LLM-as-a-judge and multi-agent evaluation
- Evidence availability, uncertainty, and selective disclosure
- Multimodal generation evaluation and cross-image continuity
- Reproducible AI experiments and auditability

## Selected research

### Evidence availability bias in LLM candidate screening

A controlled study of whether LLMs confuse missing evidence with negative evidence in candidate-screening decisions.

- 3,120 API calls across paired interventions and robustness controls
- Four decision protocols, including criterion-level three-state reasoning
- Frozen prompts, deterministic transformations, JSON validation, resumable execution, and SHA-256 integrity checks
- Cluster bootstrap, Wilson intervals, Holm correction, drift checks, and error-mechanism analysis
- Reason-before-decision ordering increased correct deferral from 48.4% to 81.0% in the field-order control

**Repository:** [evidence-availability-bias-llm-screening](https://github.com/yshu893-spec/evidence-availability-bias-llm-screening)

### Ongoing research

- Multi-agent evaluation for continuity in sequential image generation
- Decomposed VLM judging for target correctness, entity persistence, character identity, spatial relations, narrative transition, and visual style

Details of work under anonymous review are intentionally withheld.

## Methods and tools

`Python` · `LLM/VLM evaluation` · `Multi-agent orchestration` · `Prompt versioning` · `JSON Schema` · `PySpark` · `Spark SQL` · `Bootstrap inference` · `Experiment audit trails` · `Git`

## Research principles

- Separate missing evidence from negative evidence.
- Prefer decomposed, inspectable judgments over opaque aggregate scores.
- Freeze prompts and data before large-scale evaluation.
- Preserve raw outputs, transformations, metadata, and validation records.
- Report uncertainty, limitations, and failure modes alongside headline results.

## Contact

For research discussion or collaboration, please open an issue in the relevant repository or contact me through GitHub.
