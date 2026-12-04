# AGENTS.md

## 项目

EnglishPod365 英语课程页面。每个课程一个单文件 HTML，用于浏览器学习，支持颜色、折叠答案和点击发音。

## 文件与命名

课程文件为单文件 HTML：`englishpod365-<lesson-slug>.html`。

现有课程：

- `englishpod365-cut-in-line.html`（Cut In Line）
- `englishpod365-i-need-an-assistant.html`（I Need An Assistant）
- `englishpod365-hotel-upgrade.html`（Hotel Upgrade）

内容规范以 `CLAUDE.md` 为准；HTML 页面在此基础上采用以下实现约定。

## HTML 页面结构

### 通用

- 单文件 HTML，内联 CSS/JS，不依赖构建工具或外部字体。
- 支持浅色/深色模式和移动端。
- 页面顶部为文档标题 + 副标题，不添加装饰性横线。
- 三个章节顺序固定：重点句子 → 重点词汇 → 听力原文。

### 重点句子

- 每题 `<article class="question">`，题目用 `<h2 class="q-en">`；题号 `<span class="num">` 蓝色，英文黑色粗体。
- 挖空用 `<span class="blank"></span>`，由 CSS 画连续实线；不要使用 `______` 字符。
- 中文译文用 `<h3 class="q-zh">`，整句加粗；目标词用 `<span class="key">` 蓝色下划线。
- 每题下方用 `<details class="answer"><summary>查看答案</summary>`，答案只写英文 + 中文释义；不使用底部统一答案清单。
- 题间用 `<hr class="divider">`。

### 重点词汇

- 词头 `<h2 class="word">`，蓝色。
- 发音：`BrE` / `NAmE` 两行。有音频时用 `<a class="pron-label" href="MP3">`；无音频时用 `<span class="pron-label plain">`。音标用 `<span class="ipa">/.../</span>`。
- 词性 `<h3 class="pos"><em>verb</em></h3>`，小写斜体。
- 义项：`<h4 class="sense-cn">` 中文加粗释义；下一行 `<p class="sense-en">` 英文释义（牛津/剑桥原文）。
- 例句：`<ul class="examples">`，英文和中文都用 `<em>` 斜体。
- 可加 `<p class="note">课文搭配：<strong>...</strong> ...</p>`。
- 词典：牛津优先（oxfordlearnersdictionaries.com）；牛津查不到时用剑桥。英文释义和例句必须用词典原文，中英例句不得与「重点句子」的原句重复。
- 每个词 1–3 个高频义项，不编号；有多词性时按词性分节。

### 听力原文

- 单个 `<blockquote class="transcript">`，保留左侧竖线。
- 每轮英文 `<p class="en a|b|c"><strong>说话人: ...</strong></p>`，整段加粗。
- 说话人颜色固定：A 绿 `#2ea121`，B 蓝 `#3370ff`，C 橙 `#f59e0b`；同一说话人全文一致。
- 每轮中文 `<p class="zh">`，灰色斜体，CSS `text-indent: 2em`。
- 章节开头加 legend，列出实际出现的说话人。

## 发音播放

- 页面底部内联 `<script>`，用 HTML5 `Audio` 播放 `.pron-label[href]`。
- 点击 BrE/NAmE 就地播放，不跳转；再点同一个停止，切换另一个会自动停止前一个。
- 音频来自牛津/剑桥 MP3；无音频的短语只保留音标，不显示喇叭图标。

## 新增课程流程

1. 按 `CLAUDE.md` 整理课程内容。
2. 复制现有 HTML 的 `<style>` 和 `<script>`，或参考 `englishpod365-hotel-upgrade.html`。
3. 按上述结构生成 HTML，文件名 `englishpod365-<slug>.html`。
4. 校验：章节顺序、题号连续、答案折叠块、挖空连续线、词典来源、说话人颜色、音标/音频链接。
