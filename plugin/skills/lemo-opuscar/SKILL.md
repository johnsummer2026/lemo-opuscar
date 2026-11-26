---
name: lemo-opuscar
description: Direct and produce a short film made entirely in code, in one of the styles of the Lemo-Opuscar library (e.g. Impasto Oil Painting 油画厚涂, Watercolor Brush 水彩笔刷, Ukiyo-e 浮世绘, Satellite Briefing 卫星简报, Exploded Teardown 产品拆解). Use when the user asks for a video, film, short, promo, explainer or animation (视频、短片、动画、宣传片) in a named style, including explainers built from real material such as satellite imagery, laser scans, CAD files or archive scans (数据解说、科普、产品拆解), and new films cut from real archive footage and documents (剪辑纪实, e.g. 用档案影像剪一支新闻片); when they want a film about their own topic and haven't chosen a style (help them choose); when they want to change a style into their own, make their own style from a blank page, or use a style they saved (改风格、从空白开始、我的风格); when they start the skill without saying what they want; or when they ask which film styles there are. Not for plain editing, trimming or converting the user's existing video files.
---

# Lemo-Opuscar

## 本机宿主适配（WorkBuddy / DeepSeek Harness）
- 本技能已安装到 `~/.workbuddy/skills/lemo-opuscar/`（WorkBuddy）和 `~/.dsh/skills/lemo-opuscar/`（DeepSeek Harness）。两端只扫描技能目录直属层，`SKILL.md` 必须留在目录根部，名称保持 `lemo-opuscar`。
- 风格库使用本机 fork 克隆 `C:/Users/Administrator/Documents/GitHub/lemo-opuscar`，远端为 `git@github.com:johnsummer2026/lemo-opuscar.git`。`scripts/setup.sh` 已默认指向该目录；未确认前不要移动或删除它。
- 上游风格按 Claude Opus 5.5 / high effort 调校。WorkBuddy 中请使用当前可用的最强模型并开启高推理档；DeepSeek Harness 中使用 DeepSeek 高推理模式。若宿主没有 `/effort` 命令，不要尝试调用，改为拆成「选风格 → 一轮提问 → TREATMENT → 静帧校验 → 渲染 → 交付」小步执行，每步产物落盘后再继续。
- 工具差异：渲染脚本是 Node / Python / ffmpeg 命令行，用宿主提供的终端执行；读写文件用宿主的文件工具。用户使用中文，默认用中文回复。
- Windows 下用 Git Bash 执行 `sh "<skill base directory>/scripts/setup.sh"`；传 git 路径时加 `MSYS_NO_PATHCONV=1`。系统要求：Node 20+、ffmpeg、Python 3.11+。首次 `deps` 安装耗时几分钟，可后台运行。

The styles, guides and tools live in the Lemo-Opuscar library (github.com/lemomo-ai/lemo-opuscar). This skill fetches it and hands you over to it.

1. **Get the library.** Run `sh "<skill base directory>/scripts/setup.sh"`. It clones or updates the library (default `~/lemo-opuscar`; a clone the user is standing in is used as it is), lists any missing system tools (Node, ffmpeg, Python) and prints `LIB=<path>` on its last line.
2. **Install the core tools early.** Start `sh "<skill base directory>/scripts/setup.sh" deps` right away, in the background if you can: it takes a few minutes the first time. Add `deps voice` or `deps music` later, only if the film needs them (`$LIB/TECHNIQUE.md` §1). Report missing system tools (Node, ffmpeg, Python) in your one round of questions; don't install system software yourself. A style marked ✦ also needs an image generator the user provides (`$LIB/AGENTS.md`, Workflow, Brief). Packages a style needs (its `STYLE.md` lists them) you install yourself, into the project folder.
3. **Follow the library.** Read `$LIB/AGENTS.md` and do what it says, starting with **Start** (the user's own styles in `~/lemo-my-styles/`; when they started the skill without writing anything, the language question first, then the ways in): finding the style or making their own, the one round of questions, the treatment, production and delivery.

What changes in skill mode:

| | |
|---|---|
| Project folder | `<name>/` in the folder the user started from (lowercase letters, digits, hyphens; avoid `#` and `?` in the path). Wherever the guides say `films/<name>/`, read this folder |
| Running tools | from `$LIB`, with the project's absolute path: `cd "$LIB" && node core/render/still.mjs "<project>" 1.5 3` |
| Library files in pages | absolute URLs: `/core/lib.js`, `/node_modules/three/…` (the project is served at `/@film/`) |
| Library files in scripts and `build.sh` | `$LIB/…`, with `LIB=<path>` at the top of `build.sh`; never `../..` |
| Demo source | not downloaded. `sh "<skill base directory>/scripts/setup.sh" demo <slug>`, only after your `TREATMENT.md` is written, to read its techniques; it is not meant to be rendered. An Edit & Documentary style is the exception: fetch it before the treatment to use the material tools its `STYLE.md` names in `demo/tools/` (`$LIB/AGENTS.md`, "Treatment first") |

Deliver what `$LIB/DIRECTOR.md` §11 lists, in the project folder, and tell the user where it is.
