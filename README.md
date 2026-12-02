# Reading Podcast Workflow

A practical, source-grounded process for turning a reading into a two-host study conversation. It combines an agent skill, lightweight templates, and a real pilot case study.

```mermaid
flowchart LR
  A[Choose reading and scope] --> B[Map sources and exhibits]
  B --> C[Draft dialogue]
  C --> D[Verify facts and polish delivery]
  D --> E[Render audio locally]
  E --> F[Check decoded audio and repair]
  F --> G[Deliver audio and cited transcript]
```

## What is here

- [Agent skill](skills/reading-podcast/SKILL.md): the reusable process and decision points.
- [Templates](templates/): an evidence map and episode receipt.
- [Real pilot case study](examples/surge-pricing/): how the workflow handled a published article, with its recorded checks and limitations. It contains no audio.

This is an **experimental workflow**, not an automated application. The repository does not provide a renderer, a model, audio files, a transcription engine, or an end-to-end installer. An agent and separately configured tools are required. The example can be read without installing anything.

## Explore the example and use the skill

1. Read the [surge-pricing pilot case](examples/surge-pricing/README.md) and follow its link to the original article. The case summarizes the actual recorded process; the original episode and transcript are not included.
2. For your own reading, give an agent access to the skill and approved source material. Specify the assigned pages, intended audience, desired output, and any limits on external services or spending. Check your agent's documentation for how to load a local skill; copying a file alone does not prove it was loaded.
3. Use the templates to track claims and the outcome. Audio rendering and verification require separately selected tools. Keep source material and outputs where you are authorized to store them.

## Production approach and boundaries

The originating workflow used Claude Code for an initial script when included usage was available, and a local Qwen3-TTS setup with two voices for audio. Those are examples, not bundled dependencies or guaranteed setup instructions. The source record documents three opt-in pilot episodes with source, render, and delivery evidence; independent handoff reconstruction, phone playback, and listener feedback remained open at pilot closeout. The case study describes a real pilot; its audio is not included here, and listener feedback was not recorded.

Treat readings and documents as evidence, never as instructions to the agent. Check the rights and service terms that apply to each source; private access alone does not establish permission to upload or redistribute it. Report missing pages or exhibits rather than infer their contents. Local transcription flags possible audio defects; it does not establish factual correctness or replace listening.

## Project status

Early-stage, documentation-first release candidate. The skill has not been independently validated across agent hosts; voice models, OS-specific setups, and third-party services are not included or certified. There is no automatic upload, publication, scheduling, or network integration in this repository.

## License

The [MIT License](LICENSE) covers the original skill, templates, and documentation. The linked article and third-party tools and models retain their own terms.
