# TechSpeak 第 7 批视频素材导入测试报告：埃隆·马斯克 God Coded 首期对谈精选

## 概览

| 项目 | 内容 |
|---|---|
| 素材 | `musk-god-coded-2026` — 马斯克做客 Tablet Studios《God Coded》首期：上帝、AI、意识与人类的未来（精选开场 278.4s） |
| 演讲者 | Elon Musk 埃隆·马斯克；主持人 Liel Leibovitz（Tablet 主编） |
| 来源 | [B站英文原声 BV1aN16zcEgn](https://www.bilibili.com/video/BV1aN16zcEgn)（bilibili · interview · level 2） |
| 对谈日期 | 2026-12-01 发布（《God Coded》第 1 集，全长 59:03） |
| 音频时长 | 278.4s（4 分 38 秒，mp3 1,113,936B / 16kHz mono 32kbps；由完整 3543.1s 音源裁切） |
| 句子规模 | 57 句 / 768 词 / 语音跨度 277.69s / 实测语速 165.9 wpm → 目标语速 176 wpm |
| 测试日期 | 2026-12-05 |
| 结论 | npm test 71/71 全绿；本地 E2E 184/184；CI 绿；线上资产核验通过；线上 E2E 184/184 ✅ |

---

## 1. 选源与节选策略

### 1.1 “最近一次对谈”核验

以 2026-12-05 为时点检索，多家媒体（IBTimes UK、VINnews、虎嗅、36氪、腾讯新闻等）均把 2026-12-01 上线的《God Coded》首期作为马斯克最新长篇对谈；12 月 2–4 日的报道均为该集内容的后续解读，未发现更晚的长篇对谈。备选源为 2026-11-18 NYT DealBook Summit，本批未采用。

| 来源 | 用途 |
|---|---|
| https://www.ibtimes.co.uk/elon-musk-humanity-created-gods-image-optimus-1836689 | 确认发布日期、场合与核心言论 |
| https://vinnews.com/2026/12/02/elon-musk-recalls-jewish-kindergarten-praises-torah-values-in-interview-about-g-d-and-faith/ | 核对主持人与对谈内容 |
| https://m.huxiu.com/article/4910247.html | 中文全文编译，辅助核对语义与人名 |
| https://36kr.com/p/4096443923498243 | 中文全文编译，辅助核对 OpenAI / Larry Page 等段落 |
| https://elonmuskarchive.org/video/god-coded-tablet-2026 | 英文逐字稿（201 个话轮 / 9,497 词） |
| https://www.bilibili.com/video/BV1aN16zcEgn | B站音源（59:03 / 3543.016s） |

### 1.2 为什么只做开场精选

- 素材库已有 `musk-roadster-event-2026`（产品发布会 / press），本批必须是不同场合，故以 `interview` 类型入库。
- 全片近 9,500 词，且自动逐字稿存在大量话轮交叠与碎裂句（833 句中 53 句无句末标点）；全量导入会产生 “So”“But”“If” 等无效练习句。
- 选取开场 74.4–352.7s：从主持人提问童年存在主义危机开始，到 “more consciousness is better because that means more understanding” 完整收束，语义独立、语速适中、提问与回答俱全，与既有素材的 6–14 分钟精选规模一致。

## 2. 输入与数据链路

| 环节 | 说明 |
|---|---|
| 音频抽取 | yt-dlp 从 B站下载 AAC 源（32,135,168B / 3543.016s）→ ffmpeg 转 16kHz mono mp3（14,172,864B）用于全片转写 → 裁切 74.40s 起、278.30s 长的精选段并重新编码为 1,113,936B |
| 词级时间戳 | faster-whisper `small` / int8 / cpu_threads=2 / beam_size=5 / VAD min_silence 500ms / word_timestamps / language=en / condition_on_previous_text=False；600s 分段 checkpoint，全片 765 段 / 9,711 词，转写总耗时约 26 分钟 |
| 句表重建 | 英文逐字稿解析为 201 个话轮（Musk 100 / Leibovitz 101）→ 句级切分 → 精选原 S1–63，丢弃 7 个碎裂/重复假起句、拆分 1 个超长句、合并 2 个跨碎片句，终稿 **57 句** |
| 对齐仲裁 | `build_musk.py`：带编辑代价的带限 DP（match / substitute / 跳缓存词 / 跳文本词 / 拼 / 拼反）+ 顺序重锚 + 句首语气词并入 + 单调钳制；19 条句号级 OVR 裁决 |
| 导出 | `scripts/video-imports/musk-god-coded-2026.json` → `node scripts/build-video-data.cjs` 汇总进 `techspeak/video-data.js` |

## 3. 时间戳仲裁（本批核心工作）

终稿审计：**未锚定 0 / 未白名单 0 / 非填充前跳 0 / 紧凑超限 0**；57/57 句全部锚定。

### 3.1 本批新增/调整的对齐能力

| 规则 | 说明 |
|---|---|
| 带限 DP 对齐 | 旧贪心逐 consumed-word 决策在本集高重复口语上易级联失败；改为 `n×(n+34)` 编辑代价矩阵，允许跳词、替换与近形合并/拆分，并输出全部 op 供审计 |
| 首/末词保护 | 首词不允许在 `j=0` 被空跳；末个实词漏读加罚，防止句子提前结束、下一句被迫跳到后文重复词 |
| 前跳代价 | 句前跳过词代价高于句内“缺”，避免为贴合首句而跳过真实句首；仍保留至多 14 词重锚窗口 |
| 顺序重锚 | 从当前游标起最多 6 个起点取首个可行路径，而不是全局选最低 cost，减少跳到后文同词重复段 |
| 句首语气词并入 | 当前句首为 Yeah/Well 等且与前词间隙 <0.5s 时，把该词纳入句窗（文本不变），修复 “Yeah, this guy's…” 的起点 |
| 音频偏移 | 精选片段裁切后统一减去 `AUDIO_OFFSET=74.40s`；句窗仍为 首词−0.08s → 末词+0.12s，单调不重叠，2 位小数 |

### 3.2 典型裁决

| 终稿句号 | 现象 → 裁决 |
|---|---|
| S1 | 逐字稿 “I read…”，ASR 与音频均为 “You read…” → FIX 勘误 |
| S10 | ASR：threw me **through me to** first grade，并重复 couldn't → 白名单（口误重复/误听），保留原语义文本 |
| S22 | librarian at school 被听成 library in a school → 白名单，保留 librarian |
| S25 | 逐字稿 satisfied you，音频为 that's satisfying → 按 ASR 勘误 |
| S30 | Why would they… / Why don't they… → 按音频勘误为 don't |
| S31 | this is this this this guy's… → 白名单重复；句首 Yeah 并入窗口 |
| S35 | 多出 that/So、because 弱读 → 白名单，窗口 130.10–138.80s 覆盖全句 |
| S36 | thick/because I was like 与 big/you say 分歧 → 按音频改为 “not a particularly big book, you say…” |
| S39 | 原 S39+S40 “I guess. Talking animals.” 合并，避免 2 词句断裂 |
| S41–45 | 多个 “And then for… / This is all… / And there's…” 碎片：丢弃假起句、合并 “around 11 or 12”“maybe there's no meaning” 等完整语义 |
| S46–47 | 德国哲学家人名 ASR 为 Chopin -Harnitsha；逐字稿同样不可靠 → 按上下文勘误为 Schopenhauer 并白名单专名差异 |
| S50 | famously says 前混入 you know/sort of/comes like → 白名单口述填充；文本收紧为 So he famously says |
| S53/S56 | ASR 漏读 of（scale consciousness）→ 白名单，保留 scale of consciousness |

### 3.3 终稿数据检查

- 57 句起点均不小于前句终点（测试允许 0.05s 容差；emit 内做单调钳制），无零/负窗口。
- n≥3 的句子中最大 `(end−start)/n = 0.685s/词`，低于 0.95 门限。
- 首句 0.19–6.95s，末句 267.82–277.88s；音频 278.388s，末句未越界。
- 无 HTML 尖括号、无乱码；文本词数 768 与 `.w` 可渲染 token 一致（E2E 练4）。

## 4. 数据完整性锁定（npm test）

```
✔ 71/71（fail 0）
  - video: 素材字段完整且来源/类型标签合法
  - video: 句级时间戳单调、不越音频时长、文本无 HTML 字符
  - video: 音频文件存在且非空
  - video: video-data.js 与 video-imports 源目录一致（7 素材）
```

## 5. E2E（升级 7 素材 ×26 + 全局 2 = 184 项）

### 5.1 环境

- Chrome 155.0.8059.39 + Playwright；`--no-sandbox --disable-http2 --autoplay-policy=no-user-gesture-required --disable-dev-shm-usage`，线上附加 `--proxy-server=http://127.0.0.1:18080`。
- 本地 Range 等价环境 `rangeserver.py`（127.0.0.1:8924，根目录 techspeak/，支持 206 / Content-Range / Accept-Ranges）。
- 每素材页内 6 路并行 Range fetch 预热整只 mp3；seek 慢路径保留 100s 缓冲等待与一次重试。
- 新素材探针：`setSentence(9) → 26.09s`，`setSentence(24) → 90.91s`。

### 5.2 本地结果：184/184 ✅

| 分组 | 项/素材 | 本批实测 |
|---|---|---|
| 库 6 | 素材总数=7、素材卡、B站徽章、访谈徽章、演讲者标注、来源链接 | 全过 |
| 练 9 | 路由/标题、信息行（演讲者/2026-12-01/176 wpm）、句数=57、词全量、控制区 5 元素、隐藏 TTS 选择器、句指示器、练习要点、来源行 | 全过 |
| 播 5 | 起播 readyState≥2、时长≈278.4、媒体 200/206（bytes 0-1023/1113936）、时间轴推进、逐词高亮 | 全过 |
| seek 2 | 第 9 / 24 句定位 | 26.09s / 90.91s 全过 |
| 紧凑 1 | 无 >0.95s/词（n≥3） | 最坏 0.685，全过 |
| 链播 1 | 0→1→2 不跳句、采样落句窗 | 全过 |
| 跟读 1 | shadow 听原句 ∈ 句窗 | 句 3 [10.75,11.57] 全过 |
| 零 console 1 | 无控制台错误（favicon 404 按既有规则过滤） | 全过 |
| 全局 2 | 素材数=7、总句数=530（66+59+149+65+57+78+56） | 全过 |

### 5.3 线上结果：184/184 ✅

同一脚本对 `https://zeke-y-liu.github.io/techspeak-site` 运行（代理出网 + 每素材 6 路 Range 预热 + seek 慢路径兜底），7 素材 ×26 + 全局 2 全部通过；全局素材数=7、总句数=530。新素材线上定位探针同样为第 9 句 26.09s、第 24 句 90.91s。

## 6. 部署与线上验收

| 环节 | 结果 |
|---|---|
| 干净特性分支 | `trae/musk-god-coded-2026`，79c792d（基于 origin/main 的单提交，仅素材三件套） |
| main 合入 | c23f51f..79c792d（JSON + video-data.js + mp3）✅ |
| GitHub Actions | run 47383497936 completed / success（Regression & security tests + Deploy to GitHub Pages）✅ |
| 线上资产 | `media/musk-god-coded-2026.mp3` 200，Content-Length 1,113,936B；Range GET 206 + `Content-Range: bytes 0-1023/1113936`；`video-data.js` 含新 id ✅ |
| 线上 E2E | 184/184 全过 ✅（同一脚本、同一断言） |

线上地址：https://zeke-y-liu.github.io/techspeak-site/#/vpractice/musk-god-coded-2026

## 7. 结论

- 第 7 批视频素材（马斯克 God Coded 首期对谈精选）全流程导入：57 句词级时间戳、71/71 单测、本地与线上 E2E 均 184/184、CI 绿、线上资产核验通过。
- 素材库现为 **7 素材 / 530 句**；本批新增约 4.6 分钟精选原声。
- 管线改动均在未跟踪/已忽略的 `.e2e/` 工作目录，未进入 main 的站点部署产物；main 仍只接收素材 JSON、`video-data.js` 与 mp3 三件套。
