# dsh-fake-logos

English | [中文](README.zh.md)

A lightweight [DeepSeek Harness (DSH)](https://github.com/deepseek-ai/deepseek-harness) Web UI plugin that replaces the DeepSeek Harness sidebar logo, wordmark, and home hero mark with another AI coding tool's logo, a custom SVG/image and label, or hides the branding completely.

## Features

- **85 built-in brand presets** — vector marks with a monochrome variant each, a brand-color variant for 62 of them, and a wordmark for all but one. See [Built-in presets](#built-in-presets) for the full list.
- **Hide branding (`None`)**: Removes the sidebar logo, sidebar wordmark, and home hero mark. When the sidebar is collapsed to its icon rail, a neutral expand icon stays visible so the toggle button remains usable.
- **Restore default (`Default`)**: Keep the native DeepSeek Harness branding without uninstalling the plugin.
- **Custom brand (`Custom`)**:
  - Set a custom text label (or leave blank for an icon-only look)
  - Paste inline `<svg>` markup, enter an `https://` image URL, or upload an SVG / PNG / JPEG / WebP / GIF file (up to 64 KB)
  - Uploaded and pasted SVGs are sanitized against an element and attribute allowlist before rendering and saving
- **Granular display toggles**:
  - Replace sidebar logo
  - Replace home hero mark
  - Disable the blank-home click-triggered pixel whale animation
  - Monochrome icon mode (inherits the active theme's text color)
- **Instant persistence**: Changes apply immediately through DSH's profile settings document (`ctx.configForms`) with no page reload or server restart required. Disabling or uninstalling the plugin immediately restores the default DeepSeek Harness branding.

## Built-in presets

All 85 presets below are selectable from **Plugins → Brand logo switcher**, or declaratively via the `preset` field in `cordis.patch.yml`.

**Color** — a dedicated brand-color mark (62 presets). Where this column is `—`, the preset has no separate color artwork and reuses the monochrome mark, so the **Monochrome icon** toggle makes no visible difference.
**Mono** — a `currentColor` mark that follows the active theme's text color (all 85).
**Wordmark** — a vector wordmark shown next to the mark in the sidebar (84). Where this column is `—`, the preset has no wordmark artwork and falls back to a plain text label.

### AI coding tools (13)

| Brand | `preset` ID | Color | Mono | Wordmark |
| --- | --- | :---: | :---: | :---: |
| Codex | `codex` | ✅ | ✅ | ✅ |
| Claude | `claude` | ✅ | ✅ | ✅ |
| Claude Code | `claudecode` | ✅ | ✅ | ✅ |
| OpenCode | `opencode` | — | ✅ | ✅ |
| Antigravity | `antigravity` | ✅ | ✅ | ✅ |
| Cursor | `cursor` | — | ✅ | ✅ |
| OpenAI | `openai` | — | ✅ | ✅ |
| Gemini | `gemini` | ✅ | ✅ | ✅ |
| GitHub Copilot | `copilot` | — | ✅ | ✅ |
| Windsurf | `windsurf` | — | ✅ | ✅ |
| Cline | `cline` | — | ✅ | ✅ |
| Kiro | `kiro` | ✅ | ✅ | ✅ |
| Trae | `trae` | ✅ | ✅ | ✅ |

### Chinese AI coding tools (5)

| Brand | `preset` ID | Color | Mono | Wordmark |
| --- | --- | :---: | :---: | :---: |
| WorkBuddy | `workbuddy` | ✅ | ✅ | ✅ |
| CodeBuddy | `codebuddy` | ✅ | ✅ | ✅ |
| CodeGeeX | `codegeex` | ✅ | ✅ | ✅ |
| Qoder | `qoder` | ✅ | ✅ | ✅ |
| CodeFlicker | `codeflicker` | ✅ | ✅ | ✅ |

### International AI coding tools / agents (12)

| Brand | `preset` ID | Color | Mono | Wordmark |
| --- | --- | :---: | :---: | :---: |
| Gemini CLI | `geminicli` | ✅ | ✅ | ✅ |
| Devin | `devin` | ✅ | ✅ | ✅ |
| Amp | `amp` | ✅ | ✅ | ✅ |
| Goose | `goose` | — | ✅ | ✅ |
| Kilo Code | `kilocode` | — | ✅ | ✅ |
| Roo Code | `roocode` | — | ✅ | ✅ |
| OpenHands | `openhands` | ✅ | ✅ | ✅ |
| Phind | `phind` | — | ✅ | ✅ |
| Poolside | `poolside` | ✅ | ✅ | ✅ |
| Zencoder | `zencoder` | ✅ | ✅ | ✅ |
| Command Code | `commandcode` | — | ✅ | ✅ |
| v0 | `v0` | — | ✅ | — |

### Chinese model vendors (30)

| Brand | `preset` ID | Color | Mono | Wordmark |
| --- | --- | :---: | :---: | :---: |
| DeepSeek | `deepseek` | ✅ | ✅ | ✅ |
| Qwen | `qwen` | ✅ | ✅ | ✅ |
| Kimi | `kimi` | ✅ | ✅ | ✅ |
| Moonshot AI | `moonshot` | — | ✅ | ✅ |
| Zhipu | `zhipu` | ✅ | ✅ | ✅ |
| ChatGLM | `chatglm` | ✅ | ✅ | ✅ |
| MiniMax | `minimax` | ✅ | ✅ | ✅ |
| Doubao | `doubao` | ✅ | ✅ | ✅ |
| Hunyuan | `hunyuan` | ✅ | ✅ | ✅ |
| Wenxin | `wenxin` | ✅ | ✅ | ✅ |
| Baichuan | `baichuan` | ✅ | ✅ | ✅ |
| StepFun | `stepfun` | ✅ | ✅ | ✅ |
| Spark | `spark` | ✅ | ✅ | ✅ |
| Yi | `yi` | ✅ | ✅ | ✅ |
| Xiaomi MiMo | `xiaomimimo` | — | ✅ | ✅ |
| LongCat | `longcat` | ✅ | ✅ | ✅ |
| Tiangong | `tiangong` | ✅ | ✅ | ✅ |
| InternLM | `internlm` | ✅ | ✅ | ✅ |
| AI360 | `ai360` | ✅ | ✅ | ✅ |
| Yuanbao | `yuanbao` | ✅ | ✅ | ✅ |
| Jimeng | `jimeng` | ✅ | ✅ | ✅ |
| SenseNova | `sensenova` | ✅ | ✅ | ✅ |
| Ant Ling | `ling` | ✅ | ✅ | ✅ |
| Kwaipilot | `kwaipilot` | ✅ | ✅ | ✅ |
| Volcengine | `volcengine` | ✅ | ✅ | ✅ |
| Bailian | `bailian` | ✅ | ✅ | ✅ |
| ModelScope | `modelscope` | ✅ | ✅ | ✅ |
| PPIO | `ppio` | ✅ | ✅ | ✅ |
| SiliconFlow | `siliconcloud` | ✅ | ✅ | ✅ |
| iFlytek | `iflytekcloud` | ✅ | ✅ | ✅ |

### International model vendors (17)

| Brand | `preset` ID | Color | Mono | Wordmark |
| --- | --- | :---: | :---: | :---: |
| xAI | `xai` | — | ✅ | ✅ |
| Grok | `grok` | — | ✅ | ✅ |
| Meta AI | `metaai` | ✅ | ✅ | ✅ |
| Mistral | `mistral` | ✅ | ✅ | ✅ |
| Perplexity | `perplexity` | ✅ | ✅ | ✅ |
| Cohere | `cohere` | ✅ | ✅ | ✅ |
| NVIDIA | `nvidia` | ✅ | ✅ | ✅ |
| Groq | `groq` | — | ✅ | ✅ |
| Ollama | `ollama` | — | ✅ | ✅ |
| Hugging Face | `huggingface` | ✅ | ✅ | ✅ |
| OpenRouter | `openrouter` | ✅ | ✅ | ✅ |
| Together AI | `together` | ✅ | ✅ | ✅ |
| Fireworks | `fireworks` | ✅ | ✅ | ✅ |
| DeepInfra | `deepinfra` | ✅ | ✅ | ✅ |
| Cerebras | `cerebras` | ✅ | ✅ | ✅ |
| Stability | `stability` | ✅ | ✅ | ✅ |
| Replicate | `replicate` | — | ✅ | ✅ |

### Image / video / speech (8)

| Brand | `preset` ID | Color | Mono | Wordmark |
| --- | --- | :---: | :---: | :---: |
| Kling | `kling` | ✅ | ✅ | ✅ |
| Vidu | `vidu` | ✅ | ✅ | ✅ |
| Hailuo | `hailuo` | ✅ | ✅ | ✅ |
| Sora | `sora` | ✅ | ✅ | ✅ |
| Runway | `runway` | — | ✅ | ✅ |
| Midjourney | `midjourney` | — | ✅ | ✅ |
| Suno | `suno` | — | ✅ | ✅ |
| ElevenLabs | `elevenlabs` | — | ✅ | ✅ |

## Installation

### From npm (recommended)

In the DeepSeek Harness Web UI:

1. Open **Plugins** in the left sidebar.
2. Click **Add plugin**, enter `dsh-fake-logos`, and install.
3. Enable **Brand logo switcher** (refresh the browser tab once if the UI has not loaded the new client bundle yet).

Or via CLI:

```bash
dsh plugin add dsh-fake-logos
```

### From GitHub

In **Plugins → Add plugin**, enter:

```text
github:RickT34/dsh-fake-logos
```

### From a local checkout

```bash
git clone git@github.com:RickT34/dsh-fake-logos.git
```

In **Plugins → Add plugin**, enter the absolute path to the cloned directory.

## Usage

- Open **Plugins → Brand logo switcher** to pick a preset, customize your icon/text, or adjust display toggles.
- You can also jump there from **Settings → General → Brand logo → Configure**.

### Configuration schema (`cordis.patch.yml`)

All options are volatile and editable in the UI, or declaratively in your profile's `cordis.patch.yml`:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `preset` | `'default' \| 'none' \| 'codex' \| 'claude' \| … (85 brand presets, see above) … \| 'custom'` | `'codex'` | Active brand preset |
| `monochrome` | `boolean` | `false` | Render preset icons in monochrome (`currentColor`) |
| `replaceSidebar` | `boolean` | `true` | Replace the sidebar brand mark and wordmark |
| `replaceHero` | `boolean` | `true` | Replace the home hero brand mark |
| `hideHomeWhale` | `boolean` | `true` | Suppress the blank-home click-triggered pixel whale canvas |
| `customName` | `string` | `''` | Custom sidebar text label (used when `preset` is `'custom'`) |
| `customIcon` | `string` | `''` | Custom sanitized `<svg>`, `https://` URL, or `data:image/...` URL (used when `preset` is `'custom'`) |

## Compatibility & Limitations

- Targets DeepSeek Harness Web UI (`>=0.2.2-rc.1 <0.3.0`) and Node.js `>=20`.
- Browser tab title (`document.title`) is controlled by the DSH build configuration (`DSH_CLIENT_TITLE`) and is not modified by this plugin.
- Custom uploaded images are stored as data URLs in profile configuration; keep files small (max 64 KB).

## License & Third-Party Attribution

- Plugin code is licensed under the [MIT License](LICENSE).
- Built-in product vector logos are sourced from [`@lobehub/icons-static-svg`](https://github.com/lobehub/lobe-icons) (`v1.107.0`, MIT License). See [LICENSE-THIRD-PARTY.md](LICENSE-THIRD-PARTY.md) for full notices.
- All product names, logos, and trademarks belong to their respective owners and are included solely for personal UI customization.
