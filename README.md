# llm-menu

Bash menus to run **local GGUF models via llama.cpp** on two very different machines:

- **laptop/llm-menu** — Linux (Fedora, native x86_64). Pick a model, start `llama-server`, chat right in the terminal over the OpenAI-compatible API, talk to the tablet's server over Wi-Fi, or open [Le Chat](https://chat.mistral.ai) in your browser.
- **tablet/llm-menu** — Android tablet with Termux + Fedora proot (tested on a Unisoc T616 with 4 GB RAM). Lists GGUF models from inside the proot distro and starts `llama-server` on 0.0.0.0 so the laptop can use it.

No dependencies beyond `llama-cpp` (and `jq` on the laptop). Everything runs offline except the Le Chat shortcut.

## Install

### Laptop (Fedora)

```bash
sudo dnf install -y llama-cpp jq
mkdir -p ~/models   # put *.gguf files here
install -m755 laptop/llm-menu ~/llm-menu
~/llm-menu
```

### Tablet (Termux + Fedora proot)

```bash
proot-distro login fedora -- dnf install -y llama-cpp
mkdir -p ~/models   # inside proot home; visible as /root/models
cp tablet/llm-menu ~/llm-menu && chmod +x ~/llm-menu
./llm-menu
```

## Recommended models (Q4_K_M, December 2026)

| Model | Size | Notes |
|---|---|---|
| [Ministral-8B-Instruct-2410](https://huggingface.co/bartowski/Ministral-8B-Instruct-2410-GGUF) | ~5 GB | best of the set, laptop main |
| [Qwen2.5-7B-Instruct](https://huggingface.co/bartowski/Qwen2.5-7B-Instruct-GGUF) | ~4.4 GB | strongest multilingual/Bulgarian |
| [Mistral-7B-Instruct-v0.3](https://huggingface.co/bartowski/Mistral-7B-Instruct-v0.3-GGUF) | ~4.4 GB | no system prompt support |
| [Ministral-3-3B-Instruct-2512](https://huggingface.co/bartowski/mistralai_Ministral-3-3B-Instruct-2512-GGUF) | ~2.15 GB | good tablet model |
| [Qwen2.5-3B-Instruct](https://huggingface.co/Qwen/Qwen2.5-3B-Instruct-GGUF) | ~2 GB | best 3B for tablet use |

Avoid unverified GGUF conversions: a corrupted weights file loads fine but produces fluent nonsense.

## Known issues

- **Fedora's llama-cpp package ships without the built-in web UI** — that's why chat goes through the terminal client in the script.
- **Tablet: opening a URL in a browser** (`termux-am`, `termux-open-url`) fails on Android 12+ with an outdated Termux app (`Could not connect to socket`; `/system/bin/am` gets a SecurityException). Update Termux from F-Droid or GitHub releases, or use the laptop workaround: `adb connect <ip>:5555 && adb shell am start -a android.intent.action.VIEW -d "https://chat.mistral.ai"`.

Fixed in 2026-12-25: the laptop chat now keeps the full conversation history (assistant replies are appended to the context, streamed live and captured via `tee /dev/tty`; message JSON is built with `jq`, so quotes, backslashes and newlines in your text no longer break the request).

## License

MIT — do whatever you like, attribution appreciated.

**If not me, who? If not today, when?**
