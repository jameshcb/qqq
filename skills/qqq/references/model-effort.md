# 下窗模型与 effort 判定

收尾生成开场词时，按「下窗主题」查此表，产出一行建议写入开场词的「模型：」行。此表是唯一数据源，SKILL 与模板不复制第二份。

## 判定表

| 下窗任务性质 | 建议（照抄填入，不留占位符） |
|---|---|
| 常规开发：CRUD、表单、UI、小 bug、写文档、配置调整 | Opus · Effort High |
| 纯问答、机械批量改动、整理笔记 | Sonnet · Effort Low |
| 难 bug 追踪、架构设计、跨多文件大重构、方案评审 | Opus · Effort Extra high |
| 极难长程自主任务（整夜自主跑、超大迁移；罕见） | Fable · Effort High |

effort 一律写显式档名，不写「保持默认」「延续默认档」——各模型出厂默认不同（Opus 5.5 出厂是 Medium），本机 `~/.claude/settings.json` 的 `modelSettings` 还会按模型另存一档且跨会话持久，「默认」到底是哪档读的人看不出来。判定依据是任务难度，不是项目重要性。拿不准时写 High；要省配额先降 effort 再降到 Sonnet：编码与 agentic 任务上 Sonnet 5 已达前代 Opus 水准，成本按标准价约为 Opus 的 60%、Fable 的 30%（2026-08-31 前 Sonnet 优惠价下更低，约 40%/20%）。

## 档位怎么理解（官方文档 model-config 的说法，2026-12-18 核）

- High：要核对、可能有边界情况的活（例：在已有代码里修 bug）。
- Extra high（`xhigh`）：想得更深、耗 token 更多。档越高，回答前多测几种边界、多核几遍；档越低越快出结果。文档没给慢多少、贵多少的数。
- 共五档 Low / Medium / High / Extra high / Max；Max 只能当次会话用，存不成默认。

## 怎么调（开场词那行要让用户照着就能调）

- **VS Code 插件**：点输入框下方的模型名（或输入 `/model`）→ Effort 滑块，左右方向键挪；**回车** = 存成这个模型以后的默认，**s** = 只对本窗生效。会话顶部 / 底部的「with … effort」显示当前档。⚠️ 滑块上各档的显示名文档没列，「Extra high = xhigh」是按顺序推的（2026-12-18 用户在界面上见到 Extra high）。
- **终端 CLI**：`/model <opus|sonnet|fable>`，`/effort <low|medium|high|xhigh>`。⚠️ `/effort` 在 VS Code 插件里没有文档、用户在那儿找不到（2026-12-18 实发）⇒ 开场词别只写这条命令。

## 产出格式

写入开场词一行（一句理由，不复制本表；破折号后的调法照抄）：

```text
模型：建议 Opus · Effort High（常规功能开发）—— 输入框下方点模型名调 Effort，按 s 只改本窗
```

当前窗口所用模型若与建议一致，理由可写「延续当前模型」；effort 仍写显式档名。

## 省配额顺序

1. 先降 effort（Claude 5 家族 low/medium 表现常超上代模型高档位），再降模型。
2. `/usage` 查配额消耗按模型的分解，验证判断。
3. Sonnet 5 原生 1M 上下文，不需要 `[1m]` 后缀。

## 数据快照（2026-07-29，价格变动时更新本节）

API 定价 $/1M token（输入/输出）：Fable 5 = 10/50 · Opus 5 = 5/25 · Sonnet 5 = 3/15（2026-08-31 前优惠 2/10）· Haiku 4.5 = 1/5。订阅配额消耗速率近似同比例。effort 五档 low/medium/high/xhigh/max。🔄 2026-12-18 订正：原写「Claude Code 默认 high」只对部分模型成立，默认档按模型不同（Opus 5.5 出厂 medium），以官方文档 model-config 为准。
