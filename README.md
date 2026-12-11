<div align="center">
  <h1>
    <img
      src="https://readme-typing-svg.herokuapp.com/?font=Jetbrains+mono&size=40&duration=3000&color=33FF33&center=true&vCenter=true&width=435&lines=Hey,+I'm+Femi;Local+AI,+measured"
      alt="Typing SVG"
    />
  </h1>

</div>

## About me

I run models on hardware I own and measure memory, speed, and whether the same weights
give the same answer on two machines.

I am a specialist data engineer at an NHS Trust. I own the Airflow platform its pipelines
run on. Five years in data engineering, three of them in regulated healthcare.

## Current focus

**Does the same model give the same answer on two different machines?** A 128 GB
unified-memory GB10 and a desktop with a 12 GB consumer card. Same weights, matched Ollama
and driver versions, temperature 0, seed 42.

On 490 prompts, `llama3.1:8b` returned a different answer on 300 of them, 61%.
`qwen2.5:14b-instruct-q4_K_M` on 407, 83%. Both were stable when rerun on the same
machine, so the split is the hardware path, not sampling. Whether a changed answer changes
the eval verdict is the next run.

A nightly pipeline(evals) runs those 490 prompts past a pinned judge before I trust a model change.

## What I build

| project | what it is |
|---|---|
| [empathySync](https://github.com/Olawoyin007/empathySync) | local assistant that restrains replies on sensitive topics. Against a no-pipeline control on the same 490 prompts, restraint went from 198/490 to 352/490; ordinary helpfulness on 216 practical tasks went from 205/216 to 204/216 |
| [intentKeeper](https://github.com/Olawoyin007/intentKeeper) | local labels for manipulation patterns in posts, not the topic. 96% on a 105-example set with `llama3.1:8b`. The set does not cover jokes, sarcasm, or banter |
| [simplylocalai.com](https://simplylocalai.com/) | notes on what I measure on local hardware |

## Open source

- **inspect_ai**: `sample_shuffle=0` was dropped by `eval()` and kept by `eval_retry()`, so a retry scored a different sample ([#6388](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6388))
- **llmfit**: RamaLama detection when no server is running ([#700](https://github.com/AlexsJones/llmfit/pull/700), [#744](https://github.com/AlexsJones/llmfit/pull/744)); duplicate Dozen D3D12 GPU entry ([#1305](https://github.com/AlexsJones/llmfit/pull/1305))
- **flink-agents**: relative `file:` URLs on classpath skills ([#1033](https://github.com/apache/flink-agents/pull/1033))
- **fluss**: `SnapshotId` in snapshot metadata ([#3642](https://github.com/apache/fluss/pull/3642))

[More on my pull requests.](https://github.com/search?q=is%3Apr+author%3AOlawoyin007&type=pullrequests)

## Talks

- **Airflow in secure, regulated environments** - [Airflow Summit 2025, Seattle](https://airflowsummit.org/speakers/oluwafemi-olawoyin/)
- **Restraint as architecture: ethics in the code** - AISB Convention 2026, University of Sussex
- **AI plumbing: orchestrating local LLMs with Airflow** - [Community Over Code Europe 2026, Glasgow](https://www.youtube.com/watch?v=d2K-4Kr-a24)
