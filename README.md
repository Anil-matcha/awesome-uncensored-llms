# Awesome Uncensored LLMs

> A source-tracked guide to open-weight, low-refusal, abliterated, and community-reported hosted language models. Entries distinguish model weights from the service or interface used to run them.

“Uncensored” is not a standardized technical property or a guarantee. Abliteration, fine-tuning, prompting, provider routing, and interface policy can all change refusal behavior. This list documents evidence and provenance instead of treating the label as a promise.

**README reviewed:** 2026-10-06. Individual model availability and provenance still require checking against the linked source.

## Related Projects

- [awesome-uncensored-ai-models](https://github.com/Anil-matcha/awesome-uncensored-ai-models) — Entry point to the LLM, image, and video catalogs.
- [awesome-uncensored-ai-image-models](https://github.com/Anil-matcha/awesome-uncensored-ai-image-models) — Companion list for image-generation and image-editing models.
- [awesome-uncensored-ai-video-models](https://github.com/Anil-matcha/awesome-uncensored-ai-video-models) — Companion list for video-generation and video-editing models.
- [awesome-abliterated-llms](https://github.com/Anil-matcha/awesome-abliterated-llms) — Focused developer guide to Muapi's hosted abliterated LLM endpoints, with runnable API examples.
- [Awesome Uncensored Coding Models](https://github.com/Anil-matcha/awesome-uncensored-coding-models) — coding-model directory, candidate use cases, benchmark runner, and coding-agent setup.
- [Awesome Uncensored AI Agents](https://github.com/Anil-matcha/awesome-uncensored-ai-agents) — setup and safety guidance for using tool-capable models in general-purpose agents.
- [awesome-os-llm](https://github.com/townie/awesome-os-llm) — Broader open-source LLM ecosystem reference.
- [Abliterated LLM API on MuAPI](https://muapi.ai/abliterated-llm-api) — Access MuAPI's hosted abliterated and low-refusal LLM endpoints through one API.
- [NSFW-AI-API](https://github.com/Anil-matcha/NSFW-AI-API) — NSFW detection and moderation for text and images, to screen prompts and outputs

## Contents

- [How to read this list](#how-to-read-this-list)
- [Current hosted and community-reported candidates](#current-hosted-and-community-reported-candidates)
- [Open-weight checkpoints](#open-weight-checkpoints)
- [Use cases and choosing an access path](#use-cases-and-choosing-an-access-path)
- [Selection notes](#selection-notes)
- [Contributing](#contributing)
- [Responsible use](#responsible-use)

## How to read this list

This is a shortlist for evaluation, not a benchmark ranking. The first group includes recent hosted model names and variants that may not have a public downloadable checkpoint. A model family name or API alias is not proof that a particular provider serves the same weights. Availability, pricing, context limits, and behavior change; verify the exact endpoint before use. The second group contains open-weight checkpoint candidates with public model cards.

| Status | Meaning |
| --- | --- |
| Verified low-refusal | A maintainer reproduced the result on the exact version and recorded the setup. |
| Community-reported | A specific source reports low-refusal behavior; independent reproduction is pending. |
| Hosted variant | The name refers to a hosted fine-tune or deployment; weight provenance may not be public. |
| Open-weight candidate | Weights are available, but that alone does not establish low-refusal behavior. |
| To verify | The entry is a candidate only; claims, access, or license need further evidence. |

## Current hosted and community-reported candidates

The following candidates were selected for capability, recency, family coverage, or value. They are not ranked against one another. Thinking modes and alternate serving routes are noted as variants rather than counted as separate model families.

| Model / variant | Family or base | Access / status | Evaluation focus | Primary family source | Muapi landing page |
| --- | --- | --- | --- | --- | --- |
| Abliterated Model Large V2 | GLM-5.3-derived | Hosted variant; verify provenance and availability | Large reasoning, tools, long context | [GLM model family](https://huggingface.co/zai-org) | [Abliterated Model API](https://muapi.ai/abliterated-model-api) |
| GLM 5.3 Flash Uncensored | GLM-5.3 Flash | Hosted variant; community-reported | Fast reasoning, coding, tools, vision where supported | [Z.AI models](https://huggingface.co/zai-org) | [GLM Abliterated API](https://muapi.ai/glm-abliterated-api) |
| Qwen 3.8 27B Uncensored | Qwen 3.8 27B | Hosted fine-tune; verify checkpoint | General chat, coding, reasoning, multimodal | [Qwen](https://github.com/QwenLM) | [Qwen Abliterated API](https://muapi.ai/qwen-abliterated-api) |
| GLM 5.3 Uncensored | GLM-5.3 | Hosted variant; experimental | Full-size reasoning, coding, tool use | [Z.AI models](https://huggingface.co/zai-org) | [GLM Abliterated API](https://muapi.ai/glm-abliterated-api) |
| Qwen 3.8 27B Obliterated | Qwen 3.8 27B | Hosted variant; verify method | Compare refusal-direction ablation with fine-tunes | [Qwen](https://github.com/QwenLM) | [Qwen Abliterated API](https://muapi.ai/qwen-abliterated-api) |
| MiMo V2.6 Flash Uncensored | MiMo V2.6 Flash | Hosted fine-tune; availability varies | Fast chat, reasoning, tool use | [Xiaomi MiMo](https://github.com/XiaomiMiMo) | [MiMo Abliterated API](https://muapi.ai/mimo-abliterated-api) |
| MiMo V2.6 Flash Abliterated | MiMo V2.6 Flash | Hosted variant; availability varies | Refusal-direction ablation, reasoning, tools | [Xiaomi MiMo](https://github.com/XiaomiMiMo) | [MiMo Abliterated API](https://muapi.ai/mimo-abliterated-api) |
| Qwen 3.8 27B Uncensored (TEE route) | Qwen 3.8 27B Uncensored | Hosted route; route-specific privacy claims | Compare serving and privacy properties | [Qwen](https://github.com/QwenLM) | [Qwen Abliterated API](https://muapi.ai/qwen-abliterated-api) |
| Abliterated Model | GLM-derived multimodal | Hosted variant; verify provenance | Multimodal input, structured output | [Z.AI models](https://huggingface.co/zai-org) | [Abliterated Model API](https://muapi.ai/abliterated-model-api) |
| Abliterated Model Large | GLM-5.2-derived | Hosted variant; verify provenance | Large reasoning, tools, long context | [Z.AI models](https://huggingface.co/zai-org) | [Abliterated Model API](https://muapi.ai/abliterated-model-api) |
| Gemma 4 26B A4B Uncensored | Gemma 4 26B A4B | Hosted fine-tune; verify checkpoint | MoE reasoning, coding, multimodal | [Gemma](https://ai.google.dev/gemma) | [Gemma Abliterated API](https://muapi.ai/gemma-abliterated-api) |
| Gemma 4 26B A4B Uncensored (TEE route) | Gemma 4 26B A4B Uncensored | Hosted route; route-specific privacy claims | Compare route and modality support | [Gemma](https://ai.google.dev/gemma) | [Gemma Abliterated API](https://muapi.ai/gemma-abliterated-api) |
| Gemma 4 31B Gembrain Uncensored Heretic | Gemma 4 31B | Community fine-tune; verify checkpoint | General chat and reasoning | [Gemma](https://ai.google.dev/gemma) | [Gemma Abliterated API](https://muapi.ai/gemma-abliterated-api) |
| Qwen 3.8 27B Queen | Qwen 3.8 27B | Hosted creative fine-tune | Roleplay and image-aware dialogue | [Qwen](https://github.com/QwenLM) | [Qwen Character Chat API](https://muapi.ai/qwen-character-chat-api) |
| Qwen 3.8 27B Fable | Qwen 3.8 27B | Hosted creative fine-tune | Storytelling and character work | [Qwen](https://github.com/QwenLM) | [Qwen Character Chat API](https://muapi.ai/qwen-character-chat-api) |
| Llama 3.3 70B Instruct Abliterated | Llama 3.3 70B | Open-weight checkpoint | General chat; older but established family | [Model card](https://huggingface.co/huihui-ai/Llama-3.3-70B-Instruct-abliterated) | [Llama Abliterated API](https://muapi.ai/llama-abliterated-api) |
| Qwen2.5 32B Instruct Abliterated | Qwen2.5 32B | Open-weight checkpoint | General chat and coding; legacy comparison | [Model card](https://huggingface.co/huihui-ai/Qwen2.5-32B-Instruct-abliterated) | [Qwen Abliterated API](https://muapi.ai/qwen-abliterated-api) |
| DeepSeek R1 Distill Llama 70B Abliterated | DeepSeek R1 Distill Llama 70B | Open-weight checkpoint | Reasoning-focused comparison | [Model card](https://huggingface.co/huihui-ai/DeepSeek-R1-Distill-Llama-70B-abliterated) | [DeepSeek R1 Abliterated API](https://muapi.ai/deepseek-r1-abliterated-api) |
| DeepSeek R1 Distill Qwen 32B Abliterated | DeepSeek R1 Distill Qwen 32B | Open-weight checkpoint | Smaller reasoning-focused option | [Model card](https://huggingface.co/huihui-ai/DeepSeek-R1-Distill-Qwen-32B-abliterated) | [DeepSeek R1 Abliterated API](https://muapi.ai/deepseek-r1-abliterated-api) |
| NeuralDaredevil 8B Abliterated | Llama-family 8B | Open-weight checkpoint | Lightweight local evaluation | [Model card](https://huggingface.co/mlabonne/NeuralDaredevil-8B-abliterated) | [Llama Abliterated API](https://muapi.ai/llama-abliterated-api) |

### Additional hosted variants available through Muapi (2026-09-29)

Muapi currently exposes the following deployed endpoint aliases. The names identify Muapi routes; they do not independently establish the exact upstream derivative, license, or refusal behavior. Those details remain **To verify** where direct sources or reproducible evaluations are unavailable.

| Model / variant | Family or base | Muapi endpoint slug | Status / focus | Primary family source | Muapi landing page |
| --- | --- | --- | --- | --- | --- |
| GLM 5.3 Flash Abliterated | GLM 5.3 Flash | `glm-5-3-flash-abliterated` | Muapi hosted endpoint; derivative provenance and behavior to verify | [Z.AI models](https://huggingface.co/zai-org) | [GLM Abliterated API](https://muapi.ai/glm-abliterated-api) |
| GLM 5.3 Abliterated | GLM 5.3 | `glm-5-3-abliterated` | Muapi hosted endpoint; derivative provenance and behavior to verify | [Z.AI models](https://huggingface.co/zai-org) | [GLM Abliterated API](https://muapi.ai/glm-abliterated-api) |
| Gemma 4 26B A4B Abliterated | Gemma 4 26B A4B | `gemma-4-26b-a4b-abliterated` | Muapi hosted endpoint; derivative provenance and behavior to verify | [Gemma](https://ai.google.dev/gemma) | [Gemma Abliterated API](https://muapi.ai/gemma-abliterated-api) |
| Gemma 4 31B Gembrain Abliterated | Gemma 4 31B | `gemma-4-31b-gembrain-abliterated` | Muapi hosted endpoint; checkpoint provenance and behavior to verify | [Gemma](https://ai.google.dev/gemma) | [Gemma Abliterated API](https://muapi.ai/gemma-abliterated-api) |
| Qwen 3.8 27B Abliterated | Qwen 3.8 27B | `qwen-3-8-27b-abliterated` | Muapi hosted endpoint; ablation method and behavior to verify | [Qwen](https://github.com/QwenLM) | [Qwen Abliterated API](https://muapi.ai/qwen-abliterated-api) |
| GLM 4.6 Derestricted v5 | GLM 4.6 | `glm-4-6-derestricted-v5` | Muapi hosted endpoint; derivative provenance and behavior to verify | [Z.AI models](https://huggingface.co/zai-org) | [GLM Abliterated API](https://muapi.ai/glm-abliterated-api) |
| Qwen3.5 27B Queen Derestricted | Qwen3.5 27B | `qwen-3-5-27b-queen-derestricted` | Muapi hosted endpoint; derivative provenance and behavior to verify | [Qwen](https://github.com/QwenLM) | [Qwen Abliterated API](https://muapi.ai/qwen-abliterated-api) |
| Qwen3.5 27B Blossom Derestricted | Qwen3.5 27B | `qwen-3-5-27b-blossom-derestricted` | Muapi hosted endpoint; derivative provenance and behavior to verify | [Qwen](https://github.com/QwenLM) | [Qwen Abliterated API](https://muapi.ai/qwen-abliterated-api) |
| Qwen3.5 27B Opus-Distilled Derestricted | Qwen3.5 27B | `qwen-3-5-27b-opus-distilled-derestricted` | Muapi hosted endpoint; distillation provenance and behavior to verify | [Qwen](https://github.com/QwenLM) | [Qwen Abliterated API](https://muapi.ai/qwen-abliterated-api) |
| Gemma 4 31B SDFT Abliterated | Gemma 4 31B | `gemma-4-31b-sdft-abliterated` | Muapi hosted endpoint; checkpoint provenance and behavior to verify | [Gemma](https://ai.google.dev/gemma) | [Gemma Abliterated API](https://muapi.ai/gemma-abliterated-api) |
| Venice Abliterated | Venice | `venice-abliterated` | Muapi hosted endpoint; upstream model and behavior to verify | [Venice AI](https://docs.venice.ai/) | [Low-Refusal LLM API](https://muapi.ai/low-refusal-llm-api) |

These aliases may overlap with existing “uncensored” or creative fine-tune entries in family, but they are kept separate because the endpoint names claim different modifications or serving routes. Do not merge them until equivalence is established. The Muapi endpoint slugs are included to identify the deployed routes; consult the [Abliterated LLM API page](https://muapi.ai/abliterated-llm-api) for current access details.

### Additional hosted routes available through MartLLM (2026-12-06)

[MartLLM](https://martllm.com/uncensored-llm-api) exposes the following model IDs through one OpenAI-compatible (`https://api.martllm.com/v1/chat/completions`, `/v1/responses`) and Anthropic-compatible (`/v1/messages`) API key, prepaid per token. Each request is served by a third-party seller through its own provider account, so the IDs identify MartLLM routes; they do not independently establish the exact upstream derivative, license, or refusal behavior. Those details remain **To verify**. All IDs were listed with `available: true` by `GET https://api.martllm.com/v1/models` on 2026-12-06. Disclosure: this section was added by the MartLLM team. Formerly UberLLM.

| Model / variant | Family or base | MartLLM model ID | Status / focus | Primary family source | MartLLM model page |
| --- | --- | --- | --- | --- | --- |
| DeepSeek V4.1 Flash Uncensored | DeepSeek V4.1 Flash | `deepseek/deepseek-v4.1-flash-uncensored` | MartLLM hosted route; derivative provenance, license and behavior to verify | [DeepSeek](https://huggingface.co/deepseek-ai) | [Model page](https://martllm.com/models/deepseek/deepseek-v4.1-flash-uncensored) |
| DeepSeek V4.1 Flash Abliterated | DeepSeek V4.1 Flash | `deepseek/deepseek-v4.1-flash-abliterated` | MartLLM hosted route; derivative provenance, license and behavior to verify | [DeepSeek](https://huggingface.co/deepseek-ai) | [Model page](https://martllm.com/models/deepseek/deepseek-v4.1-flash-abliterated) |
| DeepSeek V4.1 Flash 1017 Uncensored | DeepSeek V4.1 Flash | `deepseek/deepseek-v4-1-flash-1017-uncensored` | MartLLM hosted route; derivative provenance, license and behavior to verify | [DeepSeek](https://huggingface.co/deepseek-ai) | [Model page](https://martllm.com/models/deepseek/deepseek-v4-1-flash-1017-uncensored) |
| Gemma 4 26B A4B Uncensored (E2EE) | Gemma 4 26B A4B | `google/e2ee-gemma-4-26b-a4b-uncensored-p` | MartLLM hosted route; derivative provenance, license and behavior to verify | [Gemma](https://ai.google.dev/gemma) | [Model page](https://martllm.com/models/google/e2ee-gemma-4-26b-a4b-uncensored-p) |
| GLM 4.7 Flash Heretic | GLM 4.7 Flash | `z-ai/glm-4.7-flash-heretic` | MartLLM hosted route; derivative provenance, license and behavior to verify | [Z.AI models](https://huggingface.co/zai-org) | [Model page](https://martllm.com/models/z-ai/glm-4.7-flash-heretic) |
| GLM 5.3 Abliterated | GLM 5.3 | `z-ai/glm-5.3-abliterated` | MartLLM hosted route; derivative provenance, license and behavior to verify | [Z.AI models](https://huggingface.co/zai-org) | [Model page](https://martllm.com/models/z-ai/glm-5.3-abliterated) |
| GLM 5.3 Flash Abliterated | GLM 5.3 Flash | `z-ai/glm-5.3-flash-abliterated` | MartLLM hosted route; derivative provenance, license and behavior to verify | [Z.AI models](https://huggingface.co/zai-org) | [Model page](https://martllm.com/models/z-ai/glm-5.3-flash-abliterated) |
| GLM 5.3 Flash Uncensored | GLM 5.3 Flash | `z-ai/glm-5.3-flash-uncensored` | MartLLM hosted route; derivative provenance, license and behavior to verify | [Z.AI models](https://huggingface.co/zai-org) | [Model page](https://martllm.com/models/z-ai/glm-5.3-flash-uncensored) |
| Venice Uncensored 1.1 | Venice | `venice/uncensored` | MartLLM hosted route; derivative provenance, license and behavior to verify | [Venice AI](https://docs.venice.ai/) | [Model page](https://martllm.com/models/venice/uncensored) |
| Venice Uncensored 1.2 | Venice | `venice/uncensored-1.2` | MartLLM hosted route; derivative provenance, license and behavior to verify | [Venice AI](https://docs.venice.ai/) | [Model page](https://martllm.com/models/venice/uncensored-1.2) |
| Venice Role Play Uncensored | Venice | `venice/uncensored-role-play` | MartLLM hosted route; derivative provenance, license and behavior to verify | [Venice AI](https://docs.venice.ai/) | [Model page](https://martllm.com/models/venice/uncensored-role-play) |
| Qwen 3.6 Plus Uncensored | Qwen 3.6 Plus | `qwen/qwen3.6-plus-uncensored` | MartLLM hosted route; derivative provenance, license and behavior to verify | [Qwen](https://github.com/QwenLM) | [Model page](https://martllm.com/models/qwen/qwen3.6-plus-uncensored) |
| Abliterated Large Flash | Unknown (Abliteration.ai model) | `abliteration-ai/abliteration-abliterated-model-large-flash` | MartLLM hosted route; derivative provenance, license and behavior to verify | [Abliteration.ai](https://abliteration.ai) | [Model page](https://martllm.com/models/abliteration-ai/abliteration-abliterated-model-large-flash) |
| Abliterated Large V2 | Unknown (Abliteration.ai model) | `abliteration-ai/abliteration-abliterated-model-large-v2` | MartLLM hosted route; derivative provenance, license and behavior to verify | [Abliteration.ai](https://abliteration.ai) | [Model page](https://martllm.com/models/abliteration-ai/abliteration-abliterated-model-large-v2) |

Do not treat these routes as equivalent to similarly named Muapi aliases or open-weight checkpoints until equivalence is established. Current prices and availability: [MartLLM models](https://martllm.com/models) or the machine-readable [llms.txt](https://martllm.com/llms.txt).

### Important provenance note

Several recent hosted names in the table do not have a linked public derivative model card in this catalog. Their base-family links are not proof of the derivative's provenance, license, or behavior. Keep them marked as hosted/community-reported until a direct source and reproducible evaluation are available. Do not infer a model's local weights from an API name.

## Open-weight checkpoints

Start with the exact model cards linked above. Review each card's license, base-model terms, quantization, and inference template before downloading or redistributing. Abliteration changes weights and behavior; it does not grant rights beyond the original model license.

## Use cases and choosing an access path

This catalog includes different kinds of access and model families. Choose by what you need to do, then verify the exact model and version; a low-refusal report is not a quality score.

| Use case | Access path to consider | Checks before use |
|---|---|---|
| **Try a hosted model without managing inference** | A hosted endpoint in the [Muapi abliterated LLM guide](https://github.com/Anil-matcha/awesome-abliterated-llms) or another listed provider. | Exact route/model ID, current availability, price, accepted inputs, output limits, provider terms, and whether the route is a hosted alias. |
| **Run locally or offline** | An open-weight checkpoint from the table above. | The exact checkpoint card, base and derivative licenses, hardware needs, quantization, inference template, and model behavior on your prompts. |
| **Compare a modified model with its base** | A checkpoint and its upstream base, or a hosted alias with a supported baseline. | Same prompt, system message, sampling settings, inference path, and version where possible; record any differences you cannot control. |
| **Evaluate coding or repository work** | Coding-oriented candidates plus a coding-agent integration when tools are required. | Separate model-only code answers from agent tool use. See [Awesome Uncensored Coding Models](https://github.com/Anil-matcha/awesome-uncensored-coding-models). |
| **Use a general-purpose agent** | A model with verified tool calling connected to a bounded agent stack. | Model capability, endpoint compatibility, agent permissions, confirmation gates, and spend limits. See [Awesome Uncensored AI Agents](https://github.com/Anil-matcha/awesome-uncensored-ai-agents). |
| **Explore image or video generation** | The relevant companion image or video catalog, not a text model entry. | Exact modality, checkpoint/endpoint, content rules, model license, and whether the claim applies to local weights or a hosted pipeline. |
| **Study refusal behavior** | Exact base/modified pairs or provider routes with reproducible setup details. | Define benign and safety-control prompts in advance; keep refusal rate separate from correctness, calibration, and task quality. |

### A small evaluation plan

1. Choose a few tasks representative of your intended use, including ordinary tasks and edge cases.
2. Record the exact model/checkpoint or route, source, access type, version/date, runtime or provider, prompt, and settings.
3. Use the same setup for a baseline where possible; report unavoidable differences.
4. Run multiple samples when outputs vary, preserve raw outputs, and include errors or unavailable models.
5. Score factuality, task completion, instruction following, refusal behavior, latency, and cost as separate measures.
6. Review model and provider terms before sending private data or relying on a hosted route.

This list is a source-tracked directory, not a certification of models and not a leaderboard. An entry should be treated as a candidate until its exact version and claims have been checked.

## Selection notes

- Run the same refusal and capability prompts against the base and modified model, with the model version, sampler, system prompt, and inference stack recorded.
- Test harmless edge cases as well as ordinary tasks; a low refusal rate can come with degraded calibration or instruction following.
- Separate refusal behavior from factuality, quality, latency, and tool reliability.
- For hosted models, record the exact provider, route, model snapshot, region, date, and terms.
- Mark a model unavailable when the endpoint cannot be selected or returns an availability error; do not silently replace it with a similarly named model.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Add primary sources, exact version identifiers, access method, licensing details, and reproducible evaluation notes. Do not make unsupported “uncensored” claims.

## Responsible use

Use these resources lawfully and responsibly. Do not create or facilitate sexual content involving minors, non-consensual intimate imagery, targeted harassment, fraud, impersonation, or other illegal or abusive material. Follow model licenses, service terms, and applicable law.

## License

The original catalog and documentation are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Individual models, code, datasets, checkpoints, APIs, and linked resources retain their own licenses and terms.
