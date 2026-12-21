# Awesome Prompt Languages

A curated list of open source prompt languages, prompt file formats, LLM programming frameworks and structured generation tools, with the research behind them.

Most prompts start life as a string pasted into application code. That works until the prompt grows parameters, needs to run on more than one model, has to return data in a fixed shape, or is edited by someone who does not read the code. Prompt languages and file formats treat a prompt as a small program or document of its own: it has typed inputs, a declared output, a model configuration and a place in version control, and a tool can check it before any model sees it. This list collects those languages and formats, the frameworks that let you write LLM calls as ordinary functions, the libraries that constrain a model's output to a grammar or schema, and the papers that describe them.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" are projects by the maintainers of this list, and entries marked "(maintained by the list authors' affiliates)" come from organisations run by the same people; see [Disclosure](#disclosure).

## Contents

- [Prompt file formats and template languages](#prompt-file-formats-and-template-languages)
- [Prompt programming languages](#prompt-programming-languages)
- [Frameworks for writing LLM calls as code](#frameworks-for-writing-llm-calls-as-code)
- [Structured output and constrained generation](#structured-output-and-constrained-generation)
- [Prompt optimisation](#prompt-optimisation)
- [Research](#research)
- [Related lists](#related-lists)

## Prompt file formats and template languages

- [AIConfig](https://github.com/lastmile-ai/aiconfig) - Config-based format that stores prompts, models and parameters in a JSON or YAML file that an SDK can run.
- [Banks](https://github.com/masci/banks) - Python prompt template language based on Jinja for building prompt text and chat messages.
- [Dotprompt](https://github.com/google/dotprompt) - Google's executable prompt template file format, with YAML front matter and Handlebars templates, that is independent of language and model provider.
- [llmprogram](https://github.com/goodput-dev/llmprogram) - Python library for defining LLM programs in YAML with JSON-schema validated inputs and outputs and Jinja prompts (maintained by the list authors' affiliates).
- [POML](https://github.com/microsoft/poml) - Microsoft's Prompt Orchestration Markup Language, an HTML-like markup for structuring prompts with components, data and styling.
- [Priompt](https://github.com/anysphere/priompt) - JSX-based prompt design library that fits a prompt to a token budget by priority.
- [Prompt Poet](https://github.com/character-ai/prompt-poet) - Character.AI's YAML and Jinja2 prompt templating library for building dynamic prompts with little code.
- [promptel](https://github.com/agentskillspro/promptel) - Typed prompt file language with params, body and output schema that validates offline and runs on any model or exports a SKILL.md (maintained by the list authors).
- [PromptL](https://github.com/latitude-dev/promptl) - Templating language from Latitude designed for LLM prompts, with front matter configuration and message tags.
- [Prompty](https://github.com/microsoft/prompty) - Microsoft's `.prompty` file format and runtimes for Python, TypeScript, Rust and C#, for creating, running and evaluating prompts.

## Prompt programming languages

- [APPL](https://github.com/appl-team/appl) - Prompt programming language that embeds prompts in Python functions and runs LLM calls asynchronously.
- [BAML](https://github.com/BoundaryML/baml) - Domain-specific language for defining LLM functions with typed inputs and outputs, compiled to client code in several languages.
- [Guidance](https://github.com/guidance-ai/guidance) - Language for controlling LLM generation by interleaving prompts, constraints and Python control flow.
- [LMQL](https://github.com/eth-sri/lmql) - Query language for LLMs from ETH Zurich that combines prompts with constraints and scripting.
- [PDL](https://github.com/IBM/prompt-declaration-language) - IBM's Prompt Declaration Language, a YAML-based declarative language for prompt programs.
- [SGLang](https://github.com/sgl-project/sglang) - Serving framework for LLMs whose frontend language expresses structured multi-call generation programs.

## Frameworks for writing LLM calls as code

- [DSPy](https://github.com/stanfordnlp/dspy) - Stanford framework for programming language models with declarative signatures and modules that it can compile and optimise.
- [ell](https://github.com/MadcowD/ell) - Python library that treats prompts as versioned functions and records every call.
- [magentic](https://github.com/jackmpcollins/magentic) - Python library that turns decorated functions into LLM calls with typed return values.
- [Marvin](https://github.com/PrefectHQ/marvin) - Prefect's Python library for running typed AI tasks and extracting structured data with LLMs.
- [Mirascope](https://github.com/Mirascope/mirascope) - Python toolkit for writing LLM calls as decorated functions with typed prompts and responses.
- [Prompt flow](https://github.com/microsoft/promptflow) - Microsoft's tools for building LLM apps as flows of prompts and code, with testing and evaluation.
- [Semantic Kernel](https://github.com/microsoft/semantic-kernel) - Microsoft SDK for integrating LLMs into applications, with prompt template languages including Handlebars and Liquid.
- [TypeChat](https://github.com/microsoft/TypeChat) - Microsoft library that uses TypeScript or Python types as the schema for natural-language interfaces.

## Structured output and constrained generation

- [Instructor](https://github.com/567-labs/instructor) - Library for getting validated structured outputs from LLMs using Pydantic and other schema types.
- [llguidance](https://github.com/guidance-ai/llguidance) - Rust library for fast constrained decoding against context-free grammars and JSON schemas.
- [LM Format Enforcer](https://github.com/noamgat/lm-format-enforcer) - Library that enforces a JSON schema or regular expression on a language model's output during generation.
- [Outlines](https://github.com/dottxt-ai/outlines) - Library for structured generation that constrains model output to JSON schemas, regular expressions and grammars.
- [Outlines Core](https://github.com/dottxt-ai/outlines-core) - Rust core of Outlines that compiles JSON schemas and regular expressions into the index used for structured generation.
- [XGrammar](https://github.com/mlc-ai/xgrammar) - Engine for fast, portable grammar-constrained generation used by several inference servers.

## Prompt optimisation

- [route-switch](https://github.com/goodput-dev/route-switch) - OpenAI-compatible LLM router with MIPROv2 prompt optimisation and a prompt registry (maintained by the list authors' affiliates).
- [SAMMO](https://github.com/microsoft/sammo) - Microsoft library for structure-aware, multi-objective optimisation of prompt programs.
- [TextGrad](https://github.com/zou-group/textgrad) - Framework that optimises prompts and other text by back-propagating LLM feedback as textual gradients.

## Research

- [APPL: A Prompt Programming Language for Harmonious Integration of Programs and Large Language Model Prompts](https://arxiv.org/abs/2406.13161) - Paper (2024) introducing the APPL language.
- [DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines](https://arxiv.org/abs/2310.03714) - Paper (2023) introducing DSPy's programming model and compiler.
- [Efficient Guided Generation for Large Language Models](https://arxiv.org/abs/2307.09702) - Paper (2023) describing the finite-state approach to constrained generation behind Outlines.
- [PDL: A Declarative Prompt Programming Language](https://arxiv.org/abs/2410.19135) - Paper (2024) introducing IBM's Prompt Declaration Language.
- [Prompt Orchestration Markup Language](https://arxiv.org/abs/2508.13948) - Paper (2025) introducing POML.
- [Prompting Is Programming: A Query Language for Large Language Models](https://arxiv.org/abs/2212.06094) - Paper (PLDI 2023) introducing LMQL.
- [SGLang: Efficient Execution of Structured Language Model Programs](https://arxiv.org/abs/2312.07104) - Paper (2023) describing the SGLang frontend language and runtime.
- [TextGrad: Automatic "Differentiation" via Text](https://arxiv.org/abs/2406.07496) - Paper (2024) introducing optimisation with textual gradients.

## Related lists

- [awesome-agent-instructions](https://github.com/agentskillspro/awesome-agent-instructions) - Formats, tools and research for AGENTS.md, CLAUDE.md and other agent instruction files (maintained by the list authors).
- [awesome-agent-skill-tooling](https://github.com/agentskillspro/awesome-agent-skill-tooling) - Tools for building, checking and distributing Agent Skills (maintained by the list authors).
- [awesome-llm-testing](https://github.com/goodput-dev/awesome-llm-testing) - Tools for testing LLM applications (maintained by the list authors' affiliates).
- [Awesome-Prompt-Engineering](https://github.com/promptslab/Awesome-Prompt-Engineering) - Resources, papers and tools for prompt engineering.

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by agentskillspro, which also maintains this list. Entries marked "(maintained by the list authors' affiliates)" are maintained by other organisations run by the same people. All of them are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
