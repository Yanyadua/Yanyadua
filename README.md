![Yanyadua · macOS, Codex and GPU tools](assets/coast.svg)

我做 AI 编程工具，也给推理框架和检索库贡献代码。<br>I build tools for coding with AI and contribute to open source projects in inference and search.

<table>
<tr>
<td width="50%" valign="top">
<p><a href="https://github.com/Yanyadua/Islet"><img src="assets/islet.svg" width="26" height="26" align="absmiddle" alt=""> <strong>Islet</strong></a> · macOS</p>
<p><strong>哪个任务在等我？</strong><br>在 Mac 菜单栏看 Codex 进度和待审批请求，点一下回到对应对话。</p>
<p>Spot pending approvals in the menu bar and jump back to the right Codex chat.</p>
<p><a href="https://github.com/Yanyadua/Islet/releases/tag/v4.0.0-beta.1"><strong>下载 Beta</strong></a> · <a href="https://github.com/Yanyadua/Islet#从源码运行">从源码运行</a> · <a href="https://github.com/Yanyadua/Islet/blob/main/README.en.md">English</a> · <a href="https://github.com/Yanyadua/Islet/issues">反馈</a></p>
</td>
<td width="50%" valign="top">
<p><a href="https://github.com/Yanyadua/waitscope"><img src="assets/waitscope.svg" width="26" height="26" align="absmiddle" alt=""> <strong>Waitscope</strong></a> · Web / CLI</p>
<p><strong>这轮慢在哪一步？</strong><br>在本机分析 Codex 和 Claude Code 的等待时间，找出值得先查的一段。<a href="https://yanyadua.github.io/waitscope/try/zh/">64 秒和 16 秒，先优化哪条？</a></p>
<p>Find what to test next in a slow turn. <a href="https://yanyadua.github.io/waitscope/try/">Would you halve the 64s call or the 16s call?</a></p>
<p><a href="https://yanyadua.github.io/waitscope/?lang=zh"><strong>单轮分析</strong></a> · <a href="https://yanyadua.github.io/waitscope/compare/?lang=zh">两轮对比</a> · <a href="https://yanyadua.github.io/waitscope/compare/?repeat=1&amp;lang=zh">多轮复测</a> · <a href="https://github.com/Yanyadua/waitscope/releases/latest/download/waitscope.html">离线版</a> · <a href="https://yanyadua.github.io/waitscope/?lang=en">Demo</a></p>
</td>
</tr>
</table>

## 开源贡献 · Open source

<a href="https://github.com/sgl-project/sglang-omni/pull/5851"><img src="assets/merged.svg" width="16" height="16" alt="Merged"> <strong>SGLang-Omni #5851</strong></a>　Ignore commands in reasoning blocks<br>SGLive 现在会跳过流式回复开头的 `<think>` 段，避免把推理里的示例当成点击或按键指令。

<a href="https://github.com/huggingface/sentence-transformers/pull/4618"><img src="assets/merged.svg" width="16" height="16" alt="Merged"> <strong>Sentence Transformers #4618</strong></a>　Fix evaluator serialization<br>修复 `SequentialEvaluator` 默认评分函数的序列化错误，让评测可以在子进程中运行。

<a href="https://github.com/DataScienceUIBK/Rankify/pull/137"><img src="assets/merged.svg" width="16" height="16" alt="Merged"> <strong>Rankify #137</strong></a>　Honor MRR@k cutoffs<br>首次命中排在第 5 位时，旧代码会给 `MRR@1` 计 0.2 分。修复后，只有 `k ≥ 5` 才计分。

<a href="https://github.com/sgl-project/sglang-omni/pull/6045"><img src="assets/merged.svg" width="16" height="16" alt="Merged"> <strong>SGLang-Omni #6045</strong></a>　Keep tool history on retry<br>在一次本地回放中，重试后原本只剩 4 条工具调用结果。修复后保留了全部 7 条。

<a href="https://github.com/zilliztech/memsearch/pull/975"><img src="assets/merged.svg" width="16" height="16" alt="Merged"> <strong>MemSearch #975</strong></a>　Respect ignored directories<br>统一目录排除规则后，720 组本地测试中，扫描与监听结果不一致的用例从 107 组降到 0 组。

<a href="https://github.com/study8677/repobrain/pull/240"><img src="assets/merged.svg" width="16" height="16" alt="Merged"> <strong>RepoBrain #240</strong></a>　Trace inline route handlers<br>区分中间件和内联回调，修复了示例中 `/orders` 路由被错误关联到审计服务的问题。

[查看全部已合并的 PR · All merged PRs](https://github.com/search?q=author%3AYanyadua+is%3Apr+is%3Amerged&type=pullrequests)

## 其他工具 · More tools

**[autodl-codex](https://github.com/Yanyadua/autodl-codex)**　Recover remote Codex sessions<br>在 AutoDL 上排查 SSH 和代理连接问题，找回断线前的 Codex CLI 会话。

**[cangjie](https://github.com/Yanyadua/cangjie)**　Editable knowledge graphs<br>把文章转成知识图谱，逐条校正概念之间的关系，再合并到自己的知识库。
