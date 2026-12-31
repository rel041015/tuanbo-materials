# awesome-muse-skills 筛选报告（团播向）

> 研读日期：2026-12-31。只读研读，未安装、未运行任何代码。方法：读 README/stats.json/catalog.csv 全量目录（3486 条），按团播关键词筛选，未逐个读全部 SKILL.md。

## 1. 仓库总览

- **规模**：共 3486 个技能 = 951 个原创（`skills/`，36 类）+ 2535 个导入（`skills-imported/`，30 类），stats.json 更新于 2026-12-30。
- **组织**：每个技能一个目录 + `SKILL.md`（YAML frontmatter 的 name/description + Markdown 指令，开放 Agent Skills 格式）；根目录有 `catalog.csv`（全量目录）、`skills.json`/`skills-imported.json`（索引）、`website/`（在线目录站）、`bundles/`（3 个精选组合包：creator-video-stack、x-growth-stack、anti-slop-design-stack）。
- **质量观察**：
  - 原创部分是纯 Markdown 文档（MIT），导入部分是带署名的固定快照，保留上游许可证，安装前要看各自文件夹的署名/许可；README 声明 2026-12-27 移除了 25 个攻击执行类导入，并有 SECURITY.md。
  - **批量导入痕迹明显**：导入占 73%，其中 general 487、design 291、data 252、ai-agents 251、media 127、writing 137——大量是给程序员/企业的（Azure、测试、DevOps、科学计算），与团播无关。
  - **重复**：185 个技能名重复出现（agentic-wallet 出现 9 次、notebooklm 5 次、mcp-builder/skill-creator/code-review 各 4 次；transcribe 有两份一模一样的描述），338 条描述为空或近空（多为 higgsfield、azure 系列）。同名技能要挑来源清楚的那份，别全装。
  - **没有 OBS/直播推流技能**：全目录搜 live/stream/obs 只有 Obsidian 笔记和云观测类，没有直播运营、OBS 配置相关技能；最接近直播的是 douyin-aigc-ops（抖音账号运营）。
  - 仓库自带 `bundles/creator-video-stack` 是官方精选的视频创作者组合（策略→钩子→脚本→制作→剪辑→封面→分发每步一个），筛选时重点参考了它。

## 2. 推荐清单（13 个）

优先级：★★★ 先装 / ★★ 值得装 / ★ 按需。路径为仓库内相对路径。

| 技能 | 优先级 | 做什么 | 团播场景 | 为什么值得装 |
|---|---|---|---|---|
| `douyin-aigc-ops`（skills/，原创） | ★★★ | 抖音 AIGC 账号全流程：定位、选题、3 秒钩子脚本、标题/封面、发布节奏、评论互动、周数据复盘，含 AI 内容标识与合规 | 团播账号日常运营、切片选题、标题封面、周复盘 | 全目录唯一直接对口抖音的技能，正好覆盖 Jordan 的选题—脚本—封面—复盘闭环；原创纯文档、仅 83 行，好审 |
| `capcut-edit`（skills-imported/，导入） | ★★★ | 直接读写剪映/CapCut 工程：字幕、时间轴、变速、音量、模板、动画，长视频切短 | 直播回放切切片、批量改字幕/模板 | 团播切片主力工具是剪映，能程序化改工程文件等于批量出片；注意是导入快照，装前读全文与许可 |
| `short-form-video`（skills-imported/，导入） | ★★★ | 竖屏短视频规格：各平台安全区、上传规格、时长策略、钩子、字幕 | 切片/预告片的构图安全区、字幕位置 | 直接补网感封面规范缺的“平台 UI 遮挡区”数据，和封面规范配套用 |
| `thumbnail-maker`（skills/，原创） | ★★ | 高点击封面：构图、文字、情绪、平台优化 | 团播封面/切片封面 | 与已存的封面网感规范互补（它讲通用点击率逻辑，规范讲抖音网感）；和 baoyu-cover-image 分工：这个定构图策略，那个执行生成 |
| `subtitle-pro`（skills/，原创） | ★★ | 字幕制作：时间轴、格式标准、SRT/VTT 流程、质检 | 切片字幕规范化、双语字幕 | 切片字幕是高频活，有标准流程少返工；与 Whisper/WhisperX 转写搭配（转写出文本，它管格式质检） |
| `ffmpeg-pro`（skills/，原创） | ★★ | FFmpeg 全能：转码、压缩、裁剪、字幕烧录、推流、批处理 | 批量转竖版、烧字幕、压体积、抽帧选封面 | 切片批处理的底层工具，和 20 工具清单里的 FFmpeg 对应；纯文档指令，无付费 |
| `video-editor`（skills/，原创） | ★★ | 剪辑思维：叙事结构、节奏、剪切点、声音设计、调色流程 | 切片剪辑决策、高光段落取舍 | 补“怎么剪好看”的判断层，capcut-edit/ffmpeg 是执行层；creator-video-stack 官方选它做剪辑位 |
| `talking-head-guide`（skills-imported/，导入） | ★★ | 口播类剪辑指南：单人/多人对话驱动剪辑 | 团播多人对话切片、访谈式环节切片 | 团播切片本质是多人说话，剪切点逻辑和普通短视频不同，这个正对口 |
| `copywriter`（skills/，原创） | ★★ | 文案：标题、钩子、行动号召 | 直播标题、切片标题、开场话术钩子 | creator-video-stack 官方选它管钩子/标题；和 douyin-aigc-ops 的 3 秒钩子互补 |
| `promptforge`（skills/，原创） | ★ | AI 短视频分镜、五段电影提示词、角色一致性表、HTML 预览 | 团播宣传片/剧情小视频分镜 | 与已装 muse-video-prompt 有重叠（六段式），它强在分镜和角色一致性；按需，二选一为主 |
| `claude-real-video`（skills-imported/，导入） | ★ | “看”视频：抽场景帧+转写后分析总结 | 拆解同行爆款团播/切片、复盘自己回放 | 热点学习和竞品拆解的工具；注意可能依赖外部转写服务，装前确认是否要 key/付费 |
| `audio-cleanup-loudness`（skills/，原创） | ★ | 手机录音清理、与音乐混音到 -14 LUFS、真峰值控制 | 口播/预告配音、切片音量统一 | 切片音量忽大忽小是常见扣分项，这个给量化标准 |
| `social-media-manager`（skills/，原创） | ★ | 内容日历、平台策略、互动、效果报告 | 团播排期表、周/月复盘框架 | 和 douyin-aigc-ops 有重叠（后者更垂直抖音），这个管跨平台排期（抖音+快手）；按需 |

**明确不重复装**：目录里的 `remotion`/`remotion-best-practices`（已装 Remotion 14 技能）、`video-generation`（与 muse-video-prompt 重叠）、`transcribe`/`multimodal-whisper`（系统已有转写技能，且 whisper 仓库已克隆待装）、`markitdown`/`manim`（仓库已克隆）、`banner-design`（baoyu 系列已覆盖）。

## 3. 不推荐 / 跳过类别

- **企业/开发类**（导入大头）：Azure/AWS、DevOps、测试（unit/e2e/mobile-testing 共 100+）、后端、数据库、安全审计——与团播无关，装了只占上下文。
- **科学/学术类**：scientific 135 + ai-research 146（论文、化学、蛋白结构等）——无关。
- **付费/API 依赖类**：fal-ai-media、heygen、higgsfield 系列（描述为空）、sora、venice-*、fish-audio、dubbing（Perso）、upload-post/taisly（第三方发布）——违反不付费原则或要账号授权，跳过；text-to-voice-note/voice-cloning 要 Fish Audio key 或本地模型，按需再议。
- **账号自动化/发布类**：自动发帖、刷量、x-growth-stack——与抖音/快手游客浏览、不登录规则冲突，跳过。
- **同名重复与空描述**：185 个重名、338 条空描述，批量导入未精筛；只按本清单点名装，不整包导入。
- **3D/游戏/Web 特效类**（threejs 系列、godot、webgl）：团播日常用不上，three.js 仓库已克隆备用即可。

## 4. 安装方式（照仓库说明）

仓库 README 给的两种方式：

1. **聊天粘贴（README 的 Quickstart，称 Muse 尚无官方技能安装流程）**：打开 `skills/<name>/SKILL.md`，把内容粘贴进与 Muse 的聊天，并说明“以后我问到某主题就用这个技能，记住它”。
2. **skills.sh CLI**（面向 Claude Code/Cursor/Codex 等）：`npx skills add aicodedecode/awesome-muse-skills --skill <技能名>`，或不带 `--skill` 交互挑选。

对 Jordan 当前环境（已有 `~/workspace/custom-skills/` 41 个技能的装法），实际可行的等价做法是：把选中的技能目录复制到 `~/workspace/custom-skills/<name>/`（只含 SKILL.md 的纯文档技能），装前逐个读全文、查导入技能的署名与许可证、确认无付费/无账号登录依赖。README 也强调：安装前先读技能内容，导入技能保留上游许可证。

建议首批只装 ★★★ 三个（douyin-aigc-ops、capcut-edit、short-form-video），用一周再决定第二批，避免技能互相抢触发。
