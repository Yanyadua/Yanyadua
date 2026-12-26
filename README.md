![Yanyadua · macOS, Codex and GPU tools](assets/coast.svg)

我在做 **[Islet](https://github.com/Yanyadua/Islet)**，让 Mac 菜单栏告诉我哪个 Codex 任务在等回复。也用 Codex 修复开源项目中的问题。<br>I build tools for macOS and remote GPUs. I also work on AI agents and search.

## 开源贡献 · Open source

<a href="https://github.com/sgl-project/sglang-omni/pull/5851"><img src="assets/merged.svg" width="16" height="16" alt="Merged"> <strong>SGLang-Omni #5851</strong></a>　Ignore commands in reasoning blocks<br>SGLive 现在会跳过流式回复开头的 `<think>` 段，避免把推理里的示例当成点击或按键指令。

<a href="https://github.com/huggingface/sentence-transformers/pull/4618"><img src="assets/merged.svg" width="16" height="16" alt="Merged"> <strong>Sentence Transformers #4618</strong></a>　Fix evaluator serialization<br>修复 `SequentialEvaluator` 默认评分函数的序列化错误，让评测可以在子进程中运行。

<a href="https://github.com/DataScienceUIBK/Rankify/pull/137"><img src="assets/merged.svg" width="16" height="16" alt="Merged"> <strong>Rankify #137</strong></a>　Honor MRR@k cutoffs<br>首次命中排在第 5 位时，旧代码会给 `MRR@1` 计 0.2 分。修复后，只有 `k ≥ 5` 才计分。

<a href="https://github.com/sgl-project/sglang-omni/pull/6045"><img src="assets/merged.svg" width="16" height="16" alt="Merged"> <strong>SGLang-Omni #6045</strong></a>　Keep tool history on retry<br>在一次本地回放中，重试后原本只剩 4 条工具调用结果。修复后保留了全部 7 条。

<a href="https://github.com/zilliztech/memsearch/pull/975"><img src="assets/merged.svg" width="16" height="16" alt="Merged"> <strong>MemSearch #975</strong></a>　Respect ignored directories<br>统一目录排除规则后，720 组本地测试中，扫描与监听结果不一致的用例从 107 组降到 0 组。

<a href="https://github.com/study8677/repobrain/pull/240"><img src="assets/merged.svg" width="16" height="16" alt="Merged"> <strong>RepoBrain #240</strong></a>　Trace inline route handlers<br>区分中间件和内联回调，修复了示例中 `/orders` 路由被错误关联到审计服务的问题。

[查看全部已合并的 PR · All merged PRs](https://github.com/search?q=author%3AYanyadua+is%3Apr+is%3Amerged&type=pullrequests)

## 我的工具 · Projects

**[Islet](https://github.com/Yanyadua/Islet)**　Codex in the Mac menu bar<br>悬停看进度，滚动切换任务，点一下回到对应对话。听网易云音乐时，也能在这里看同步歌词。<br>[下载 Beta](https://github.com/Yanyadua/Islet/releases/tag/v4.0.0-beta.1) · [从源码运行](https://github.com/Yanyadua/Islet#从源码运行) · [English guide](https://github.com/Yanyadua/Islet/blob/main/README.en.md) · [反馈问题](https://github.com/Yanyadua/Islet/issues)

**[autodl-codex](https://github.com/Yanyadua/autodl-codex)**　Recover remote Codex sessions<br>在 AutoDL 上排查 SSH 和代理连接问题，找回断线前的 Codex CLI 会话。

**[cangjie](https://github.com/Yanyadua/cangjie)**　Editable knowledge graphs<br>把文章转成知识图谱，逐条校正概念之间的关系，再合并到自己的知识库。
