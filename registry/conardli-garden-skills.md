# ConardLi/garden-skills

[← back to the registry](README.md) · [← back to the atlas](../README.md)

ConardLi's open-source Skills collection, featuring web design, knowledge retrieval, image generation, and more.

| | |
|---|---|
| Repo | https://github.com/ConardLi/garden-skills |
| Skills published | 8 |
| Installed here | 0 |
| Stars / forks | 16,725 / 1,860 |
| License | MIT |
| Last push | 2026-12-13 |
| Scanned at commit | `bd5d426380cf` |
| Status | **Not installed** |
| Starred | 2026-09-07 |

> evaluated, not installed — overlaps the existing design pile

**Installing every skill here would add ~1,457 tokens** to every system prompt, before one of them fires. See [../reports/context-cost.md](../reports/context-cost.md) for what the installed library already costs.

## Skills

✅ installed here · ⚠️ a different skill already holds this name · — not on this disk

| Skill | On disk | Trigger | Size | Desc tokens | Description |
|---|:---:|:---:|---:|---:|---|
| `beautiful-article` | — | auto | 80 KB | 201 | 把用户提供的素材（网页 URL / PDF / DOCX / Markdown / 纯文本 / 截图 / 粘贴材料）编辑、设计成一篇美丽的、可离线打开和分享的**单文件 HTML 网页文章**。基于 reacticle 组件协议：不手写裸 HTML/CSS，而用语义组件 + 受主题约束的 Raw… |
| `figure-studio` | — | auto | 53 KB | 299 | 用代码画图，一份结构文件出三种交付物：可点击探索的单文件交互 HTML、按期刊栏宽/幻灯片/小红书排好版的出版图（SVG、PDF、PNG），以及连线吸附在形状上、能直接改的 PPTX、draw.io、Excalidraw。覆盖系统架构图、C4、泳道流程、时序图、数据流、状态机、ER 图、UML 类… |
| `gpt-image-2` | — | auto | 65 KB | 146 | 面向 GPT Image 2 的图像生成 / 编辑技能。可在 3 种环境下使用：(A) Garden 本地模式，通过 OpenAI 兼容接口直接出图并落盘；(B) Host-Native 模式，把本 Skill 当作提示词工程指引，把渲染好的 prompt 交给宿主 Agent 自带的图像工具出图… |
| `kb-retriever` | — | auto | 28 KB | 96 | 面向本地知识库目录的检索和问答助手。核心流程：(1)分层索引导航 (2)遇到PDF/Excel时必须先读取references学习处理方法 (3)处理文件后再检索。按文件类型组合使用 grep、Read、pdfplumber、pandas 进行渐进式检索，避免整文件加载。用户问题涉及"从知识库目录… |
| `motion-showreel` | — | auto | 76 KB | 99 | 用代码制作图形、文字或界面动画视频，输出 MP4 和可编辑源码，最长 20 分钟。适用于动效作品集、产品片、UI 动效、动态排版、Logo 片头、生成艺术与讲解视频；支持独立选择 BGM/音效来源、用户口播，以及用用户提供的口播稿通过 TTS 合成语音。不用于实拍制作、写实人物生成或一般视频剪辑。 |
| `sound-studio` | — | auto | 34 KB | 233 | 生成、查找、混音和交付音频文件：离线合成音效、UI 提示音、游戏音效包、转场 whoosh/riser/impact、片头 stinger、可无缝循环的环境声和短配乐；从 Pixabay、Freesound、Mixkit、Kenney 搜索免费音效，下载后测量并记录授权与署名；用一份 JSON 做… |
| `web-design-engineer` | — | auto | 91 KB | 114 | Build or redesign polished browser-rendered visual artifacts with HTML/CSS/JavaScript/React: pages, dashboards, prototypes, slide decks, animations,… |
| `web-video-presentation` | — | auto | 59 KB | 269 | 把一篇文章或口播稿，做成"看起来像视频"的点击驱动 16:9 网页演示，可选合成口播音频。流程：原始文章 → **一次产出**口播稿 + outline 开发计划 → 用户**一次对齐** 5 件事（稿子 / outline / 主题 / 素材 / 开发模式）→ 网页开发（逐章 / 顺序 / 并行… |

## Installing one of these

```bash
git clone --depth 1 https://github.com/ConardLi/garden-skills.git /tmp/conardli-garden-skills
cp -r /tmp/conardli-garden-skills/<path-from-the-table-above> ~/.claude/skills/
```

Copy the whole skill directory, not just `SKILL.md` — the `Size` column counts sibling files, and a skill whose siblings are missing has dangling links. The upstream `npx skills@latest add ConardLi/garden-skills` installs the entire repo through a shared store; see [../reports/health.md](../reports/health.md) for why that store is avoided here.
