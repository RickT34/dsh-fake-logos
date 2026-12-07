# dsh-fake-logos

[English](README.md) | 中文

一个轻量级的 [DeepSeek Harness (DSH)](https://github.com/deepseek-ai/deepseek-harness) Web UI 插件，用于将界面上的 DeepSeek Harness 侧边栏 Logo、文字标和首页标题图标替换为其他 AI 编程产品、自定义 SVG/图片与文字，或完全隐藏。

## 功能特性

- **内置 85 款常见产品 Logo 预设**：每款均含单色矢量图标，其中 62 款另含品牌彩色版，84 款含文字标。完整清单见 [内置预设一览](#内置预设一览)。
- **无（隐藏）模式**：移除侧边栏 Logo、文字标与首页图标；当侧边栏折叠为窄轨时会自动保留一个中性展开图标，不影响点击展开。
- **默认（DSH）模式**：无需卸载插件即可随时切回原生 DeepSeek Harness 品牌样式。
- **完全自定义（Custom）**：
  - 自定义侧边栏品牌文字（留空则仅显示图标）
  - 支持直接粘贴 `<svg>` 矢量代码、填写 `https://` 图片链接，或上传本地 SVG / PNG / JPEG / WebP / GIF 图片（最大 64 KB）
  - 粘贴或上传的 SVG 均会经过严格的元素与属性白名单净化后再渲染和保存
- **独立显示开关**：
  - 替换侧边栏 Logo
  - 替换首页标题图标
  - 关闭首页空白处点击触发的像素鲸鱼动画
  - 单色图标模式（图标自动跟随当前明暗主题的文字颜色）
- **实时生效与持久化**：所有配置通过 DSH 官方配置通道（`ctx.configForms`）持久化到当前 profile，修改即时生效，无需重启服务；关闭或卸载插件后自动恢复原生品牌标识。

## 内置预设一览

以下 85 款预设均可在 **插件 → 品牌 Logo 替换** 中选择，也可在 `cordis.patch.yml` 中通过 `preset` 字段声明。

**彩色**：拥有独立的品牌彩色图标（62 款）。该列为 `—` 的预设没有单独的彩色图稿，复用单色图标，因此「单色图标」开关对其无视觉差异。
**单色**：跟随当前主题文字颜色的 `currentColor` 图标（全部 85 款）。
**文字标**：侧边栏图标旁显示的矢量文字标（84 款）。该列为 `—` 的预设没有文字标图稿，回退为普通文字标签。

### AI 编程工具（13）

| 品牌 | `preset` ID | 彩色 | 单色 | 文字标 |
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

### 国产 AI 编程工具（5）

| 品牌 | `preset` ID | 彩色 | 单色 | 文字标 |
| --- | --- | :---: | :---: | :---: |
| WorkBuddy | `workbuddy` | ✅ | ✅ | ✅ |
| CodeBuddy | `codebuddy` | ✅ | ✅ | ✅ |
| CodeGeeX | `codegeex` | ✅ | ✅ | ✅ |
| Qoder | `qoder` | ✅ | ✅ | ✅ |
| CodeFlicker | `codeflicker` | ✅ | ✅ | ✅ |

### 国际 AI 编程工具 / Agent（12）

| 品牌 | `preset` ID | 彩色 | 单色 | 文字标 |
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

### 国产大模型厂商（30）

| 品牌 | `preset` ID | 彩色 | 单色 | 文字标 |
| --- | --- | :---: | :---: | :---: |
| DeepSeek | `deepseek` | ✅ | ✅ | ✅ |
| Qwen（通义千问） | `qwen` | ✅ | ✅ | ✅ |
| Kimi | `kimi` | ✅ | ✅ | ✅ |
| Moonshot AI（月之暗面） | `moonshot` | — | ✅ | ✅ |
| Zhipu（智谱） | `zhipu` | ✅ | ✅ | ✅ |
| ChatGLM | `chatglm` | ✅ | ✅ | ✅ |
| MiniMax | `minimax` | ✅ | ✅ | ✅ |
| Doubao（豆包） | `doubao` | ✅ | ✅ | ✅ |
| Hunyuan（腾讯混元） | `hunyuan` | ✅ | ✅ | ✅ |
| Wenxin（文心） | `wenxin` | ✅ | ✅ | ✅ |
| Baichuan（百川） | `baichuan` | ✅ | ✅ | ✅ |
| StepFun（阶跃星辰） | `stepfun` | ✅ | ✅ | ✅ |
| Spark（讯飞星火） | `spark` | ✅ | ✅ | ✅ |
| Yi（零一万物） | `yi` | ✅ | ✅ | ✅ |
| Xiaomi MiMo | `xiaomimimo` | — | ✅ | ✅ |
| LongCat | `longcat` | ✅ | ✅ | ✅ |
| Tiangong（天工） | `tiangong` | ✅ | ✅ | ✅ |
| InternLM | `internlm` | ✅ | ✅ | ✅ |
| AI360 | `ai360` | ✅ | ✅ | ✅ |
| Yuanbao（腾讯元宝） | `yuanbao` | ✅ | ✅ | ✅ |
| Jimeng（即梦） | `jimeng` | ✅ | ✅ | ✅ |
| SenseNova（商汤日日新） | `sensenova` | ✅ | ✅ | ✅ |
| Ant Ling | `ling` | ✅ | ✅ | ✅ |
| Kwaipilot | `kwaipilot` | ✅ | ✅ | ✅ |
| Volcengine（火山引擎） | `volcengine` | ✅ | ✅ | ✅ |
| Bailian（阿里云百炼） | `bailian` | ✅ | ✅ | ✅ |
| ModelScope（魔搭） | `modelscope` | ✅ | ✅ | ✅ |
| PPIO | `ppio` | ✅ | ✅ | ✅ |
| SiliconFlow（硅基流动） | `siliconcloud` | ✅ | ✅ | ✅ |
| iFlytek（讯飞开放平台） | `iflytekcloud` | ✅ | ✅ | ✅ |

### 国际大模型厂商（17）

| 品牌 | `preset` ID | 彩色 | 单色 | 文字标 |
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

### 图像 / 视频 / 语音（8）

| 品牌 | `preset` ID | 彩色 | 单色 | 文字标 |
| --- | --- | :---: | :---: | :---: |
| Kling（可灵） | `kling` | ✅ | ✅ | ✅ |
| Vidu | `vidu` | ✅ | ✅ | ✅ |
| Hailuo（海螺） | `hailuo` | ✅ | ✅ | ✅ |
| Sora | `sora` | ✅ | ✅ | ✅ |
| Runway | `runway` | — | ✅ | ✅ |
| Midjourney | `midjourney` | — | ✅ | ✅ |
| Suno | `suno` | — | ✅ | ✅ |
| ElevenLabs | `elevenlabs` | — | ✅ | ✅ |

## 安装方式

### 通过 npm 安装（推荐）

在 DeepSeek Harness Web 界面中：

1. 打开左侧边栏的 **插件（Plugins）**。
2. 点击 **添加插件（Add plugin）**，输入 `dsh-fake-logos` 并安装。
3. 启用 **品牌 Logo 替换**（若客户端未自动热加载，刷新一次浏览器页面即可）。

或通过命令行安装：

```bash
dsh plugin add dsh-fake-logos
```

### 通过 GitHub 安装

在 **插件 → 添加插件** 中输入：

```text
github:RickT34/dsh-fake-logos
```

### 本地目录开发安装

```bash
git clone git@github.com:RickT34/dsh-fake-logos.git
```

在 **插件 → 添加插件** 中填入本地克隆目录的绝对路径即可。

## 使用方法

- 在左侧栏打开 **插件 → 品牌 Logo 替换**，即可选择预设、配置自定义图标/文字或调整各项开关。
- 也可以在 **设置 → 通用 → 品牌 Logo 替换** 中点击 **配置** 快捷跳转。

### 配置项说明（`cordis.patch.yml`）

所有配置项均为实时（volatile）字段，既可在界面中修改，也可在 profile 的 `cordis.patch.yml` 中声明：

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `preset` | `'default' \| 'none' \| 'codex' \| 'claude' \| …（共 85 款品牌预设，见上文）… \| 'custom'` | `'codex'` | 当前启用的品牌预设 |
| `monochrome` | `boolean` | `false` | 预设图标是否以单色（`currentColor`）渲染 |
| `replaceSidebar` | `boolean` | `true` | 是否替换侧边栏图标与文字标 |
| `replaceHero` | `boolean` | `true` | 是否替换首页标题图标 |
| `hideHomeWhale` | `boolean` | `true` | 是否关闭首页空白处点击触发的像素鲸鱼画布 |
| `customName` | `string` | `''` | 自定义侧边栏文字（仅在 `preset: 'custom'` 时生效） |
| `customIcon` | `string` | `''` | 自定义净化后的 `<svg>`、`https://` 或 `data:image/...` 图标（仅在 `preset: 'custom'` 时生效） |

## 兼容性与已知限制

- 适配 DeepSeek Harness Web UI（`>=0.2.2-rc.1 <0.3.0`）与 Node.js `>=20`。
- 浏览器标签页标题（`document.title`）由 DSH 构建参数 `DSH_CLIENT_TITLE` 控制，本插件不修改标签页标题。
- 自定义上传的图片以 Data URL 形式保存在 profile 配置中，建议使用轻量图片（最大 64 KB）。

## 开源协议与第三方版权说明

- 本插件代码基于 [MIT License](LICENSE) 开源。
- 内置产品矢量 Logo 图标来源为 [`@lobehub/icons-static-svg`](https://github.com/lobehub/lobe-icons)（`v1.107.0`，MIT 协议），完整声明见 [LICENSE-THIRD-PARTY.md](LICENSE-THIRD-PARTY.md)。
- 所有产品名称、Logo 与商标均归其各自所有者所有，仅用于个人界面自定义展示。
