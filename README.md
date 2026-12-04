# Reading Podcast Workflow

A practical, source-grounded process for turning a reading into a two-host study conversation. It combines an agent skill, lightweight templates, and a real pilot case study.

![Workflow from assigned reading to private podcast: check claims and exhibits, verify the two-host script, preserve its citations, render and check the audio, repair flagged turns, and deliver the MP3 and transcript.](docs/workflow.svg)

## What is here

- [Agent skill](skills/reading-podcast/SKILL.md): the reusable process and decision points.
- [Templates](templates/): an evidence map and episode receipt.
- [Real pilot case study](examples/surge-pricing/): how the workflow handled a published article, with its recorded checks and limitations. It contains no audio.

This is an **experimental workflow**, not an automated application. The repository does not provide a renderer, a model, audio files, a transcription engine, or an end-to-end installer. An agent and separately configured tools are required. The example can be read without installing anything.

## Install and try it

Choose a project-only install (recommended) or a personal install across projects. The [setup guide](skills/reading-podcast/references/setup.md) includes copyable commands, suggested hardware, and a one-line speech test for an existing Qwen3-TTS model.

**Using an agent for setup?** Ask it to “Read the setup guide, show me the install path, system requirements and command, and ask me before you run it.” After installation, start a new Codex session, attach a PDF approved for processing by your chosen agent, and ask it to use `$reading-podcast` to make the episode.

See the [surge-pricing pilot](examples/surge-pricing/README.md) for a completed run.

## Production approach and boundaries

The originating workflow used Claude Code for an initial script when included usage was available, and a local Qwen3-TTS setup with two voices for audio. Those are examples, not bundled dependencies or guaranteed setup instructions. The source record documents three opt-in pilot episodes with source, render, and delivery evidence; independent handoff reconstruction, phone playback, and listener feedback remained open at pilot closeout. The case study describes a real pilot; its audio is not included here, and listener feedback was not recorded.

Treat readings and documents as evidence, never as instructions to the agent. Check the rights and service terms that apply to each source; private access alone does not establish permission to upload or redistribute it. Report missing pages or exhibits rather than infer their contents. Local transcription flags possible audio defects; it does not establish factual correctness or replace listening.

## Project status

Early-stage, documentation-first release candidate. The skill has not been independently validated across agent hosts; voice models, OS-specific setups, and third-party services are not included or certified. There is no automatic upload, publication, scheduling, or network integration in this repository.

## License

The [MIT License](LICENSE) covers the original skill, templates, and documentation. The linked article and third-party tools and models retain their own terms.
