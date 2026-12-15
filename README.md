# Awesome AI Switzerland

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Suggestions welcome](https://img.shields.io/badge/suggestions-welcome-brightgreen)](https://github.com/rnckp/awesome-ai-switzerland/issues/new)
[![License: CC0](https://img.shields.io/badge/license-CC0-blue)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/rnckp/awesome-ai-switzerland.svg)](https://github.com/rnckp/awesome-ai-switzerland)
[![Last commit](https://img.shields.io/github/last-commit/rnckp/awesome-ai-switzerland)](https://github.com/rnckp/awesome-ai-switzerland/commits/main/)

A curated guide to [Apertus](https://www.apertus-ai.org/), the open multilingual model family from the [Swiss AI Initiative](https://www.swiss-ai.org/), developed by EPFL, ETH Zurich, and CSCS. Official models, reproducibility resources, tools, integrations, and community projects.

> Independent, community-maintained list; not affiliated with, sponsored by, or endorsed by Apertus or its institutions. “Official” denotes resources from the Apertus team or Swiss AI.

**Last full ecosystem review and list audit: November 27, 2026.**

Related Swiss guides: [open data sources and tools](https://github.com/rnckp/awesome-ogd-switzerland) and [legal sources, datasets and tools](https://github.com/rnckp/awesome-open-legal-switzerland).

<details>
<summary><strong>Table of Contents</strong></summary>

<ul>
  <li><a href="#start-here">Start here</a></li>
  <li><a href="#official-sites-and-documentation">Official sites and documentation</a></li>
  <li><a href="#official-models">Official models</a></li>
  <li><a href="#official-code-and-training-infrastructure">Official code and training infrastructure</a></li>
  <li><a href="#datasets-and-transparency">Datasets and transparency</a></li>
  <li><a href="#research-and-evaluation">Research and evaluation</a></li>
  <li><a href="#local-inference-and-serving">Local inference and serving</a></li>
  <li><a href="#community-quantizations-and-derivatives">Community quantizations and derivatives</a></li>
  <li><a href="#hosted-apis-and-cloud-deployment">Hosted APIs and cloud deployment</a></li>
  <li><a href="#applications-and-integrations">Applications and integrations</a></li>
  <li><a href="#hack-apertus-projects">Hack Apertus projects</a></li>
  <li><a href="#community-and-contributing">Community and contributing</a></li>
</ul>

</details>

## Start here

- **Try chat:** [Public AI](https://publicai.co/) or the official [Apertus Mini WebGPU demo](https://huggingface.co/spaces/swiss-ai/apertus-mini-webgpu).
- **Download models:** [Swiss AI on Hugging Face](https://huggingface.co/swiss-ai) and the [model guide below](#official-models).
- **Run locally:** [Quickstart](https://apertus-ai.org/docs/quickstart/) and [local inference options](#local-inference-and-serving).
- **Build an application:** [Hosted APIs](#hosted-apis-and-cloud-deployment), [integration examples](#applications-and-integrations), and [fine-tuning recipes](https://github.com/swiss-ai/apertus-finetuning-recipes).
- **Study or reproduce:** [1.5 technical report](https://arxiv.org/abs/2610.15542), [training code](https://github.com/swiss-ai/pretrain-code), and [data reconstruction](https://github.com/swiss-ai/pretrain-data).

## Official sites and documentation

- [Apertus website](https://www.apertus-ai.org/) — Project home; [about and roadmap](https://apertus-ai.org/pages/about/) cover its mission, background, and plans.
- [Swiss AI Initiative](https://www.swiss-ai.org/) — Parent initiative; [ETH AI Center](https://ai.ethz.ch/about-us.html), [EPFL AI Center](https://ai.epfl.ch/), and [CSCS](https://www.cscs.ch/) are the institutional homes.
- [Documentation hub](https://apertus-ai.org/pages/documentation/) — Downloads, technical resources, and policies; start with the [overview](https://apertus-ai.org/docs/overview/) and [FAQ](https://apertus-ai.org/docs/faq/).
- [Provider directory](https://apertus-ai.org/pages/get-started/) and [community showcase](https://apertus-ai.org/pages/get-showcase/) — Officially listed services and applications.
- [GitHub organization](https://github.com/swiss-ai) — Authoritative code index; includes other Swiss AI research alongside Apertus.
- [Hugging Face organization](https://huggingface.co/swiss-ai) — Authoritative models, datasets, collections, and demos.
- [News](https://apertus-ai.org/news/) and [newsletter](https://apertus-ai.org/subscribe/) — Updates, including [Apertus 1.5](https://apertus-ai.org/articles/2026-07-apertus-1-5/), the [October 2026 release notes](https://huggingface.co/blog/swiss-ai/apertus-v15-release-notes), and the [September 2026 ecosystem review](https://apertus-ai.org/articles/2026-09-apertus-1-5-ga/).
- [Apertus Charter](https://apertus-ai.org/pages/charter/) — Published behavioral principles.
- [Legal documentation](https://github.com/swiss-ai/apertus-legal) — Versioned licenses, usage and privacy policies, EU public summaries, and codes of practice; companion [licensing](https://apertus-ai.org/docs/tech/licensing/) and [safety](https://apertus-ai.org/docs/tech/safety/) guides.
- [Website source](https://github.com/swiss-ai/www-apertus) — Contribute fixes to the website and documentation.

## Official models

Use each model card for capabilities, access conditions, and installation instructions. Base checkpoints are intended for completion or further training; Instruct checkpoints are adapted for conversation.

| Family                               | Official weights                                                                                                                                                                                                                                                                                                              | Purpose                                                                                                |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **Apertus 1.5**                      | [8B](https://huggingface.co/swiss-ai/Apertus-v1.5-8B) · [70B](https://huggingface.co/swiss-ai/Apertus-v1.5-70B) · [collection](https://huggingface.co/collections/swiss-ai/apertus-v15)                                                                                                                                       | Text and image input, experimental audio input, optional thinking; up to 262,144 tokens. Text output.  |
| **1.5 — long-context base**          | [8B](https://huggingface.co/swiss-ai/Apertus-v1.5-8B-base) · [70B](https://huggingface.co/swiss-ai/Apertus-v1.5-70B-base)                                                                                                                                                                                                     | Pretraining checkpoints for completion or further training; no chat template.                          |
| **1.5 — intermediate post-training** | [8B SFT](https://huggingface.co/swiss-ai/Apertus-v1.5-8B-SFT) · [70B SFT](https://huggingface.co/swiss-ai/Apertus-v1.5-70B-SFT) · [8B RL](https://huggingface.co/swiss-ai/Apertus-v1.5-8B-RL) · [70B RL](https://huggingface.co/swiss-ai/Apertus-v1.5-70B-RL) · [8B DPO](https://huggingface.co/swiss-ai/Apertus-v1.5-8B-DPO) | Training-stage checkpoints for studying behavior changes; access conditions and pinned runtimes apply. |
| **1.1 Mini — base**                  | [0.5B](https://huggingface.co/swiss-ai/Apertus-v1.1-0.5B) · [1.5B](https://huggingface.co/swiss-ai/Apertus-v1.1-1.5B) · [4B](https://huggingface.co/swiss-ai/Apertus-v1.1-4B)                                                                                                                                                 | Smaller distilled text models.                                                                         |
| **1.1 Mini — Instruct**              | [0.5B](https://huggingface.co/swiss-ai/Apertus-v1.1-0.5B-Instruct) · [1.5B](https://huggingface.co/swiss-ai/Apertus-v1.1-1.5B-Instruct) · [4B](https://huggingface.co/swiss-ai/Apertus-v1.1-4B-Instruct)                                                                                                                      | Compact conversational models.                                                                         |
| **1.1 Mini — quantized**             | [Collection](https://huggingface.co/collections/swiss-ai/apertus-mini) · [vLLM NVFP4A16 1.5B](https://huggingface.co/swiss-ai/Apertus-v1.1-1.5B-Instruct-vLLM-NVFP4A16)                                                                                                                                                       | Official MLX INT3/INT4/INT6 variants at all three sizes, plus the vLLM build.                          |
| **1.0 — base**                       | [8B](https://huggingface.co/swiss-ai/Apertus-8B-2509) · [70B](https://huggingface.co/swiss-ai/Apertus-70B-2509)                                                                                                                                                                                                               | Original September 2025 text checkpoints.                                                              |
| **1.0 — Instruct**                   | [8B](https://huggingface.co/swiss-ai/Apertus-8B-Instruct-2509) · [70B](https://huggingface.co/swiss-ai/Apertus-70B-Instruct-2509) · [collection](https://huggingface.co/collections/swiss-ai/apertus-v1)                                                                                                                      | Original chat models; 65,536-token context.                                                            |

Supporting models: [pretraining toxicity classifier](https://huggingface.co/swiss-ai/apertus-pretrain-toxicity) and [WavTokenizer checkpoint](https://huggingface.co/swiss-ai/wavtokenizer-large-unify-40token).

**Version matters:** The official 1.5 weights require accepting access conditions. Transformers 5.24 introduces native support. Follow the [1.5 model card](https://huggingface.co/swiss-ai/Apertus-v1.5-8B#how-to-use) for the pinned vLLM build and use non-thinking mode for tool calling.

## Official code and training infrastructure

### Training and data preparation

- [pretrain-code](https://github.com/swiss-ai/pretrain-code) and [Megatron-LM](https://github.com/swiss-ai/Megatron-LM) — 1.5 pretraining, context-extension and SFT launch scripts, and the underlying distributed training fork.
- [pretrain-data](https://github.com/swiss-ai/pretrain-data) — Reconstruct the pretraining corpus from its sources.
- [posttraining](https://github.com/swiss-ai/posttraining) — Supervised fine-tuning and alignment experiments.
- [LongContextQA](https://github.com/swiss-ai/LongContextQA) — Synthetic long-context retrieval, word-counting and document-ordering tasks used in Apertus 1.5 training.
- [verl](https://github.com/swiss-ai/verl) and [verl-recipe](https://github.com/swiss-ai/verl-recipe) — Swiss AI forks used for Apertus 1.5 reinforcement learning with verifiable rewards.
- [self-distillation](https://github.com/swiss-ai/self-distillation) — Self-distillation policy optimization code used for the 1.5 8B charter-alignment stage.
- [posttraining-data](https://github.com/swiss-ai/posttraining-data) — Download, standardize, filter, decontaminate, and mix post-training data.
- [apertus-finetuning-recipes](https://github.com/swiss-ai/apertus-finetuning-recipes) — Full-parameter and LoRA recipes using Transformers, TRL, and Accelerate; [walkthrough](https://apertus-ai.org/docs/tech/fine-tuning/) targets the original 8B/70B models.
- [multimodal-data](https://github.com/swiss-ai/multimodal-data) — Apertus 1.5 image/audio preparation, including a [dataset inventory](https://github.com/swiss-ai/multimodal-data/blob/main/datasets/DATASETS.md).
- [robots-txt-compliance](https://github.com/swiss-ai/robots-txt-compliance) — Web-data filtering and URL-checking tooling; [research site](https://data-compliance.github.io/).
- [llm-pretrain-data-toxicity-removal](https://github.com/swiss-ai/llm-pretrain-data-toxicity-removal) — Pretraining toxicity filtering.
- [pretraining-safety-annotation](https://github.com/swiss-ai/pretraining-safety-annotation) — Charter-guided data annotation pipeline.
- [audio-preprocessing](https://github.com/swiss-ai/audio-preprocessing) and [data-PDF-pipeline](https://github.com/swiss-ai/data-PDF-pipeline) — Speech processing and PDF corpus extraction tools.
- [Swiss-AI-Romansh-Scripts](https://github.com/swiss-ai/Swiss-AI-Romansh-Scripts) — Romansh pretraining and SFT corpus preparation for Apertus v1.
- [qat-suite](https://github.com/swiss-ai/qat-suite) — Distillation and quantization-aware training associated with Apertus Mini.

### Tokenization, conversion, and deployment

- [apertus-format](https://github.com/swiss-ai/apertus-format) — Chat-format library, [specification](https://github.com/swiss-ai/apertus-format/blob/main/docs/format.md), and examples.
- [Apertus 2 message format and profile](https://github.com/swiss-ai/apertus-2-format-spec-proposal) — Draft specification covering message structure, roles, and tool interaction for Apertus 2. The profile is under development.
- [apertus-omni-tokenizer](https://github.com/swiss-ai/apertus-omni-tokenizer) — Canonical 1.5 tokenizer construction and chat templates.
- [apertus-audio-tokenizer](https://github.com/swiss-ai/apertus-audio-tokenizer) and [WavTokenizer](https://github.com/swiss-ai/WavTokenizer) — Audio-tokenizer wrapper and underlying fork.
- [hfconverter](https://github.com/swiss-ai/hfconverter) — Megatron-to-Hugging-Face checkpoint conversion and consistency checks.
- [model-launch](https://github.com/swiss-ai/model-launch) — Alps model-launch CLI and official [1.5 inference Dockerfile](https://github.com/swiss-ai/model-launch/blob/main/images/vllm_apertus_1.5_release/Dockerfile).
- [serving-api](https://github.com/swiss-ai/serving-api) and [llm-proxy](https://github.com/swiss-ai/llm-proxy) — Swiss AI serving frontend, API proxy, and access-control infrastructure.
- [OpenTela](https://github.com/swiss-ai/OpenTela) — Distributed compute orchestration used by Swiss AI serving; [upstream project](https://github.com/eth-easl/OpenTela).
- [gh200-wheels](https://github.com/swiss-ai/gh200-wheels) — Wheels and images for NVIDIA Grace Hopper hardware.
- [model-compatibility-suite](https://github.com/swiss-ai/model-compatibility-suite) — Endpoint conformance and capability checks.

## Datasets and transparency

[All Swiss AI datasets](https://huggingface.co/swiss-ai/datasets) is the live catalog. Dataset licenses and access conditions vary; model licensing does not replace them.

- [Data transparency archive](https://github.com/swiss-ai/apertus-data-transparency) — Versioned training-dataset catalog with modalities, licenses, versions and processing metadata.
- **Web filtering:** [FineWeb tags](https://huggingface.co/datasets/swiss-ai/fineweb-compliant-tag), [FineWeb-2 tags](https://huggingface.co/datasets/swiss-ai/fineweb-2-compliant-tag), and [FineWeb-Edu tags](https://huggingface.co/datasets/swiss-ai/fineweb-edu-compliant-tag).
- **Robots.txt artifacts:** [English blocked domains](https://huggingface.co/datasets/swiss-ai/robots-txt-blocked-domains-english), [multilingual blocked domains](https://huggingface.co/datasets/swiss-ai/robots-txt-blocked-domains-multilingual), and [compressed files](https://huggingface.co/datasets/swiss-ai/fineweb-robots-txt-files-compressed).
- **Swiss language corpora:** [Swiss pretraining](https://huggingface.co/datasets/swiss-ai/apertus-pretrain-swiss), [Romansh pretraining](https://huggingface.co/datasets/swiss-ai/apertus-pretrain-romansh), [Romansh post-training](https://huggingface.co/datasets/swiss-ai/apertus-posttrain-romansh), and [backtranslated Romansh SFT](https://huggingface.co/datasets/swiss-ai/apertus-pretrain-romansh-backtranslated-sft).
- [Romansh language-identification corpus](https://huggingface.co/datasets/jvamvas/apertus-pretrain-romansh-langid) — Romansh-only extract of the backtranslated Apertus SFT corpus for language identification. CC BY 4.0.
- **Text pretraining research:** [processed Project Gutenberg](https://huggingface.co/datasets/swiss-ai/project_gutenberg_preprocessed) and [poison/canary data](https://huggingface.co/datasets/swiss-ai/apertus-pretrain-poisonandcanaries).
- **Post-training:** [SFT mixture](https://huggingface.co/datasets/swiss-ai/apertus-sft-mixture), [Africa SFT](https://huggingface.co/datasets/swiss-ai/africa-sft), and [Africa preferences](https://huggingface.co/datasets/swiss-ai/africa-preferences).
- **1.5 post-training releases:** [Text SFT mix](https://huggingface.co/datasets/swiss-ai/Apertus-v1.5-SFT-mix), [annotated preference pool](https://huggingface.co/datasets/swiss-ai/Apertus-v1.5-Preference-Pool), and [DPO training pairs](https://huggingface.co/datasets/swiss-ai/Apertus-v1.5-Preference-Data).
- **1.5 multimodal post-training:** [Vocalized SFT](https://huggingface.co/datasets/swiss-ai/Apertus-v1.5-Vocalized-SFT) pairs synthesized user speech with text replies. [LNQA Recap](https://huggingface.co/datasets/swiss-ai/Apertus-v1.5-LNQA-Recap) pairs images and original questions with regenerated answers. The speech compilation is ODC-BY and the visual dataset is published under CC BY 4.0. Upstream text and images retain their own terms.
- **Instruction following:** [verified SFT](https://huggingface.co/datasets/swiss-ai/if-sft-verified-singleturn-all), [RL prompts](https://huggingface.co/datasets/swiss-ai/if-rl-singleturn-prompts), and [hard RL prompts](https://huggingface.co/datasets/swiss-ai/if-rl-singleturn-hard-prompts).
- **Multimodal source collections:** [NASA](https://huggingface.co/datasets/swiss-ai/nasa), [Our World in Data](https://huggingface.co/datasets/swiss-ai/owid), [Smithsonian](https://huggingface.co/datasets/swiss-ai/smithsonian), and [swisstopo](https://huggingface.co/datasets/swiss-ai/swisstopo).
- **Evaluation datasets:** [mLogiQA](https://huggingface.co/datasets/swiss-ai/mlogiqa), [MathQA](https://huggingface.co/datasets/swiss-ai/math_qa), [BLEnD sample](https://huggingface.co/datasets/swiss-ai/blend-sample), and [HalluLens](https://huggingface.co/datasets/swiss-ai/hallulens).
- **Safety evaluation artifacts:** [HarmBench](https://huggingface.co/datasets/swiss-ai/harmbench), [copyright classifier hashes](https://huggingface.co/datasets/swiss-ai/harmbench_copyright_classifier_hashes), [RealToxicityPrompts](https://huggingface.co/datasets/swiss-ai/realtoxicityprompts), and [PolygloToxicityPrompts](https://huggingface.co/datasets/swiss-ai/polyglotoxicityprompts).

### Corpus inspection tools

- [data-indexing](https://github.com/swiss-ai/data-indexing) and [dataset-browser](https://github.com/swiss-ai/dataset-browser) — Corpus search and local data inspection; infrastructure access may be required.
- [HEVS pretraining-data indexing](https://github.com/Reliable-Information-Lab-HEVS/apertus-pretraining-data-indexing) — Community detokenization, Elasticsearch indexing, and corpus inspection tools.

## Research and evaluation

### Papers and technical sources

- [Apertus technical report](https://arxiv.org/abs/2509.14233) — Original architecture, training, data, and evaluations; [report repository](https://github.com/swiss-ai/apertus-tech-report).
- [Apertus 1.5 technical report](https://arxiv.org/abs/2610.15542) — Multimodal continued pretraining, reasoning, post-training stages, ablations and evaluations; companion [release overview](https://apertus-ai.org/articles/2026-07-apertus-1-5/).
- [Apertus Mini: distillation and quantization](https://arxiv.org/abs/2605.29128) — Smaller-model family and compression methods.
- [Training Apertus on Alps](https://arxiv.org/abs/2604.12973) — HPC engineering and distributed-training lessons.
- [Multilingual confidentiality evaluation of Apertus 1.5](https://arxiv.org/abs/2611.32710) — Independent preprint comparing 8B and 70B, their post-training checkpoints and five other model families across six languages. Uses synthetic records and evaluates final answers and reasoning traces.
- [Web crawling opt-outs](https://arxiv.org/abs/2504.06219) — Measuring the effect of respecting data-source exclusions.
- [Positional fragility and memorization](https://arxiv.org/abs/2505.13171) — Memorization analysis; [Apertus reproduction code](https://github.com/swiss-ai/apertus-memorization).
- [xIELU activation](https://arxiv.org/abs/2411.13010) and [AdEMAMix optimizer](https://arxiv.org/abs/2409.03137) — Core architectural and optimization ingredients.
- [INCLUDE](https://arxiv.org/abs/2411.19799) and [Global MMLU](https://arxiv.org/abs/2412.03304) — Multilingual evaluation references.
- [Parity-aware BPE](https://arxiv.org/abs/2508.04796) — Cross-language tokenization research; [code](https://github.com/swiss-ai/parity-aware-bpe).
- [Research library](https://apertus-ai.org/pages/research/) and [Zotero group](https://www.zotero.org/groups/6385576/apertus) — Papers and supporting literature on data, optimization, safety, and serving.

### Research projects

- [Who Gets Help First?](https://github.com/uomoathens/who-gets-help-first) — Counterfactual flood-response decision audit in Greek, French and English, with recorded Apertus 1.0 8B and comparison-model runs, controls and analysis. MIT code; study results are provisional and synthetic scenarios were not validated by emergency services.
- [MSafeTemp](https://github.com/swiss-ai/msafetemp) — Multilingual safety-data augmentation, evaluation and Apertus training recipes, with a [60-language dataset](https://huggingface.co/datasets/swiss-ai/MSafeTemp) and [paper](https://arxiv.org/abs/2610.40516). MIT code and Apache-2.0 dataset.
- [PersonaFactory](https://github.com/swiss-ai/personafactory) — Swiss AI research on rewriting conversations using synthetic personas, with Apertus 1.5 8B fine-tuning recipes and evaluation. MIT code. The [dataset](https://huggingface.co/datasets/swiss-ai/PersonaFactory) is released under Apache-2.0 and upstream chat sources retain their terms.
- [Forking Paths / Rozcestí](https://github.com/josefslerka/forking-paths) — Local research workbench for token probabilities, surprisal, context comparisons and model interventions, with Apertus and EuroLLM backends. Apache-2.0. Demo values are synthetic and optional calibrated addons are not bundled.
- [ONWARD degeneration probes](https://github.com/swiss-ai/degeneration-probe) — Degeneration-onset datasets, hidden-state probes and false-alarm evaluation for original Apertus 8B Instruct and comparison models; [released probes](https://huggingface.co/collections/marcodene/onward-degeneration-probes). Research tooling, not a validated deployment safeguard.
- [SFT Data Scorer](https://github.com/aebelge/sftdashboard) — Dataset inspection, annotation and score-based selection dashboard with Apertus 1.5 dataset/scoring adapters. Research prototype; default scores are synthetic fixtures. MIT.
- [apertus-probes](https://github.com/swiss-ai/apertus-probes) — Hallucination probes and activation analysis.
- [apertus-translate](https://github.com/swiss-ai/apertus-translate) — Translation experiments and human-evaluation annotations.
- [vocab-reduction](https://github.com/swiss-ai/vocab-reduction) — Vocabulary-size optimization for training and inference.
- [prune-apertus-lm-head](https://github.com/swiss-ai/prune-apertus-lm-head) — 1.5 output-head conversion while retaining multimodal input token IDs.
- [Apertus RAG evaluation](https://github.com/swiss-ai/ml4science-apertus-rag-evaluation) — Research comparing retrieval, chunking, and reranking strategies.
- [Apertus speculative decoding](https://github.com/swiss-ai/apertus-speculative-decoding) — Swiss AI semester research project comparing Apertus 1.5 draft-model, n-gram and EAGLE decoding on CSCS Clariden, with streaming benchmarks and correctness controls; experimental, with pinned runtimes and target-specific heads. Apache-2.0 declared in package metadata.
- [apertus-tokenizer-development](https://github.com/swiss-ai/apertus-tokenizer-development) — Preliminary next-generation tokenizer research; not a released Apertus 2 model.

### Evaluation tools and results

- [Official evaluation guide](https://apertus-ai.org/docs/tech/evaluation/) — Benchmark entry point.
- [evals](https://github.com/swiss-ai/evals) and [evals-post-train](https://github.com/swiss-ai/evals-post-train) — Evaluation launchers and 1.5 post-training benchmark pipeline.
- [lm-evaluation-harness](https://github.com/swiss-ai/lm-evaluation-harness), [lighteval](https://github.com/swiss-ai/lighteval), and [MLLM-eval-suite](https://github.com/swiss-ai/MLLM-eval-suite) — Swiss AI evaluation forks and multimodal orchestration.
- [Evaluation dashboard source](https://github.com/swiss-ai/apertus-eval-dashboard) — Visualize results from Weights & Biases.
- [Charter alignment benchmark](https://github.com/swiss-ai/swiss-ai-charter-alignment-benchmark) — Research scaffold for measuring adherence to charter articles.
- [SwissLegalEvals](https://github.com/JoelNiklaus/SwissLegalEvals) — Independent Swiss legal benchmarks and [2026 Apertus comparison](https://github.com/JoelNiklaus/SwissLegalEvals/blob/main/blog/swiss-legal-evals-2026.md).
- [DS-NLP Lab: Apertus 1.5 8B evaluation](https://nlp-lab.ai/en/news/llm-benchmark-evaluation-apertus-1-5-8b/) — Independent write-up; [earlier 8B result files](https://github.com/unisg-ics-dsnlp/Apertus8B-Instruct-Benchmark-Results).
- [Catalan local-model evaluation](https://github.com/lesantipodes/avaluacio-catala-local/tree/main/clam) — Softcatalà benchmark results for a Q8_0 build of the original Apertus 8B Instruct and comparison models. Apache-2.0 scripts. Quantization and hardware differ from Softcatalà’s published runs.
- [OpenEuroLLM hallucination benchmark](https://github.com/OpenEuroLLM/oellm-hallucination) — Multilingual questions about real and invented entities, with comparison results for Apertus 8B Instruct. Apache-2.0 code and CC-BY-4.0 benchmark questions.
- [GuideLLM](https://vllm-project.github.io/guidellm/main/) — Serving-load benchmarking tool used in the official ecosystem review.

## Local inference and serving

| Tool                     | Apertus resources                                                                                                                                                                                                                                                           | Notes                                                                                |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Transformers             | [Official guide](https://apertus-ai.org/docs/guides/transformers/) · [1.0 docs](https://huggingface.co/docs/transformers/model_doc/apertus) · [1.5 docs](https://huggingface.co/docs/transformers/en/model_doc/apertus1p5) · [Swiss AI fork](https://github.com/swiss-ai/transformers) | [v5.24.0](https://github.com/huggingface/transformers/releases/tag/v5.24.0) introduces native 1.5 text, image and audio input with text output. |
| vLLM                     | [Official guide](https://apertus-ai.org/docs/guides/vllm/) · [1.5 instructions](https://huggingface.co/swiss-ai/Apertus-v1.5-70B#how-to-use) · [Swiss AI fork](https://github.com/swiss-ai/vllm) · [upstream PR](https://github.com/vllm-project/vllm/pull/50496) | The 1.5 upstream PR remains open. Use the model card’s pinned builds, parsers and containers.                   |
| SGLang                   | [Official guide](https://apertus-ai.org/docs/guides/sglang/) · [Swiss AI fork](https://github.com/swiss-ai/sglang) · [sglang-apertus](https://github.com/swiss-ai/sglang-apertus) · [Scratchpad](https://github.com/swiss-ai/Scratchpad)                                    | Original-model examples; 1.5 integration remains work in progress.                   |
| llama.cpp                | [Upstream](https://github.com/ggml-org/llama.cpp) · [experimental 1.5 branch](https://github.com/MichelRosselli/llama.cpp/tree/model/apertus-v1.5) · [maintainer discussion](https://huggingface.co/swiss-ai/Apertus-v1.5-8B/discussions/6)                                 | Experimental full 1.5 support: author-tested 8B; 70B unvalidated.                    |
| Ollama                   | [Official guide](https://apertus-ai.org/docs/user/ollama/) · [1.0 package](https://ollama.com/MichelRosselli/apertus) · [Mini package](https://ollama.com/MichelRosselli/apertus-v1.1)                                                                                      | Community-maintained packages.                                                       |
| LM Studio                | [Official guide](https://apertus-ai.org/docs/user/lmstudio/)                                                                                                                                                                                                                | Desktop UI for compatible local builds.                                              |
| Llamafile                | [Official guide](https://apertus-ai.org/docs/user/llamafile/)                                                                                                                                                                                                               | Package compatible GGUF models as executables.                                       |
| Open WebUI               | [Official guide](https://apertus-ai.org/docs/user/openwebui/)                                                                                                                                                                                                               | Chat frontend for local or hosted inference.                                         |
| MLX                      | [Official Mini collection](https://huggingface.co/collections/swiss-ai/apertus-mini) · [community 1.0 8B BF16](https://huggingface.co/mlx-community/Apertus-8B-Instruct-2509-bf16) · [1.5 builds below](#alternative-formats)                                               | Apple Silicon inference; full multimodal 1.5 requires an experimental mlx-vlm build. |
| Transformers.js / WebGPU | [Mini demo and source](https://huggingface.co/spaces/swiss-ai/apertus-mini-webgpu)                                                                                                                                                                                          | Browser-local inference with converted Mini weights.                                 |

- [EAGLE-3 for Apertus 1.5 70B](https://github.com/ninabot-ch/apertus-eagle3) — Pinned vLLM patch helper and measurement scripts for a [gated draft head](https://huggingface.co/ninabot/Apertus-v1.5-70B-EAGLE3). Apache-2.0. Experimental W4A16/TP4 setup, with a head trained on a fine-tune and small reported measurement samples.
- [Apertus on Axelera Metis](https://github.com/ichalkiad/apertus-axscript-edge) — Experimental text-only Apertus 1.5 8B port for the Metis NPU using AxScript and Voyager SDK 1.9.0. Apache-2.0 port code. The author reports running it at a 1,024-token context on one chip.

## Community quantizations and derivatives

### Alternative formats

- **1.5 text-only 8B:** [Andreas Martin's Transformers conversion](https://huggingface.co/andreasmartin/apertus-v1.5-8b-text), [Q8_0 GGUF](https://huggingface.co/andreasmartin/apertus-v1.5-8b-text-Q8_0-GGUF), [Colby Q4_K_M GGUF](https://huggingface.co/Colby/apertus-v1.5-8b-text-Q4_K_M-GGUF), and [m1rkocasu 4-bit DWQ MLX](https://huggingface.co/m1rkocasu/Apertus-v1.5-8B-text-MLX-4bit-DWQ) — Omit image/audio input. The Transformers conversion needs 4.56+ without a custom fork or remote code; access conditions apply.
- [Apertus Local 1.5 8B GGUF](https://huggingface.co/faruk-zahiragic/Apertus-v1.5-8B-GGUF) — Apache-2.0 Q4_K_M language weights and separate F32 image/audio encoders for a pinned experimental llama.cpp fork. [Conversion code and reported tests](https://github.com/FarukZahiragic/apertus-local).
- **OnPrem AI 1.5:** [8B FP8](https://huggingface.co/onprem-ai/Apertus-v1.5-8B-FP8), [70B FP8](https://huggingface.co/onprem-ai/Apertus-v1.5-70B-FP8), and [70B NVFP4](https://huggingface.co/onprem-ai/Apertus-v1.5-70B-NVFP4) — GPU quantizations with a [temporary vLLM build](https://github.com/onprem-ai/vllm-apertus-1p5).
- **Simon Bächler's 1.5 70B MLX:** [6-bit](https://huggingface.co/sbaechler/Apertus-v1.5-70B-FP6-mlx) and [8-bit](https://huggingface.co/sbaechler/Apertus-v1.5-70B-FP8-mlx) — Apple Silicon quantizations retaining image/audio input and text output; author-tested on an M5 Max with 128 GB unified memory. Gated downloads; follow the cards' pinned experimental mlx-vlm branch. Released mlx-vlm and mlx-lm do not support these builds.
- **Mini ONNX:** [0.5B](https://huggingface.co/onnx-community/Apertus-v1.1-0.5B-Instruct-QAD-INT4-ONNX), [1.5B](https://huggingface.co/onnx-community/Apertus-v1.1-1.5B-Instruct-QAD-INT4-ONNX), and [4B](https://huggingface.co/onnx-community/Apertus-v1.1-4B-Instruct-QAD-INT4-ONNX) — INT4 browser/runtime conversions.
- **Red Hat AI 1.0 FP8:** [8B Instruct](https://huggingface.co/RedHatAI/Apertus-8B-Instruct-2509-FP8-dynamic) — Dynamic FP8 conversion for compatible GPU serving.

**1.0 Instruct GGUF conversions:**

| Maintainer | 8B                                                                              | 70B                                                                              | Notes                                                                                                   |
| ---------- | ------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Unsloth    | [GGUF](https://huggingface.co/unsloth/Apertus-8B-Instruct-2509-GGUF)            | [GGUF](https://huggingface.co/unsloth/Apertus-70B-Instruct-2509-GGUF)            | Also [8B bitsandbytes 4-bit](https://huggingface.co/unsloth/Apertus-8B-Instruct-2509-unsloth-bnb-4bit). |
| Bartowski  | [GGUF](https://huggingface.co/bartowski/swiss-ai_Apertus-8B-Instruct-2509-GGUF) | [GGUF](https://huggingface.co/bartowski/swiss-ai_Apertus-70B-Instruct-2509-GGUF) | Alternative quantizations.                                                                              |
| redponike  | [GGUF](https://huggingface.co/redponike/Apertus-8B-Instruct-2509-GGUF)          | [GGUF](https://huggingface.co/redponike/Apertus-70B-Instruct-2509-GGUF)          | Linked by the official Ollama guide.                                                                    |

### Fine-tunes and adaptations

- [Apertus SEA-LION v4 8B](https://huggingface.co/aisingapore/Apertus-SEA-LION-v4-8B-IT) — AI Singapore's Southeast Asian language adaptation; [GGUF](https://huggingface.co/aisingapore/Apertus-SEA-LION-v4-8B-IT-GGUF) and [release collection](https://huggingface.co/collections/aisingapore/sea-lion-v4).
- [Apertus EstLLM](https://huggingface.co/tartuNLP/Apertus-EstLLM-8B-Instruct-0326) — TartuNLP's Estonian adaptation; [base checkpoint](https://huggingface.co/tartuNLP/Apertus-EstLLM-8B-1125) and [paper](https://arxiv.org/abs/2603.02041).
- [Munin Apertus 8B](https://huggingface.co/danish-foundation-models/munin-apertus-8b) — Danish Foundation Models’ Apache-2.0 text model for Danish generation and instruction following, post-trained from Apertus 1.0 8B base.
- **Apertus MeditronFO:** [8B](https://huggingface.co/EPFLiGHT/Apertus-8B-MeditronFO) and [70B](https://huggingface.co/EPFLiGHT/Apertus-70B-MeditronFO) — Medical research models; [training pipeline](https://github.com/EPFLiGHT/FullyOpenMeditron) and [paper](https://arxiv.org/abs/2605.16215).
- [GC-LLM Apertus 70B](https://huggingface.co/ssc-dsai/gc-llm-apertus-70b-instruct-2509) — SSC-DSAI’s English/French Canadian-government adaptation of original Apertus 70B Instruct, with merged weights and training documentation. Apache-2.0; Canadian-domain accuracy is unmeasured; capability and safety regressions are reported.
- [Apertus Mini bank-budget classifier](https://huggingface.co/kgptalkie/apertus-1.5b-bank-budget) — Educational 1.1 Mini 1.5B adaptation for US transaction categories, with an MLX LoRA adapter and fused Q8 GGUF. Apache-2.0; trained and evaluated on synthetic bank lines.
- [Greek Apertus](https://github.com/eellak/greek-apertus) — Greek adaptation of original Apertus 8B; [continued-pretraining weights](https://huggingface.co/glossAPI/apertus-8b-greek-cpt) and [instruction-tuned v0.5 preview](https://huggingface.co/glossAPI/greek-apertus-8b-instruct). Apache-2.0 weights; gated downloads.
- [Apertus 1.5 8B for Zürich German](https://huggingface.co/alise441/apertus-v1.5-8b-de-to-zurich) — Standard German to Zürich German fine-tune using SwissDial, with author-reported translation tests. Gated weights under CC-BY-NC-4.0.
- [Apertus Decide](https://huggingface.co/andreasmartin/apertus-v1.1-swiss-decide-0.4b-bidir) — Experimental Mini-derived bidirectional encoder for runtime-defined choices, ordered scores and boolean decisions; [playground/API](https://huggingface.co/spaces/andreasmartin/apertus-decide). Non-generative; confidence is not probability of correctness. Apache-2.0.
- [Votum-8B](https://huggingface.co/votum-ai/Votum-8B) — Apertus 1.5 8B adaptation that scores options for up to eight questions about a shared text or image input. Includes an [FP8 variant](https://huggingface.co/votum-ai/Votum-8B-FP8), the [cleaned successor to its training data](https://huggingface.co/datasets/votum-ai/Votum-Pool) and [code](https://github.com/hypathia/votum).
- [Andreas Martin's Apertus collection](https://huggingface.co/collections/andreasmartin/apertus) — Experimental and educational 1.1 Mini and 1.5 embedding conversions, text-only formats and a biomedical fine-tune.

### Community fine-tuning tutorials

- [Hack Apertus SFT notebook](https://www.kaggle.com/code/andreasmartinch/sft-apertus-v1-5-8b-hack-apertus-template) — Andreas Martin's 1.5 8B fine-tuning template for FHNW Business students in Hack Apertus; author-tested on Kaggle and CSCS JupyterLab (Clariden).

## Hosted APIs and cloud deployment

### Providers and managed deployment

Sources: official [directory](https://apertus-ai.org/pages/get-started/), [ecosystem review](https://apertus-ai.org/articles/2026-09-apertus-1-5-ga/) and provider catalogs. Check each provider for current versions, modalities, context limits and pricing.

| Provider         | Resources                                                                                                                                                                                                                               | Access                                        |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| Swisscom         | [Apertus 1.5 70B docs](https://docs.cloud.swisscom.ch/guide/cloud-services/aip/models/apertus-1_5_70B)                                                                                                                                  | Swiss AI Platform API.                        |
| Infomaniak       | [AI Services catalog](https://www.infomaniak.com/en/hosting/ai-services/open-source-models)                                                                                                                                             | Swiss-hosted API; lists 1.5 70B as beta.      |
| PHOENIQS / KVANT | [Active models](https://documentation.kvant.cloud/maas/active-models/)                                                                                                                                                                  | Enterprise model service.                     |
| Safe Swiss Cloud | [Private AI](https://safeswisscloud.com/en/private-ai/)                                                                                                                                                                                 | Managed private AI; lists 1.5 70B.            |
| stepping stone   | [AI on demand](https://www.stepping-stone.ch/en/products/artificial-intelligence/ai-on-demand-powered-by-swiss-ai-initiative) · [deployment notes](https://wiki.stoney-cloud.com/wiki/AI_on_demand:_apertus-ai/Apertus-v1.5-8B)         | Managed 1.5 8B service.                       |
| Public AI        | [Chat](https://publicai.co/) · [developer platform](https://platform.publicai.co/) · [API reference](https://platform.publicai.co/api) | Hosted chat and API.                          |
| Cloudflare Workers AI | [Apertus 1.5 8B model docs](https://developers.cloudflare.com/workers-ai/models/apertus-v1.5-8b/) | Hosted API with documented image input and function calling. Access requires a request. |
| Featherless      | [Apertus catalog](https://featherless.ai/models?families=apertus) · [deployment guide](https://apertus-ai.org/docs/deploy/featherless/)                                                                                                 | Serverless inference.                         |
| Regolo           | [Apertus model page](https://regolo.ai/models-archive/apertus-70b-2509/)                                                                                                                                                                | Original 70B via `apertus-70b`.               |
| OnPrem AI        | [Model catalog](https://www.onprem.ai/en/ai-llm-models/)                                                                                                                                                                                | On-premise enterprise deployment and support. |

### Deploy on your own cloud infrastructure

- [Exoscale](https://apertus-ai.org/docs/deploy/exoscale/) — Official guide and [dedicated inference offering](https://www.exoscale.com/ai-cloud-infrastructure/dedicated-inference/).
- [AWS SageMaker AI](https://apertus-ai.org/docs/deploy/sagemaker/) — Draft official guide and [AWS walkthrough](https://aws.amazon.com/blogs/alps/switzerlands-open-source-apertus-llms-now-available-on-amazon-sagemaker-ai/).
- [Microsoft Azure](https://apertus-ai.org/docs/deploy/azure/) — Draft official guide and [Azure Samples quickstart](https://github.com/Azure-Samples/swiss-llm-quickstart).
- [Google Vertex AI](https://apertus-ai.org/docs/deploy/vertex/) — Draft official guide; requires a custom vLLM container.
- [Community SageMaker Terraform](https://github.com/hueper/apertus-70b-infra) — Original 70B Instruct deployment with scheduled endpoint lifecycle management.

## Applications and integrations

### Chat, translation, and data tools

- [Lumo by Proton](https://proton.me/blog/lumo-apertus-partnership) — Assistant with Apertus 1.5 selection.
- [Euria](https://www.infomaniak.com/en/euria) — Infomaniak assistant with Apertus selection; [setup and kSuite integration](https://www.infomaniak.com/en/support/faq/2924/discover-euria-and-the-apertus-model).
- [Helvetra](https://helvetra.ch/) — Swiss-language translation with Apertus, including Swiss German dialects. MIT-licensed [web](https://github.com/Helvetra/frontend) and [iOS](https://github.com/Helvetra/ios) clients connect to the [Helvetra backend](https://github.com/Helvetra/backend).
- [AI Potluck](https://www.aipotluck.org/chat) — Alpha chat with Apertus 1.5 routing and per-answer model/provider provenance. The [published source snapshot](https://github.com/currentai-org/alpha) includes chat and agent services. MIT code, with Apache-2.0 chat-ui-derived files and hosted-service dependencies.
- [AskCH](https://github.com/xLongLink/askch) — Apertus 1.5 70B chat with an Infomaniak-backed agent, Swiss-service MCP tools and streamed tool traces. MIT prototype. Provider credentials are required and hosted-service claims were not independently verified.
- [Open Data Editor](https://opendataeditor.okfn.org/) — Tabular-data editor with local AI; [source](https://github.com/okfn/opendataeditor) defaults to original Apertus 8B GGUF.
- [ZüriCityGPT OSS](https://oss.zuericitygpt.ch/) — Liip's Apertus-backed RAG demo over Zurich city website content.
- [Amtsposcht](https://publicai.ch/news/2026-11-25-amtsposcht/) — Swiss AI Weeks prototype demonstrated by Public AI Switzerland. Uses Apertus 1.5 tool calling to query official gazettes by canton and cite original notices.
- [Public AI for every commune](https://github.com/artfisica/zh-ai-weeks-build-a-public-ai-service-proposal) — Swiss AI Weeks prototype that maps administrative steps using Apertus 1.5 70B and official sources, with Markdown and PDF exports. Apache-2.0 code. Source coverage focuses on French-speaking Switzerland.
- [FINMA regulatory-enquiry pilot](https://www.finma.ch/en/documentation/finma-publications/addresses-and-specialist-articles/referate-folder/20261103-rede-marlene-amstad-sba/) — FINMA reports blind expert evaluation of Apertus and two other models running on its own hardware to draft replies to regulatory enquiries. Internal prototype.

### SDKs, automation, and application examples

- [LiteLLM PublicAI provider](https://docs.litellm.ai/docs/providers/publicai) — Apertus routes for the Python SDK and proxy.
- [llm-public-ai](https://github.com/simonw/llm-public-ai) — Public AI provider plugin for Simon Willison’s LLM CLI/Python library, with Apertus model discovery, streaming and separation of 1.5 thinking output; endpoint capabilities vary by model.
- [Baudrier](https://github.com/babutxa/baudrier) — Educational Apertus agent loop with weather and workspace-file tools, local text-only MLX conversion and remote 1.5 70B support. MIT. Examples document tool-format and reasoning failures.
- [Laravel Apertus](https://github.com/mmorand/laravel-apertus) — PHP/Laravel client with streaming and model listing.
- [ApertusSharp](https://github.com/bhrnjica/ApertusSharp) — .NET client using Microsoft.Extensions.AI, with Semantic Kernel integration.
- [Apertus n8n starter kit](https://github.com/aai-institute/apertus-n8n) — Python/curl extraction examples, three n8n workflows and local Ollama support; local tool calling is unsupported by the packaged model.
- [Apertus AI workshop](https://github.com/blancsw/apertus-ai-workshop) — Infomaniak RAG using original Apertus 70B generation with separate embedding and reranking models.
- [Emilie](https://github.com/veronica-builds/emilie) — Legal-document assistant with Apertus support and MCP case-law lookup.
- [CertusAI](https://github.com/saurluca/CertusAI) — Swiss AI Weeks 2025 legal assistant using Apertus.
- [Farmly](https://github.com/Kirchenfeldrobotics/Farmly-Swiss-AI-Weeks) — Liebefeld Swiss AI Weeks **2025** parcel-sharing prototype: original Apertus 70B request extraction, Flutter client and route-matching backend. PolyForm Noncommercial 1.0.0; external service credentials required.

## Hack Apertus projects

Highlights from the [full Hack Apertus project list](HACK_APERTUS.md), which documents review dates, selection criteria and award sources. These are community prototypes and research tools; software and reported results were not independently tested.

The November 27–28, 2026 on-site round at Technopark Zürich produced prototypes for Digitec Galaxus, Suva and ti&m. Browse the [Zürich projects](HACK_APERTUS.md#zurich-on-site-projects) by challenge.

**Code is Apache-2.0 unless stated otherwise.** Datasets, models, dependencies and source materials retain their own terms; licence notices without bundled licence text are identified separately.

### Award recipients

- [Alpine Descent](https://github.com/KTFish/alpine-descent) — **Basel winner, team Alpine Descent.** Alpine Descent is a multilingual product knowledge assistant built on Apertus v1.5 for Hack Apertus Basel in the SFS track. It is aimed for SFS construction engineers (not SFS clients) in order to support them in domain questions that require lookups in documentation. Apertus was repurposed as a gate before a RAG pipeline by fine-tuning it via LoRA as a systemone decision model.
- [Hotel Twin (GAKA)](https://github.com/khalidhammad402/basel-helbling) — **Basel second place, team FAU.** Gamified Avatar Knowledge Authentication (GAKA) enabling locked-out hotel guests without a keycard, phone or physical ID to recover room access at a concierge robot in under 90 seconds without biometric storage. Guests locate their record by first name and birth year (Layer 1), then rebuild a six-layer cartoon avatar with two mandatory "not-me" visual twists (Layer 2) for a deterministic match across 171.8 million combinations.
- [BellBot](https://github.com/Calonca/BellBot) — **Basel third place, team PierCloud.net.** TrueDepth iPad hotel concierge that verifies returning guests at an empty reception desk with low false accepts/rejects and strict privacy. It scans a synthetic passport, runs deterministic document checks in code, passes checked fields to a fine-tuned Apertus v1.5 8B on the iPad to decide document-booking match, verifies live depth face, and speaks in English, German, French or Italian.
- [ArchAI](https://github.com/kirtanp/hackpertus-archives) — **Liebefeld winner, team EDUCATION.** Swiss archive preparation and cited Q&A with Apertus 1.5, provenance-preserving exports, historical maps and evaluation tools. MIT code; archive data retain their terms, and citation checks do not establish answer correctness.
- [B2Bern](https://github.com/Spaghetti-Overflow/hack-apertus-stregoni) — **Liebefeld second place, team Stregoni.** Apertus-assisted investment/expertise briefs with source-backed claims, review and export; combined end-to-end acceptance checks remain incomplete.
- [Parlamentsthemen](https://github.com/prakash-aryan/parlamentsthemen) — **Liebefeld third place, team Invincibles.** Parliamentary topic monitoring with an Apertus-derived [LoRA adapter and classification head](https://huggingface.co/merabro/Apertus-ParlTopics-8B), review UI and chat-model explanations.
- [Scrutineer](https://github.com/winsznx/scrutineer/tree/main/track_1b) — **Online Track 1B winner.** Multilingual Swiss federal-vote outcome benchmark with recorded Apertus responses, replayable scoring and a reported failed initial hypothesis.
- [SwissCivicQA-4L](https://github.com/Jann08/swisscivicqa/tree/main/track_1b) — **Online Track 1B runner-up, team Jann.** Swiss constitutional factuality benchmark in German, French, Italian and Romansh, with source-backed answers, recorded Apertus 1.5 8B responses and cross-language consistency scoring.
- [Swiss Heritage Factuality](https://github.com/ChristoYusj/apertus-swiss-landmarks) — **Online Track 1B third place, team Red Pandas.** Four-language Swiss landmark benchmark with photo, text-only and trap questions, recorded responses and deterministic regrading.
- [Reading semantic differences from Apertus](https://github.com/amunozo/apertus-swissgov-rsd) — **Online Track 2A winner, Alberto Muñoz Ortiz.** SwissGov-RSD experiments with Apertus 1.5 8B hidden states, fitted prediction heads, token heatmaps and CPU replay of saved features.
- [Fact Attack](https://github.com/JJukic/Apertus-Team-Fact-Attack-2026) — **Online Track 2A runner-up.** Multilingual voting-booklet claim verification with Apertus 1.5, hybrid page retrieval and cited evidence. A [student follow-up](https://github.com/SheylaSam/fact-attack-genai) adds source selection and reports results from one held-out evaluation. Both projects document AGPL obligations for their PyMuPDF-based images.
- [See It, Say It, Pick It — Asian Prompters](https://github.com/azamafridi23/see-it-say-it-pick-it-hack-apertus) — **Online Track 2A third place.** Object segmentation, scene graphs and Apertus planning/safety agents produce pick/place plans, clarification questions or refusals for the robotics challenge.
- [Sturmglocke](https://github.com/TusharTechs/sturmglocke) — **Online Track 2B winner, team Barry.** Crisis-staff training game with Apertus multilingual alerts, calls and debriefs, plus deterministic hazard-value checks; resident behaviour is illustrative.
- [Klar](https://github.com/0uternet/klar) — **Online Track 2B runner-up.** Web-accessibility pre-checks combining axe-core, Apertus 1.5 interpretation, source-quotation guards and human review. Recorded local runs and replay are available; live-page false positives remain a limitation and findings do not certify conformance.
- [SONA Isochron](https://github.com/SONALAB-EU/sona-isochron) — **Online Track 2B third place, team SONALAB.** Apertus translates and shortens dubbing lines into German/French, with length budgets, meaning checks and repair-loop experiments.

### Other notable projects

Selected examples of Swiss legal evaluation, parliamentary data extraction, accessible language and anonymisation.

- [Inkraft](https://github.com/NWichter/Hack_Apertus_1B_Inkraft) — Trilingual Swiss social/health-insurance law benchmark with dated Fedlex evidence, earlier-law answer pairs and Apertus evaluation tools. Dataset: CDLA-Permissive-2.0.
- [ParlPDFeCH](https://github.com/jkovatsch/ParlPDFeCH) — Parliamentary PDFs to eCH-0295/RDF with rules and published heads over Apertus 1.5 8B hidden states; model extraction needs its specialized backend. Heads: CC-BY-4.0.
- [Leicht·Facile](https://github.com/bobrovsky420/leicht-facile) — Easy-language drafting of Swiss official texts with Apertus, sentence provenance, deterministic fact checks and human review.
- [Velum](https://github.com/calderbuild/velum) — Swiss court-decision anonymisation with Apertus entity detection, court-specific rules, deterministic edits and human review.

## Community and contributing

- [Official Hack Apertus project overview](https://hackapertus.ch/projects/overview) — Companion list maintained by the organizers, with project summaries, repository links and reports; [catalog data](https://github.com/HackApertus/projects). Our [curated project list](HACK_APERTUS.md) applies the inclusion requirements; some official submissions lack public reusable code.
- **Discuss models:** official Hugging Face discussions for [1.5 8B](https://huggingface.co/swiss-ai/Apertus-v1.5-8B/discussions) and [70B](https://huggingface.co/swiss-ai/Apertus-v1.5-70B/discussions).
- **Contact the team:** [contact page](https://apertus-ai.org/contact/), including showcase requests.
- **Meet the community:** [Discord](https://discord.gg/t9TY8FsJd), linked in the official ecosystem post; [Swiss AI events](https://www.swiss-ai.org/events) and [Swiss AI Weeks](https://ai-weeks.ch/).
- **Follow updates:** [Mastodon](https://fosstodon.org/@apertus), [LinkedIn](https://www.linkedin.com/company/apertus/), [X](https://x.com/apertusllm) and [Bluesky](https://bsky.app/profile/did:plc:ytwqtr3ykzq6nzr7kg2465ca).

Read [CONTRIBUTING.md](CONTRIBUTING.md), then suggest a resource with a primary source, short description and Apertus version. This list is [CC0 1.0](LICENSE); linked projects retain their own licenses. See the [helper documentation](https://github.com/rnckp/awesome-ai-switzerland/blob/main/src/README.md) for maintenance commands.
