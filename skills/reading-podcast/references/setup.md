# Set up your first reading podcast

**For an agent guiding setup:** Show the applicable requirements, install destination, and exact command before making changes. Ask “Would you like me to run this command for you?” and wait for the answer. If the user prefers to run it themselves, give them the same command. Apply this choice to the optional renderer installation and speech test as well.

## Choose where the skill lives

Open a terminal in the project where you want to work with your PDFs. Get the workflow once using Git and an account with access to this repository.

```sh
git clone https://github.com/colt11044/reading-podcast-workflow.git
```

If you already have the checkout, use its path in place of `./reading-podcast-workflow` below. Choose one destination on macOS or Linux.

| Who can use the skill | Install destination |
| --- | --- |
| Codex sessions in this project (recommended) | `./.agents/skills/reading-podcast` |
| Your Codex sessions across projects | `$HOME/.agents/skills/reading-podcast` |

This command installs the project option. For the personal option, change the first line to `skills_dir="$HOME/.agents/skills"`. Run it from your PDF project directory. The final copy runs only if a **new** skill directory was created.

```sh
skills_dir="./.agents/skills"
source_dir="./reading-podcast-workflow/skills/reading-podcast"
test -r "$source_dir/SKILL.md" &&
  mkdir -p "$skills_dir" &&
  mkdir "$skills_dir/reading-podcast" &&
  cp -R "$source_dir/." "$skills_dir/reading-podcast/"
```

An “already exists” message leaves the installed copy intact. Start a fresh Codex session in the project, attach a PDF approved for processing by your chosen agent, and ask: **“Use $reading-podcast to turn the entire attached PDF into a two-host study podcast. Save the MP3 and cited transcript in this project.”**

## Suggested system setup

| What you want to do | What to have ready |
| --- | --- |
| Install the skill and prepare a script | Git, a skill-capable agent such as Codex, a PDF reader available to the agent, and a writable project folder. |
| Generate speech on this Mac | Apple silicon and macOS 15 or newer for oMLX. A practical reference is an M4 Pro with 24 GB unified memory, the configuration used for the pilot. |
| Store the local model and audio | The 8-bit CustomVoice model is listed at about 3.08 GB. Budget **10 GB free as a starting allowance** for the model, audio and temporary files. Longer runs and a local transcription model can need more. |
| Use an existing speech service | An authorized endpoint or local command, the model ID, and two supported voices. The machine running inference carries the model's hardware requirements. |
| Assemble and check the episode | An audio encoder/decoder such as FFmpeg, playback for listening, and optionally a local transcriber for spotting dropped words. |

See the [oMLX installation guide](https://github.com/jundot/omlx#install) and [8-bit Qwen3-TTS model card](https://huggingface.co/mlx-community/Qwen3-TTS-12Hz-1.7B-CustomVoice-8bit).

## Try one local voice

Already running oMLX? Use the port in its settings and the exact identifier shown for your installed CustomVoice model. For a new Mac setup, the [official oMLX release](https://github.com/jundot/omlx/releases) installs in Applications. Open it, select the model directory and start the local server. If you prefer Homebrew and already have it installed, the alternative install command is:

```sh
brew tap jundot/omlx https://github.com/jundot/omlx && brew install jundot/omlx/omlx
```

With the model available and the server running, the following command sends one sample sentence to the local speech endpoint and writes a WAV in the current directory. Use an empty output directory for the test. The example assumes the default port and a local server configured to accept this request. If your server requires authentication, use your locally configured authenticated client.

```sh
curl --fail --show-error --silent --noproxy '*' \
  http://127.0.0.1:8000/v1/audio/speech \
  -H 'Content-Type: application/json' \
  --data '{"model":"Qwen3-TTS-12Hz-1.7B-CustomVoice-8bit","input":"Welcome to the reading podcast.","voice":"Sohee","language":"English","response_format":"wav"}' \
  --output podcast-voice-test.wav
```

Play the file and confirm that the line is intelligible. For the episode, the agent uses the reviewed dialogue turn by turn, alternates the two selected voices, assembles the MP3, and checks the result against the transcript.
