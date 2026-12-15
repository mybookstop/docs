---
title: EPUB 扩展规范
description: MyBooks 生产、MyReader 消费的 EPUB 扩展协议，覆盖批注、漂流瓶、评论与文字修订。
outline: deep
---

# EPUB 扩展规范（MyBooks 生产 · MyReader 消费）

- 状态：规范草案 v0.2（评审）
- 日期：2026-12-15
- 生产者：PoxenStudio/MyBooks
- 消费者：PoxenStudio/MyReader
- 关联能力：`webserver/services/cfi_gen/`、`/api/sync`、`/api/book/<id>/reviews`、MyReader `bookContentTransform` 与 foliate-js 标注渲染
- 本版变更：批注改为正文内联；新增漂流瓶；漂流瓶与评论统一放入 `mybooks/social.json`；头像改为内嵌资源

## 0. 摘要

规范定义三类随书内容，按载体分开：

| 内容 | 载体 | 是否改正文 | 其他阅读器看到什么 |
| --- | --- | --- | --- |
| 文章批注 | XHTML 内联标记 + 章末脚注 + `social.json` 元数据 | 只加标记，不改文字 | 原文带 CSS 高亮；有留言时可点 `†` 跳到章末 |
| 漂流瓶 | `social.json` | 否 | 忽略，不显示 |
| 评论 | `social.json` | 否 | 忽略，不显示 |
| 文字修订 | 改写后的 XHTML + `revisions.json` | 是，替换正文文字 | 替换后的文本 |
| 头像 | `mybooks/avatars/` 内嵌图片 | 否 | 忽略 |

一句话版本：批注以合适的样式直接写进正文；漂流瓶、评论和作者档案写进 MyBooks 规范文件；不认识的阅读器只会看到干净的正文。

## 1. 目标与范围

### 1.1 目标

1. 定义一组稳定、可校验、可被第三方阅读器安全忽略的 EPUB 扩展。
2. 文章批注以高亮或下划线样式直接落在正文里，不改变原文文字。
3. 漂流瓶承载头像、昵称、地址和留言，随书分发，离线可见。
4. 评论与漂流瓶共用一份 MyBooks 规范文件，避免正文被社交内容污染。
5. MyBooks 生成派生 EPUB，原书文件和 Calibre 目录保持不变。
6. MyReader 解析并渲染批注、漂流瓶、评论，其他阅读器正常打开。

### 1.2 非目标

- 不定义新的加密或 DRM。
- 不做批注、漂流瓶、评论的写回与在线互动。
- 不支持固定版式 EPUB、漫画、PDF、手写墨迹。
- 不新增 spine 页面展示评论，不改目录结构。
- v1 不支持正则替换、跨块级元素的批注、HTML 片段替换。
- 不做匿名漂流瓶、加密漂流瓶、定向投递。

### 1.3 用词

| 用词 | 含义 |
| --- | --- |
| 必须 | 不满足即视为不合规 |
| 应该 | 除非有明确理由，否则按此实现 |
| 可以 | 可选能力，消费方需容忍缺失 |

## 2. 已确认决策

| 议题 | 决策 |
| --- | --- |
| 文章批注载体 | 正文内联 `span` 标记 + 章末脚注，文字不动，元数据放 `social.json` |
| 漂流瓶载体 | `mybooks/social.json`，包含作者档案、地址、留言与定位 |
| 评论载体 | `mybooks/social.json`，与漂流瓶共用一份文件 |
| 头像 | 下载后内嵌进 EPUB，不使用外链 URL |
| 文字替换 | 直接改写正文 XHTML，重新打包 |
| 产物形态 | 派生 EPUB，原书只读 |
| 消费方 | MyReader 完整渲染；其他阅读器按普通 EPUB 打开 |
| 版本策略 | 主版本不兼容，次版本只增字段 |

## 3. 名词

| 名词 | 含义 |
| --- | --- |
| 扩展索引 | `extension.json`，声明协议版本、产物信息、其余文件路径 |
| 内联批注 | 写在 XHTML 里的 `span.mbk-anno`，标识一段被批注的原文；有留言时附带章末脚注 |
| 批注元数据 | `social.json` 里的留言、作者、颜色、时间 |
| 漂流瓶 | 用户投放在书中的一条留言，包含头像、昵称、地址和留言 |
| 作者档案 | `profiles[]`，保存昵称与头像，供批注、漂流瓶、评论引用 |
| 派生版本 | 一个可下载的 EPUB 产物，带 `variantId` |

## 4. 总体结构

<div class="mbk-flow">
  <div class="mbk-flow-col">
    <div class="mbk-node">原书 EPUB</div>
    <div class="mbk-node">文字修订</div>
    <div class="mbk-node">公开批注</div>
    <div class="mbk-node">漂流瓶</div>
    <div class="mbk-node">审核通过评论</div>
    <div class="mbk-node">作者档案与头像</div>
  </div>
  <div class="mbk-flow-arrow" aria-hidden="true">→</div>
  <div class="mbk-node mbk-node--accent">MyBooks<br>拆解与重写</div>
  <div class="mbk-flow-arrow" aria-hidden="true">→</div>
  <div class="mbk-node mbk-node--accent">派生 EPUB</div>
  <div class="mbk-flow-arrow" aria-hidden="true">→</div>
  <div class="mbk-flow-col">
    <div class="mbk-node">MyReader<br>批注 / 漂流瓶 / 评论</div>
    <div class="mbk-node">其他阅读器<br>正文 + 修订结果</div>
  </div>
</div>

文件布局：

```text
mimetype
META-INF/container.xml
OEBPS/content.opf
OEBPS/Text/ch01.xhtml
OEBPS/Text/ch03.xhtml
OEBPS/mybooks/extension.json
OEBPS/mybooks/social.json
OEBPS/mybooks/revisions.json
OEBPS/mybooks/anno.css
OEBPS/mybooks/avatars/8f14e45fceea167a.png
```

内容归属：

| 内容 | 写在哪里 | 说明 |
| --- | --- | --- |
| 批注范围与样式 | 章节 XHTML 的 `span.mbk-anno` | 正文只放标记，不放长文本 |
| 批注留言 | 章末 `mbk-note` + `social.json` 的 `annotations[]` | 章末脚注给其它阅读器，`social.json` 给 MyReader |
| 批注留言、作者、时间 | `social.json` 的 `annotations[]` | 通过 id 与正文标记关联 |
| 漂流瓶 | `social.json` 的 `bottles[]` | 不改正文，由 MyReader 按定位显示 |
| 评论 | `social.json` 的 `reviews[]` | 书籍级数据 |
| 昵称与头像 | `social.json` 的 `profiles[]` + `avatars/` | 头像文件内嵌 |
| 地址 | `social.json` 的 `bottles[].address` | 用户投瓶时填写，按瓶保存 |
| 文字修订 | 改写后的 XHTML + `revisions.json` | 记录原文与新文，便于溯源 |

## 5. OPF 声明与发现

EPUB 3：

```xml
<package xmlns="http://www.idpf.org/2007/opf" version="3.0"
         unique-identifier="bookid"
         prefix="mybooks: https://mybooks.top/ns/epub#">
  <metadata>
    <meta property="mybooks:extension">mybooks/extension.json</meta>
    <meta property="mybooks:extension-version">1.0</meta>
    <meta property="mybooks:variant">share-20261215</meta>
  </metadata>
  <manifest>
    <item id="mybooks-extension" href="mybooks/extension.json"
          media-type="application/vnd.mybooks.epub-extension+json"/>
    <item id="mybooks-social" href="mybooks/social.json"
          media-type="application/vnd.mybooks.epub-extension+json"/>
    <item id="mybooks-revisions" href="mybooks/revisions.json"
          media-type="application/vnd.mybooks.epub-extension+json"/>
    <item id="mybooks-anno-css" href="mybooks/anno.css" media-type="text/css"/>
    <item id="mbk-avatar-8f14e45f" href="mybooks/avatars/8f14e45fceea167a.png"
          media-type="image/png"/>
  </manifest>
</package>
```

EPUB 2（放在 `<metadata>` 内）：

```xml
<metadata xmlns:dc="http://purl.org/dc/elements/1.1/">
  <meta name="mybooks:extension" content="mybooks/extension.json"/>
  <meta name="mybooks:extension-version" content="1.0"/>
  <meta name="mybooks:variant" content="share-20261215"/>
</metadata>
```

发现顺序：

1. OPF `<meta property="mybooks:extension">`。
2. OPF `<meta name="mybooks:extension" content="...">`。
3. manifest 中 `media-type` 为 `application/vnd.mybooks.epub-extension+json` 的条目。
4. OPF 同级目录下的 `mybooks/extension.json`。

规则：

- 扩展索引路径、`files` 中的路径、头像路径都相对 OPF 解析，先做百分号解码，大小写敏感。
- `social.json`、`revisions.json`、`anno.css`、头像文件必须由生产者注册到 OPF manifest。
- 一本书只能有一个扩展索引；出现多个时取第一个并记录告警。
- 新增文件不进入 spine，不改变目录结构。
- ZIP 条目名统一 UTF-8，不允许 `..`、绝对路径和重名条目。

## 6. extension.json

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `schema` | string | 是 | 固定 `https://mybooks.top/ns/epub#extension` |
| `version` | string | 是 | 协议版本，v1 为 `1.0` |
| `generator` | object | 是 | `{name, version, taskId}` |
| `createdAt` | string | 是 | ISO 8601，带时区 |
| `book` | object | 是 | `{id, sourceHash, title, sourceSha256, sourceModified}` |
| `variant` | object | 是 | `{id, hash, label, description?, source}` |
| `files` | object | 是 | `{revisions?, social?, style?}`，路径相对 OPF；有内联批注时 `style` 必填 |
| `settings` | object | 是 | `{revisionMarkup, annotationMarkup, annotationDetail, avatarMode}` |
| `stats` | object | 是 | 各类条目数量与未定位数量 |
| `reader` | object | 否 | `{minVersion}`，最低支持的 MyReader 版本 |

示例：

```json
{
  "schema": "https://mybooks.top/ns/epub#extension",
  "version": "1.0",
  "generator": {"name": "MyBooks", "version": "4.12.0", "taskId": "epubvar-20261215-0007"},
  "createdAt": "2026-12-15T10:30:00+08:00",
  "book": {
    "id": 8502,
    "sourceHash": "cloud-8502-epub",
    "title": "示例书籍",
    "sourceSha256": "9f2c...a71b",
    "sourceModified": "2026-11-02T09:12:31+08:00"
  },
  "variant": {
    "id": "share-20261215",
    "hash": "cloud-8502-epub-share-20261215",
    "label": "共读漂流版",
    "description": "公开批注、漂流瓶与评论合集",
    "source": "admin"
  },
  "files": {
    "revisions": "mybooks/revisions.json",
    "social": "mybooks/social.json",
    "style": "mybooks/anno.css"
  },
  "settings": {
    "revisionMarkup": "span",
    "annotationMarkup": "inline",
    "annotationDetail": "social",
    "avatarMode": "embedded"
  },
  "stats": {
    "revisions": 152,
    "annotations": 87,
    "bottles": 24,
    "reviews": 12,
    "unlocated": 3
  },
  "reader": {"minVersion": "0.11.0"}
}
```

约束：

- `variant.id` 仅允许 `[a-z0-9-]`，长度 1 到 40。
- `variant.hash` 必须等于 `cloud-<book.id>-<format>-<variant.id>`，其中 `format` 取 `book.sourceHash` 解析出的格式段；与 §10.7 的目录标识一致。
- `book.sourceHash` 是原书标识，保持 `cloud-<id>-<format>` 不变。
- `files` 至少包含 `revisions` 或 `social` 之一。
- `settings.revisionMarkup` 取 `span` 或 `none`。
- `settings.annotationMarkup` v1 固定 `inline`。
- `settings.annotationDetail` v1 固定 `social`，MyReader 卡片以 `social.annotations` 为准；其它阅读器读取正文脚注。
- `settings.avatarMode` v1 固定 `embedded`。
- `stats` 只用于排障与展示，MyReader 以实际条目为准计数。
- `book.sourceSha256` 用于判断派生文件是否过期。

## 7. 正文内联批注与样式

### 7.1 MyReader 渲染现状

MyReader 的批注不是用正文 CSS 类画出来的，而是 foliate-js 的 SVG overlayer。导出时必须把这套视觉翻译成标准 XHTML + CSS，才能被其它阅读器识别。

| 维度 | MyReader 行为 | 依据 |
| --- | --- | --- |
| 样式 | `highlight` / `underline` / `squiggly` 三种 | `app/src/types/book.ts:23` |
| 颜色 | `red` / `yellow` / `green` / `blue` / `violet`，另支持 `#RRGGBB` 自定义色 | `app/src/types/book.ts:26-30`、`app/src/services/constants.ts:214-220` |
| 高亮 | SVG 矩形填充，正常混合模式，透明度 0.3 | `packages/foliate-js/overlayer.js:320-333` |
| 下划线 | 2px 直线，使用完整颜色值，不透明 | `packages/foliate-js/overlayer.js:246-268` |
| 波浪线 | 2px 波浪线，使用完整颜色值，不透明 | `packages/foliate-js/overlayer.js:292-305` |
| 笔记气泡 | 有笔记时在范围起点额外画一个琥珀色 `#fbbf24` 气泡，20px，透明度 0.85；点气泡打开笔记 | `packages/foliate-js/overlayer.js:427-464`、`Annotator.tsx:551-557` |
| 仅笔记 | `style` 为空、`note` 非空时只画气泡，不画高亮 | `app/src/app/reader/utils/annotatorUtil.ts:338-346` |
| 摘录 | `type=excerpt`，不在正文画任何东西，只进笔记本 | `Annotator.tsx:1155-1164` |
| 书签 | `type=bookmark`，不进正文 | `app/src/types/book.ts:21` |
| 墨迹 | `type=ink`，只用于 PDF/固定版式，不进入可重排 EPUB | `app/src/types/book.ts:185-190` |
| 全局批注 | `global=true` 时同章节内所有相同文本都画高亮与气泡 | `app/src/types/book.ts:177-184` |
| 临时标记 | 搜索、TTS、AI 预览、阅读尺、校对预览都不持久化 | `annotator.ts:1-11` |

颜色基准：

| `color` | 主色 | 高亮填充（0.3） | 下划线/波浪线 |
| --- | --- | --- | --- |
| `red` | `#f87171` | `rgba(248, 113, 113, .30)` | `#f87171` |
| `yellow` | `#facc15` | `rgba(250, 204, 21, .30)` | `#facc15` |
| `green` | `#4ade80` | `rgba(74, 222, 128, .30)` | `#4ade80` |
| `blue` | `#60a5fa` | `rgba(96, 165, 250, .30)` | `#60a5fa` |
| `violet` | `#a78bfa` | `rgba(167, 139, 250, .30)` | `#a78bfa` |
| `#RRGGBB` | 原色 | 原色 30% 透明度 | 原色 |

说明：MyBooks 只保存批注里的 `color` 键，命名颜色在 MyReader 本地的覆盖值不保证随批注同步。导出时命名颜色统一用上表默认值，只有笔记里已经存成 `#RRGGBB` 的自定义色能保持原样。

### 7.2 跨阅读器标记结构

正文不使用 `data-*` 属性，避免 EPUB 2 的 XHTML 1.1 严格校验失败。批注 id 用类名 token 承载，笔记用标准脚注结构承载。

EPUB 3：

```html
<p>
  那年夏天，<span class="mbk-anno mbk-anno--highlight mbk-anno--yellow mbk-anno--id-an-4d8979dd7979">所有的故事都从一场雨开始</span><a class="mbk-anno-ref" href="#mbk-note-an-4d8979dd7979" epub:type="noteref" role="doc-noteref">†</a>。
</p>

<aside class="mbk-note" id="mbk-note-an-4d8979dd7979" epub:type="footnote" role="doc-footnote">
  <p class="mbk-note-text">这里的意象和第三章开头呼应</p>
  <p class="mbk-note-meta">阿澈 · 2026-11-20</p>
</aside>
```

EPUB 2：

```html
<span class="mbk-anno mbk-anno--highlight mbk-anno--yellow mbk-anno--id-an-4d8979dd7979">所有的故事都从一场雨开始</span><a class="mbk-anno-ref" href="#mbk-note-an-4d8979dd7979">†</a>

<div class="mbk-note" id="mbk-note-an-4d8979dd7979">
  <p class="mbk-note-text">这里的意象和第三章开头呼应</p>
  <p class="mbk-note-meta">阿澈 · 2026-11-20</p>
</div>
```

类名与属性：

| 名称 | 必填 | 说明 |
| --- | --- | --- |
| `mbk-anno` | 是 | 批注基类 |
| `mbk-anno--highlight` / `--underline` / `--squiggly` | 否 | 样式类，缺省按 `highlight` |
| `mbk-anno--red` / `--yellow` / `--green` / `--blue` / `--violet` | 否 | 预设颜色类，缺省按 `yellow` |
| `mbk-anno--c-<hash>` | 否 | 自定义颜色类，`hash` 取 `#RRGGBB` 的小写哈希前 8 位 |
| `mbk-anno--id-<annotationId>` | 是 | 批注 id，MyReader 用它把多个片段合并成一条 |
| `mbk-anno--noteonly` | 否 | 仅笔记、无高亮时使用 |
| `mbk-anno-ref` | 有笔记时必填 | 脚注引用标记，正文显示为 `†` |
| `mbk-note` / `mbk-note-text` / `mbk-note-meta` | 有笔记时必填 | 脚注块、留言正文、作者与时间 |

规则：

- 正文不写 `style`、`data-*`、事件属性；样式全部由 `anno.css` 的类控制。
- `annotationId` 只允许 `[a-z0-9-]`，最长 40；同一个 id 的所有片段共用 `mbk-anno--id-<id>`。
- 笔记块的 `id` 固定为 `mbk-note-<annotationId>`，同一章节内唯一。
- 有留言才写 `mbk-anno-ref` 与 `mbk-note`；留言为空时不写。
- 脚注块放在章节 `</body>` 前，位于正文之后；有多个笔记时按批注 id 排序。
- EPUB 3 使用 `aside` 与 `epub:type`，并确保 `<html>` 声明 `xmlns:epub="http://www.idpf.org/2007/ops"`；EPUB 2 使用 `div`，不写 `epub:type` 与 `role`。
- 批注落在链接内部时，不能嵌套 `<a>`；把 `mbk-anno-ref` 放到最近的 `<a>` 元素之后。放不下时省略脚注，只在 `social.json` 保留留言。
- 所有批注视觉依赖静态 XHTML + CSS，不注入 JavaScript；脚注跳转使用普通 `href` 锚点，EPUBReader、Calibre、KOReader 等不执行脚本的阅读器也能工作。
- 全局批注在每个出现处都写 span；每章只写一个笔记块，引用标记只放在该章第一个出现处，其余出现处只保留高亮。

### 7.3 内容分类与写入矩阵

写入正文的内容：

| 编号 | MyReader 内容 | MyReader 视觉 | EPUB 正文 | 其它阅读器 |
| --- | --- | --- | --- | --- |
| W1 | `annotation` + `highlight` + 无留言 | 高亮色块 | `span` 同时带 `mbk-anno--highlight`、`mbk-anno--<color>`、`mbk-anno--id-<id>` | 高亮 |
| W2 | `annotation` + `underline` + 无留言 | 2px 下划线 | `span` 同时带 `mbk-anno--underline`、`mbk-anno--<color>`、`mbk-anno--id-<id>` | 下划线 |
| W3 | `annotation` + `squiggly` + 无留言 | 2px 波浪线 | `span` 同时带 `mbk-anno--squiggly`、`mbk-anno--<color>`、`mbk-anno--id-<id>` | 下划线，支持 CSS3 时为波浪线 |
| W4 | `annotation` + `highlight` + 留言 | 高亮 + 气泡 | 高亮 span + `mbk-anno-ref` + `mbk-note` | 高亮 + 脚注链接 |
| W5 | `annotation` + `underline` + 留言 | 下划线 + 气泡 | 下划线 span + `mbk-anno-ref` + `mbk-note` | 下划线 + 脚注链接 |
| W6 | `annotation` + `squiggly` + 留言 | 波浪线 + 气泡 | 波浪 span + `mbk-anno-ref` + `mbk-note` | 下划线/波浪 + 脚注链接 |
| W7 | `annotation` + 无样式 + 留言 | 只有气泡，无高亮 | `span` 带 `mbk-anno--noteonly`、`mbk-anno--id-<id>` + `mbk-anno-ref` + `mbk-note` | 原文 + 脚注链接 |
| W8 | 任意样式 + `color=#RRGGBB` | 自定义颜色 | 增加 `mbk-anno--c-<hash>`，CSS 写实际色值 | 自定义高亮/线色 |
| W9 | 批注跨多个行内标签 | 一个气泡 | 多个同 id 的 span，一个脚注块，引用放第一个片段后 | 多段高亮，一个脚注 |
| W10 | 批注跨多个段落 | 多个矩形，一个气泡 | 按块拆成多个同 id span，最多 20 个；一个脚注块 | 多段高亮，一个脚注 |
| W11 | `global=true`（源数据带标记） | 每个出现处都有高亮与气泡 | 每个出现处写 span；每章一个脚注块；引用只放第一个出现处 | 多处高亮，首处脚注 |
| W12 | 批注落在链接内 | 高亮 + 气泡 | span 包住链接文字；引用放到最近 `<a>` 之后 | 高亮；脚注可能降级 |
| W13 | 批注包住修订标记 | 高亮 + 修订标记 | 外层 `mbk-anno`，内层 `mbk-rev` | 高亮与修订文字 |
| W14 | 竖排文本批注 | 气泡位置随书写方向 | 与 W1-W7 相同的 span 与脚注结构 | 高亮/下划线由阅读器按竖排渲染 |

不写入正文的内容：

| 编号 | MyReader 内容 | 原因 | 处理 |
| --- | --- | --- | --- |
| N1 | `excerpt` 摘录 | MyReader 本身不在正文渲染 | 不写正文；v1 不写入 `social.json` |
| N2 | `bookmark` 书签 | 无文字范围 | 不写正文；v1 不导出 |
| N3 | `ink` 手写墨迹 | 可重排 EPUB 无法稳定还原 | 跳过并报告 |
| N4 | 搜索命中 | 临时状态 | 不导出 |
| N5 | TTS 朗读高亮 | 临时状态 | 不导出 |
| N6 | AI 划词、翻译、词典预览 | 临时状态 | 不导出 |
| N7 | 阅读尺、选区、拖拽高亮 | UI 状态 | 不导出 |
| N8 | 校对规则的即时预览 | 属于文字修订，不是批注 | 由 `revisions.json` 处理 |
| N9 | 已删除批注 | 数据已失效 | 过滤 |
| N10 | 未共享的他人批注 | 隐私 | 过滤 |
| N11 | 没有引文的批注 | 无法可靠定位 | 有 cfi 时写 `unlocated=true` 与 locator；两者都没有则跳过并报告 |
| N12 | 落在 `script/style/code/pre/rt/rp/svg/math` 的批注 | 渲染语义不安全 | 跳过并报告 |
| N13 | 固定版式 PDF/CBZ 的批注 | v1 不支持 | 任务拒绝 |
| N14 | 批注落在脚注/注释块内 | 避免嵌套脚注 | 跳过并报告 |
| N15 | 批注范围包含隐藏文字 | 无法保证可见性 | 跳过并报告 |
| N16 | `unlocated=true` 的批注 | 引文无法落到正文 | 不写内联 span；写 `social.annotations`，MyReader 列表展示 |

### 7.4 CSS 定义

生产者必须生成 `mybooks/anno.css`，并在有批注的章节 `<head>` 里按章节相对路径引用（示例章节位于 `OEBPS/Text/`）：`<link rel="stylesheet" type="text/css" href="../mybooks/anno.css"/>`。

`anno.css` 使用最低共同标准：显式色值、长写属性、无 CSS 变量、无 `!important`、无全局选择器。旧阅读器忽略不认识的属性时仍能看到高亮或下划线。

```css
.mbk-anno {
  border-radius: 4px;
}

.mbk-anno--highlight {
  background-color: #fdeeb9;
  background-color: rgba(250, 204, 21, 0.30);
}

.mbk-anno--underline {
  text-decoration: underline;
  text-decoration-thickness: 2px;
  text-underline-offset: 2px;
  text-decoration-color: #facc15;
}

.mbk-anno--squiggly {
  text-decoration: underline;
  text-decoration-style: wavy;
  text-decoration-thickness: 2px;
  text-underline-offset: 2px;
  text-decoration-color: #facc15;
}

.mbk-anno--noteonly {
  background: none;
  text-decoration: none;
}

.mbk-anno--red.mbk-anno--highlight {
  background-color: #fdd4d4;
  background-color: rgba(248, 113, 113, 0.30);
}
.mbk-anno--yellow.mbk-anno--highlight {
  background-color: #fdeeb9;
  background-color: rgba(250, 204, 21, 0.30);
}
.mbk-anno--green.mbk-anno--highlight {
  background-color: #c9f5d9;
  background-color: rgba(74, 222, 128, 0.30);
}
.mbk-anno--blue.mbk-anno--highlight {
  background-color: #c4e4fd;
  background-color: rgba(96, 165, 250, 0.30);
}
.mbk-anno--violet.mbk-anno--highlight {
  background-color: #e4dcfd;
  background-color: rgba(167, 139, 250, 0.30);
}

.mbk-anno--red.mbk-anno--underline,
.mbk-anno--red.mbk-anno--squiggly { text-decoration-color: #f87171; }
.mbk-anno--yellow.mbk-anno--underline,
.mbk-anno--yellow.mbk-anno--squiggly { text-decoration-color: #facc15; }
.mbk-anno--green.mbk-anno--underline,
.mbk-anno--green.mbk-anno--squiggly { text-decoration-color: #4ade80; }
.mbk-anno--blue.mbk-anno--underline,
.mbk-anno--blue.mbk-anno--squiggly { text-decoration-color: #60a5fa; }
.mbk-anno--violet.mbk-anno--underline,
.mbk-anno--violet.mbk-anno--squiggly { text-decoration-color: #a78bfa; }

.mbk-anno-ref {
  font-size: 0.72em;
  vertical-align: super;
  line-height: 0;
  text-decoration: none;
  color: #b45309;
  margin: 0 0.1em;
}

.mbk-note {
  margin: 0.8em 0 0;
  padding: 0.5em 0.7em;
  border-left: 3px solid #facc15;
  background-color: transparent;
  font-size: 0.86em;
}

.mbk-note-text {
  margin: 0;
}

.mbk-note-meta {
  margin: 0.3em 0 0;
  opacity: 0.72;
}
```

自定义颜色类由生产者按实际色值生成，不共用变量：

```css
.mbk-anno--c-8f14e45f.mbk-anno--highlight {
  background-color: #fdeeb9;
  background-color: rgba(250, 204, 21, 0.30);
}
.mbk-anno--c-8f14e45f.mbk-anno--underline,
.mbk-anno--c-8f14e45f.mbk-anno--squiggly {
  text-decoration-color: #facc15;
}
```

生成规则：

- `hash` 取 `#RRGGBB` 小写后的 SHA-1 前 8 位。
- 高亮第一个色值是向白色混合 70% 得到的浅色，作为 EPUB 2 回退；第二个是 30% 透明度的原色。
- 下划线与波浪线使用原色。
- 同一个自定义色只生成一次；超过 20 个自定义色时，其余回退 `yellow` 并在报告里标注。

约束：

- 只允许 `.mbk-anno`、`.mbk-anno-*`、`.mbk-note`、`.mbk-note-*` 选择器，不改正文的字体、字号、行高、边距。
- 不使用 `!important`、CSS 变量、`@supports`，保证 EPUB 2 阅读器能解析。
- 如果 EPUB 2 需要严格 CSS 校验，可拆成 `anno.css`（CSS 2 基线）与 `anno3.css`（CSS 3 增强），按书籍版本分别引用；单文件方案依赖阅读器忽略未知属性。
- `text-decoration-style: wavy` 不被支持时退化为下划线，不影响阅读；`text-decoration-color` 不被支持时，下划线跟随正文颜色。
- MyReader 忽略 `anno.css` 的视觉，用自身 SVG 样式；但保留类名用于识别。
- 没有 CSS 的阅读器至少显示原文、`†` 与章末留言。

### 7.5 MyReader 消费规则

- 扫描 `mbk-anno--id-<id>` 类名，按 id 合并片段；不再依赖 `data-*`。
- 样式以正文类名为准：`mbk-anno--highlight/underline/squiggly` 决定画法，`mbk-anno--<color>` 决定预设色；自定义色的 `#RRGGBB` 原值从 `social.json` 的 `color` 读取，类名只承载哈希，`social.json` 缺失时回退 `yellow`。
- 仅笔记的 `mbk-anno--noteonly` 片段在起点画气泡，不画高亮。
- 有 `mbk-anno-ref` 或 `mbk-note` 时，MyReader 隐藏这两个元素，拦截引用点击，改为打开自己的批注卡片；卡片内容来自 `social.json`，缺失时回退读取 `mbk-note` 的文本。
- 批注落在链接内时，保留链接点击；长按或点击 `†` 打开卡片。
- 多片段、跨段、全局批注只弹一个卡片，按 id 合并。
- 与 `/api/sync` 拉到的批注去重：`noteId` 相同则以正文内联批注为准，不再叠加一层高亮。
- 阅读派生版本时，如果 `social.json` 带了批注，只以 `own=1` 拉自己的批注，不再拉他人共享批注；他人批注以扩展快照为准。
- 正文里找不到元数据的批注照常显示样式，不弹卡片；`unlocated=true` 的批注进入「未定位批注」列表，只显示原文、留言与章节提示，不画高亮。
- 未定位列表显示数量与原因，可复制诊断信息；不影响其他批注和正文。

### 7.6 跨阅读器兼容矩阵

| 阅读器 | 高亮 | 下划线/波浪 | 笔记 | 说明 |
| --- | --- | --- | --- | --- |
| MyReader | SVG 高亮 | SVG 直线/波浪 | 气泡 + 卡片 | 隐藏 `mbk-anno-ref` 与 `mbk-note` |
| Apple Books | CSS 背景 | CSS 下划线/波浪 | EPUB 3 脚注弹层 | 依赖 `epub:type` |
| Thorium | CSS 背景 | CSS 下划线/波浪 | EPUB 3 脚注弹层 | 支持 `aside` |
| Calibre 查看器 | CSS 背景 | CSS 下划线/波浪 | 点击跳转或弹层 | 兼容性较好 |
| KOReader | CSS 背景 | 部分支持 | 点击跳转章末 | 不支持时退化为下划线 |
| EPUBReader（Android） | CSS 背景 | CSS 下划线 | 点击跳转章末 | 不依赖脚本 |
| 通用 EPUB 2 阅读器 | CSS 背景 | 下划线 | 点击跳转章末 | 使用 `div`，不用 `epub:type` |
| 无 CSS 阅读器 | 无 | 无 | 显示 `†` 与章末留言 | 正文仍可读 |

### 7.7 与文字修订共存

- 先执行文字修订，再写批注。
- 修订标记改用类名承载，不再使用 `data-mbk-rev`：`<span class="mbk-rev mbk-rev--id-rv-0001">账号</span>`；原文与规则记录在 `revisions.json`。
- 批注允许整体包住一个 `mbk-rev` 修订标记，形成外层批注、内层修订的结构。
- 批注范围与修订标记部分重叠时，扩展到完整的修订标记，或放弃该条并报告 `overlap_revision`。
- 批注引文在修订后找不到时，写 `unlocated=true` 与 `locator`，不写内联 span；连 `locator` 都没有时跳过并报告。

### 7.8 降级

- 不认识扩展的阅读器：`span` 无样式时不影响阅读，文字保持原样；有笔记时能看到 `†` 与章末留言。
- 支持 CSS 的阅读器：显示高亮或下划线；支持 EPUB 3 脚注的阅读器可弹层或跳转。
- MyReader 缺少 `social.json`：仍能按类名显示样式；有脚注时用章末留言兜底。
- MyReader 版本过低：忽略批注交互，正文正常显示。

## 8. social.json（MyBooks 规范文件）

漂流瓶、评论、批注元数据和作者档案都放在这一份文件里。

### 8.1 文件结构

```json
{
  "schema": "https://mybooks.top/ns/epub#social",
  "version": "1.0",
  "generatedAt": "2026-12-15T10:30:00+08:00",
  "profiles": [
    {
      "id": "p-0001",
      "nickname": "阿澈",
      "avatar": "mybooks/avatars/8f14e45fceea167a.png"
    },
    {
      "id": "p-0002",
      "nickname": "林间",
      "avatar": "mybooks/avatars/2c624232cdd22177.png"
    }
  ],
  "annotations": [
    {
      "id": "an-4d8979dd7979",
      "noteId": "3f2a9c",
      "author": "p-0001",
      "style": "highlight",
      "color": "yellow",
      "note": "这里的意象和第三章开头呼应",
      "createdAt": "2026-11-20T21:08:00+08:00",
      "updatedAt": "2026-11-20T21:08:00+08:00"
    }
  ],
  "bottles": [
    {
      "id": "bt-0001",
      "author": "p-0001",
      "address": "杭州",
      "message": "愿你在这里遇到一段好故事。",
      "locator": {
        "href": "OEBPS/Text/ch03.xhtml",
        "quote": {"text": "所有的故事都从一场雨开始", "prefix": "那年夏天，", "suffix": "。"},
        "chapterIndex": 2,
        "position": 0.42
      },
      "createdAt": "2026-12-01T20:15:00+08:00"
    }
  ],
  "reviews": [
    {
      "id": "rv-9012",
      "reviewId": 9012,
      "author": "p-0002",
      "rating": 8,
      "comment": "前两章节奏慢，后面越来越好。",
      "createdAt": "2026-11-18T09:00:00+08:00",
      "updatedAt": "2026-11-18T09:00:00+08:00"
    }
  ],
  "total": {"reviews": 37}
}
```

### 8.2 profiles（作者档案）

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `id` | string | 是 | `p-` 前缀，文件内唯一，建议 `p-<序号>` |
| `nickname` | string | 是 | 昵称，最长 40 字符；为空写「匿名读者」 |
| `avatar` | string | 否 | 头像相对路径，指向 `mybooks/avatars/` 下的文件 |

规则：

- 头像路径相对 OPF 解析，指向 `mybooks/avatars/` 下的文件。
- 档案只保存展示所需信息，不写 `reader_id`、邮箱、IP、登录名。
- 一个作者只出现一条档案；批注、漂流瓶、评论用 `author` 引用档案 id。
- 昵称按纯文本处理，不允许 HTML。
- 头像缺失时省略 `avatar`，MyReader 用昵称首字占位。

### 8.3 annotations（批注元数据）

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `id` | string | 是 | 与正文 `mbk-anno--id-<id>` 一致，`[a-z0-9-]`，最长 40 |
| `noteId` | string | 是（来源为笔记时） | 来源为 `reading_records` 时必填，用于与 `/api/sync` 去重；仅手工新增、无来源记录时可空 |
| `author` | string | 否 | 档案 id；缺失时按匿名读者展示 |
| `style` | string | 否 | `highlight` / `underline` / `squiggly`；为空表示仅笔记 |
| `color` | string | 否 | `red` / `yellow` / `green` / `blue` / `violet` 或 `#RRGGBB`；缺省按 `yellow` |
| `note` | string | 否 | 留言，纯文本，最长 3000 字符，换行保留为 `\n` |
| `locator` | object | 否 | 定位信息，结构同 §8.4；`unlocated=true` 时只用于列表展示 |
| `unlocated` | bool | 否 | 引文无法落到正文时为 `true`，不写内联 span，只在 MyReader 列表展示 |
| `createdAt` / `updatedAt` | string | 是 | ISO 8601，带时区 |

规则：

- 正文类名决定样式与预设色，元数据只提供留言、作者与自定义色的 `#RRGGBB` 原值；二者不一致时以正文类名为准。
- 生产侧必须校验 `style/color` 与正文类名一致；不一致时按正文修正并写入报告，不能静默放过。
- `note` 为空且 `style` 为空表示没有可渲染内容，不写入正文与元数据。
- `note` 非空、`style` 为空表示仅笔记批注，正文写 `mbk-anno--noteonly` 与脚注引用。
- `note` 为空、`style` 非空表示纯高亮/下划线/波浪线，不写脚注。
- 同一条批注的多个正文片段共用一个 `id`；`id` 由 `noteId` 稳定推导，不使用序号。
- 引文找不到但已经有 `noteId` 的批注，写 `unlocated=true` 与 `locator`，由 MyReader 放入「未定位批注」列表；不写正文 span 与脚注。
- 正文没有对应片段且没有 `unlocated` 标记的元数据视为不合规，自检失败。

### 8.4 bottles（漂流瓶）

漂流瓶是用户投放到书中的标记，展示内容固定为头像、昵称、地址、留言四项。

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `id` | string | 是 | `bt-` 前缀，文件内唯一 |
| `author` | string | 是 | 档案 id，提供头像与昵称 |
| `address` | string | 是 | 用户投瓶时填写的地址，最长 40 字符 |
| `message` | string | 是 | 留言，纯文本，最长 500 字符 |
| `locator` | object | 否 | 投放位置；没有时只出现在漂流瓶面板 |
| `annotationId` | string | 否 | 关联某条批注，点击批注可看到瓶子 |
| `createdAt` | string | 是 | ISO 8601，带时区 |

`locator`：

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `href` | 有 `locator` 时必填 | 章节路径，相对 OPF |
| `quote.text` | 否 | 投放处的原文，建议填写 |
| `quote.prefix` / `quote.suffix` | 否 | 上下文，各最多 32 字符 |
| `cfi` | 否 | 基于派生 EPUB 的 CFI，作为加速提示 |
| `chapterIndex` | 否 | spine 序号，从 0 开始 |
| `position` | 否 | 章节内纯文本进度，0 到 1，按文本长度归一化，不是滚动像素 |

`position` 计算：

- 取章节 `body` 内所有可见文本节点的字符总数（Unicode code point，排除 `script/style`，不含 `mbk-note` 脚注块）。
- 空白按折叠后的单个空格计数；标题文字与正文一样计入。
- `position = 定位点之前的文本字符数 / 章节文本总字符数`，范围 0 到 1。
- MyReader 解析时按 `chapterIndex` 取章节，再按 `position` 找最近的文本节点；无法唯一定位时回退到章节起点。
- 定位优先级固定为 `cfi` → `quote` → `chapterIndex + position` → 章节起点。

漂流瓶写入的展示内容固定为四项：

| 内容 | 来源字段 | 说明 |
| --- | --- | --- |
| 头像 | `profiles[].avatar` | 内嵌图片路径，缺失时用昵称首字占位 |
| 昵称 | `profiles[].nickname` | 最长 40 字符 |
| 地址 | `bottles[].address` | 用户投瓶时填写，最长 40 字符 |
| 留言 | `bottles[].message` | 纯文本，最长 500 字符 |

规则：

- 地址按瓶保存，是用户投瓶时的快照；用户后来改资料不影响已投放的瓶子。
- 地址是用户主动填写的展示信息，不从 IP、GPS、阅读记录推断。
- 漂流瓶不修改正文，不插入可见标记；显示位置由 MyReader 根据 `locator` 决定。
- `locator.href` 指向的章节不存在时忽略 `locator`，只在漂流瓶面板展示。
- `annotationId` 指向的批注不存在时忽略该字段，不影响漂流瓶展示。
- 没有 `locator` 的漂流瓶只出现在「漂流瓶」面板，按时间倒序。
- 单本最多 200 条，超出按 `createdAt` 倒序截断，并在报告中标注。
- 漂流瓶只支持公开可见，不做匿名、定向或加密。
- 投瓶入口放在 MyReader 阅读界面：选中文字或停在当前位置，填写留言与地址后保存到 MyBooks 的 `book_bottles`。
- 投瓶时必须填写地址，可以只写到城市级；未填写时接口拒绝投放。
- 投瓶界面必须明确提示「地址会随公开派生 EPUB 分发」，用户勾选同意后才能保存；`book_bottles.address_consent` 记录同意状态与时间。
- 导出只读取 `address_consent = 1` 的漂流瓶；未同意的历史数据跳过并报告。
- 投瓶时地址可修改，保存后作者可以删除自己的瓶子，删除只影响后续导出的版本。

### 8.5 reviews（评论）

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `id` | string | 是 | `rv-` 前缀，文件内唯一 |
| `reviewId` | int | 否 | `book_reviews.id` |
| `author` | string | 是 | 档案 id |
| `rating` | int | 是 | 0 到 10，与 MyBooks 评分刻度一致 |
| `comment` | string | 否 | 纯文本，最长 5000 字符 |
| `createdAt` / `updatedAt` | string | 是 | ISO 8601，带时区 |

规则：

- 只写 `status = approved` 且未删除的评论。
- 单本最多 50 条，按 `update_time` 倒序。
- `total.reviews` 是审核通过的总数，可能大于 `reviews` 长度，MyReader 用来显示「仅收录最近 N 条」。
- 评论卡片不展示地址，只展示昵称、头像、评分与正文。

### 8.6 头像资源

| 项目 | 要求 |
| --- | --- |
| 路径 | `mybooks/avatars/<sha256前16位>.<ext>`，相对 OPF |
| 格式 | PNG、JPEG、WebP；不接受 SVG 和 GIF |
| 尺寸 | 最长边不超过 256 像素，超过时等比缩放 |
| 大小 | 单张不超过 200KB，超过时重新编码 |
| 元数据 | 去除 EXIF、ICC 之外的隐私信息 |
| 注册 | 必须注册到 OPF manifest，`media-type` 与真实格式一致 |
| 复用 | 同一头像按哈希去重，只存一份 |
| 外链 | 禁止在 `avatar` 字段写 `http://`、`https://`、`data:` |

头像获取失败时省略 `avatar`，不阻断任务；MyReader 回退到昵称首字占位。

### 8.7 上限与校验

| 项目 | 上限 |
| --- | --- |
| `social.json` 单文件 | 24MB |
| 批注 | 2000 条 |
| 漂流瓶 | 200 条 |
| 评论 | 50 条 |
| 档案 | 1000 条 |
| 单条留言 | 批注 3000 字符，漂流瓶 500 字符，评论 5000 字符 |
| 单条批注片段 | 20 个 |
| 头像单张 | 200KB |
| 头像总量 | 15MB |

字节预算：

- 2000 条批注 × 3000 个中文字符，UTF-8 最坏约 18MB；加 JSON 键名、转义、漂流瓶、评论与档案，控制在 24MB 以内。
- 头像总量先到先得，优先批注作者与漂流瓶作者，其次评论作者；超出 15MB 时降低尺寸或省略低优先级头像，并写报告。
- 单条留言超过上限时截断，并在 `stats` 与报告中标注；不生成半截 UTF-8 字符。

超出上限时按时间倒序截断，并在 `extension.json` 的 `stats` 与任务报告中标注。

v1 保持单个 `social.json`，用 24MB 上限控制体积；如果后续实际数据经常逼近上限，再按章节拆成 `social/index.json` + `social/section-<n>.json`，通过 `files.social` 指向索引文件，MyReader 惰性加载。

## 9. revisions.json（文字修订）

文字修订直接改正文，`revisions.json` 只留记录，便于溯源和回退。

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `id` | 是 | `rv-` 前缀，文件内唯一 |
| `scope` | 是 | `book` / `section` / `range` |
| `anchor` | 范围不是 `book` 时必填 | `{href, cfi?, xpath?, offset?, length?, quote}` |
| `match` | 是 | `{mode, query, replacement, caseSensitive}` |
| `reason` | 否 | `typo` / `term` / `sensitive` / `custom` |
| `order` | 否 | 执行顺序，小的先执行 |
| `applied` | 是 | `{occurrences, markup, sample?, truncated?}`，`markup` 取 `span` 或 `none` |

规则：

- `mode` v1 只支持 `literal` 与 `whole-word`，不开放正则。
- 替换文本按纯文本写入，最长 1000 字符，不允许换行。
- 不跨文本节点匹配；命中 `script`、`style`、`code`、`pre`、`rt`、`rp`、`svg`、`math` 的文本跳过。
- `quote.text` 与实际内容不一致时整条规则失败，报告 `anchor_mismatch`。
- 同一锚点命中多处且没有 `cfi` 时报告 `ambiguous`，不写入。
- `settings.revisionMarkup = span` 时，改后文本包在 `span.mbk-rev` 里，用 `mbk-rev--id-<规则 id>` 关联记录；被替换原文只写在 `revisions.json`，不写进属性。
- 没有文字修订时可以省略整个文件与配置。

```html
<p>请输入<span class="mbk-rev mbk-rev--id-rv-0001">账号</span>和密码</p>
```

示例：

```json
{
  "schema": "https://mybooks.top/ns/epub#revisions",
  "version": "1.0",
  "items": [
    {
      "id": "rv-0001",
      "scope": "range",
      "anchor": {
        "href": "OEBPS/Text/ch03.xhtml",
        "xpath": "/html/body/div[2]/p[7]/text()[1]",
        "offset": 118,
        "length": 2,
        "quote": {"text": "帐号", "prefix": "请输入", "suffix": "和密码"}
      },
      "match": {"mode": "literal", "query": "帐号", "replacement": "账号", "caseSensitive": true},
      "reason": "typo",
      "order": 1,
      "applied": {
        "occurrences": 1,
        "markup": "span",
        "sample": [
          {"href": "OEBPS/Text/ch03.xhtml", "xpath": "/html/body/div[2]/p[7]/span[1]", "quote": "账号"}
        ]
      }
    }
  ]
}
```

## 10. MyReader 解析与渲染

### 10.1 发现与合并

- 打开书籍时读取一次 OPF，按第 5 节顺序发现扩展。
- 加载 `extension.json`，按 `files.social` 加载 `social.json`；文件缺失时只处理正文标记。
- 校验 `schema`、`version`、JSON 结构；主版本过高时忽略扩展，正常打开书籍。
- 建立 `profiles` 索引，再把 `annotations`、`bottles`、`reviews` 关联到档案。
- 解析失败的扩展只记录诊断，不阻断打开，不弹错误对话框。

### 10.2 批注渲染

- 扫描章节里带 `mbk-anno--id-*` 类名的 `span`，按 id 合并多个片段。
- 确保章节清洗（DOMPurify）保留 `mbk-anno*`、`mbk-note*`、`mbk-anno-ref` 类名，否则批注标记会丢失。
- 样式由 `mbk-anno--*` 类与 `social.json` 的 `style/color` 决定；MyReader 仍用 SVG overlayer 绘制，不依赖 `anno.css`。
- `mbk-anno--noteonly` 片段只在起点画气泡，不画高亮。
- 有 `mbk-anno-ref` 与 `mbk-note` 时，MyReader 隐藏这两个元素并拦截引用点击，改用自身批注卡片；`social.json` 缺失时回退读取 `mbk-note` 的文本与作者。
- 点击或长按片段弹出批注卡片：头像、昵称、留言、时间；没有留言时只显示高亮，不弹空卡片。
- 批注卡片只读，不提供编辑、删除、复制到笔记的入口。
- 批注落在链接文字上时，保持链接可点击；长按或点击 `†` 才打开批注卡片。
- 与 `/api/sync` 拉到的批注去重：`noteId` 相同则以正文内联批注为准，不再叠加一层高亮。
- 阅读派生版本时，如果 `social.json` 带了批注，只以 `own=1` 拉自己的批注，不再拉他人共享批注；他人批注以扩展快照为准。
- 正文里找不到元数据的批注照常显示样式，不弹卡片；`unlocated=true` 的批注进入「未定位批注」列表，只显示原文、留言与章节提示，不画高亮。

### 10.3 漂流瓶渲染

- 有 `locator` 的漂流瓶在对应段落附近显示一个小瓶子图标，点击弹出卡片。
- 卡片展示头像、昵称、地址、留言、时间；地址为空时不显示地址行。
- 没有 `locator` 的漂流瓶只出现在侧栏「漂流瓶」面板，按时间倒序。
- 漂流瓶图标是 MyReader 的界面元素，不写入 XHTML，不影响其他阅读器。
- 设置项「显示漂流瓶」默认开启，关闭后图标与面板入口隐藏。

### 10.4 评论渲染

- 侧栏新增「书籍评论」入口，只在存在 `reviews` 时显示。
- 列表项展示头像、昵称、评分、评论正文、时间，只读。
- 显示「仅收录最近 N 条，共 M 条」，数据来自 `reviews.length` 与 `total.reviews`。
- 不提供在阅读器内发表评论的入口。

### 10.5 降级、去重与性能

- 没有 `social.json` 时，正文批注仍按类名显示样式；漂流瓶与评论不显示。
- 批注、漂流瓶、评论的解析互不影响，单条失败只跳过单条。
- 批注按章节惰性处理，不一次性构建全书 DOM 范围。
- 单个 `social.json` 超过 24MB 或条目超过上限时，截断并提示，不阻塞阅读。
- 首屏渲染不等待社交内容；章节渲染完成后再叠加图标与交互。
- 版本不满足 `reader.minVersion` 时提示「扩展需要更新版本」，书籍继续可读。

### 10.6 派生版本获取

- 书籍详情接口返回 `epubVariants[]` 时，MyReader 展示版本名、大小、生成时间。
- 下载走 `GET /api/book/<id>.epub?variant=<variant_id>`，鉴权与配额与普通下载一致。
- 本地书籍标识使用 `cloud-<id>-<format>-<variantId>`，与服务端 §10.7 的新语法一致。
- 比对 `sourceSha256`，原书更新后提示「派生版本已过期」。
- 派生版本的进度与批注独立存储，不覆盖原书。
- 派生版本的批注是导出时快照，界面要标注「快照」，避免用户误以为是实时共读。

### 10.7 book_hash 与统计契约

采用扩展 hash 语法，给派生版本独立标识。原书 hash 保持不变，避免影响已有书籍。

| 对象 | 格式 | 示例 |
| --- | --- | --- |
| 原书 | `cloud-<bookId>-<format>` | `cloud-8502-epub` |
| 派生版本 | `cloud-<bookId>-<format>-<variantId>` | `cloud-8502-epub-share-20261215` |

解析规则：

```text
^cloud-(\d+)-([A-Za-z0-9]+)(?:-([a-z0-9-]{1,40}))?$
```

- 第 1 组是 `book_id`，第 2 组是 `format`，第 3 组是 `variant_id`；原书没有第 3 组。
- `variant_id` 只允许 `[a-z0-9-]`，不允许与 format 混淆的空串。
- 解析失败仍返回现有的非法占位值，不抛异常。
- `webserver/models.py` 的 `parse_book_id_from_reading_record_hash` 与 `parse_format_from_hash` 必须使用同一套正则。
- MyReader 侧 `getCloudBookId` / `parseFormatFromBookHash` 必须支持可选第三段；本地缓存键包含完整 hash。
- `/api/sync` 的共享批注按解析出的 `book_id` 查询，派生版本仍能拿到同一本书的共享数据；派生版本按 §7.5 的规则只使用扩展快照。

统计表：

- `BookReadingStats` 增加 `variant_id` 列，默认空字符串，不能为 `NULL`，避免 SQLite 唯一键把多个 NULL 当成不同行。
- 唯一键改为 `(reader_id, book_id, format, variant_id)`；原书记录 `variant_id = ''`。
- 统计写入与查询都带上 `variant_id`；原书与派生版本分别累计，不再混在同一行。
- 旧数据迁移时把 `variant_id` 填为空字符串，保持原书统计连续。
- 阅读时长、进度、批注计数等所有按 `book_hash` 聚合的查询都要检查是否遗漏 `variant_id`。

测试要求：

- 原书 hash 解析为 `book_id=8502`、`format=epub`、`variant_id=''`。
- 派生 hash 解析为 `book_id=8502`、`format=epub`、`variant_id=share-20261215`。
- 两个 hash 的统计行互不覆盖，共享批注按 book_id 仍可查到。
- 非法 hash 返回占位值并记录告警，不影响其他记录。

## 11. 版本与兼容

| 变化 | 处理 |
| --- | --- |
| 次版本新增字段 | 老 MyReader 忽略未知字段，不报错 |
| 次版本新增文件 | 通过 `files` 增加键，老版本不读 |
| 主版本变更 | 老 MyReader 忽略扩展，正文照常显示 |
| 协议下线 | 保留解析入口，只停止生成新文件 |

- `version` 采用 `major.minor`。
- `social.json`、`revisions.json` 的 `version` 不得高于 `extension.json` 的 `version`；MyReader 以 extension 的主版本判断兼容。
- 任何字段删除或语义变化都必须升主版本。
- 生产者写文件时保证 JSON 合法、UTF-8 无 BOM、键顺序稳定。
- `extension.json` 必须带 `book.sourceSha256`，便于判断产物是否过期。

## 12. 生产侧写入流程

### 12.1 流程

<ol class="mbk-steps">
  <li>创建任务</li>
  <li>预检：格式 / 加密 / 版式 / 大小</li>
  <li>解包并解析 OPF / spine</li>
  <li>执行文字修订</li>
  <li>写入批注 span 与章末脚注</li>
  <li>收集档案并内嵌头像</li>
  <li>生成漂流瓶与评论数据</li>
  <li>写 extension / social / revisions / anno.css</li>
  <li>重打包</li>
  <li>自检并落库</li>
</ol>

顺序固定：修订先做，批注后做，避免批注范围被替换规则破坏。

### 12.2 预检

| 检查项 | 规则 | 失败错误码 |
| --- | --- | --- |
| 书籍与格式 | 必须存在 EPUB 格式与实际文件 | `book.no_epub` |
| 容器 | `META-INF/container.xml` 只有一个 rootfile | `epub.rootfile_invalid` |
| 版式 | `rendition:layout` 为 `pre-paginated` 拒绝 | `epub.fixed_layout` |
| 加密 | 内容加密拒绝；仅字体混淆允许 | `epub.encrypted` |
| 大小 | 原文件默认不超过 500MB | `epub.too_large` |
| 条目数 | 不超过 20000 | `epub.too_many_entries` |
| 压缩比 | 解压比超过 100:1 拒绝 | `epub.zip_bomb` |
| 路径 | 拒绝 `..`、绝对路径、符号链接、重名条目 | `epub.unsafe_path` |
| 路径冲突 | 原书已存在 `mybooks/` 或 `mybooks/avatars/` 目录时拒绝，避免覆盖 | `epub.path_conflict` |
| 签名 | 存在 `META-INF/signatures.xml` 时默认拒绝；`EPUB_VARIANT_STRIP_SIGNATURE` 为 true 时剥离并在报告说明 | `epub.signed` |
| 正文 | 至少有一个可解析的 XHTML 章节 | `epub.no_content` |

### 12.3 批注内联

- 候选批注来自 `reading_records` 的 `notes`：本人记录 + 作者已开启共享的他人记录。
- 过滤已删除、`type = ink` 的记录；书签与摘录不写内联批注，也不写入 `social.annotations`。
- 有 `noteId` 的批注必须写 `noteId`；批注 id 由 `noteId` 稳定推导为 `an-<sha1(noteId) 前 12 位>`，正文类名与 `social.annotations[].id` 必须一致。
- 在修订后的章节文本中按 `quote.text` 定位；命中唯一才写内联 span；多处命中写 `unlocated=true` 并在报告标注 `ambiguous`，无命中但有 `cfi`/`quote` 时同样写 `unlocated=true`，两者都没有则跳过并记录。
- 同一条批注跨行内标签时拆成多个片段，共用一个 `mbk-anno--id-<id>`；跨段落时按块拆分，最多 20 段。
- 有留言时在第一个片段后写 `mbk-anno-ref`，并在章节末尾写 `mbk-note`；留言为空时只写高亮 span。
- 仅笔记批注写 `mbk-anno--noteonly`，不写高亮样式。
- 自定义色按 `#RRGGBB` 生成 `mbk-anno--c-<hash>` 类，并在 `anno.css` 写实际色值；命名色使用默认色板。
- 作者信息生成一条 `profiles` 记录，昵称取 `name`，回退 `username`，再回退「匿名读者」。
- 留言写入 `social.json` 的 `annotations[].note`，同时写入章末 `mbk-note` 供其它阅读器读取；`mbk-note-meta` 写昵称与日期。
- 源数据带 `global=true` 时按同章节所有出现处写 span；当前同步载荷没有稳定携带该字段时按单范围处理，并在报告里说明。
- 引文找不到或落在被替换文本内时，写 `unlocated=true` 与 `locator`（href + 原 quote 或 cfi），不写正文 span；MyReader 放进「未定位批注」列表。完全没有 locator 的批注跳过并报告。

### 12.4 漂流瓶、评论与档案

- 漂流瓶来自新增表 `book_bottles`，只导出 `status = public`、`address_consent = 1`、`address_consent_at` 非空且未删除的记录。
- 地址按瓶读取，快照写入 `bottles[].address`；未同意公开地址的记录一律跳过。
- 评论来自 `book_reviews`，只导出审核通过且未删除的记录，最多 50 条。
- 每条批注、漂流瓶、评论的作者都汇总到 `profiles`，同一个人只出现一次。
- 漂流瓶必须有作者档案；作者不存在或已删除时跳过该瓶并报告，不写孤立引用。
- 关闭共享批注或评论功能时，即使任务勾选也不写入，报告中说明原因。
- 地址字段异常缺失时，跳过该瓶并计入跳过数量，不写空字符串。

### 12.5 头像内嵌

- 优先使用站内头像文件，其次下载 `Reader.avatar` 指向的远程图片。
- 下载超时、格式不支持、解码失败时省略头像，不阻断任务。
- 统一缩放到最长边 256 像素，去除 EXIF，按字节哈希命名。
- 同一哈希只写一份；写入后注册到 OPF manifest。
- 不把原始远程 URL 写进 `social.json`。

### 12.6 重打包与自检

- `mimetype` 第一，`STORED`，无额外字段。
- 其余条目按原顺序写回，新增 `mybooks/` 文件放在最后。
- 固定 ZIP 时间戳与压缩级别，保证同一输入得到同一哈希。
- 修改 OPF 时，除 `dcterms:modified` 外不改动原有元数据值。
- EPUB 3 更新 `dcterms:modified`，并把原值写入 `mybooks:source-modified`；EPUB 2 只补 `mybooks:*` meta。
- 保留原书 `encryption.xml` 与字体混淆资源，不重新加密。
- 自检项：ZIP 结构、mimetype、OPF 可解析、spine 数量、正文批注 id 与 `social.annotations` 对应关系、每个 `mbk-anno-ref` 都有对应 `mbk-note`、每个 `mbk-note` 都有引用与元数据、头像文件存在、`social.json` 与头像总量未超限、产物总大小不超过 `EPUB_VARIANT_MAX_OUTPUT_MB`、`variant.hash` 与 §10.7 一致、产物 SHA-256。
- 未定位批注占候选批注比例超过 `EPUB_VARIANT_UNLOCATED_MAX_RATIO` 时，任务停在 `verifying` 并标记需管理员确认；确认后继续，取消则清理产物。

### 12.7 任务、接口与存储

任务状态：`pending`、`preparing`、`rewriting`、`packing`、`verifying`、`succeeded`、`failed`、`canceled`。

并发控制：同一本书只允许一个生成任务；全局同时执行不超过 `EPUB_VARIANT_MAX_CONCURRENT` 个，其余排队。任务支持取消与超时，取消后清理临时目录与半成品。

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| POST | `/api/admin/book/<id>/epub-variants` | 创建任务 |
| GET | `/api/admin/book/<id>/epub-variants` | 版本列表 |
| GET | `/api/admin/book/<id>/epub-variants/<variant_id>` | 状态与报告 |
| DELETE | `/api/admin/book/<id>/epub-variants/<variant_id>` | 删除版本 |
| GET | `/api/book/<id>.epub?variant=<variant_id>` | 下载派生文件 |
| GET | `/api/book/<id>` | 详情增加 `epubVariants[]` |

`epubVariants[]` 固定字段：`variantId`、`label`、`size`、`sha256`、`sourceSha256`、`createdAt`、`downloadUrl`、`expired`。只对已登录用户返回；`expired` 由 `sourceSha256` 与当前原书比对得出。`downloadUrl` 必须带 `variant` 参数，不在详情里直接暴露文件路径。

漂流瓶接口：

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| POST | `/api/book/<id>/bottles` | 投放漂流瓶，参数为留言、地址、地址公开同意、定位 |
| GET | `/api/book/<id>/bottles` | 列出公开漂流瓶，按时间倒序 |
| DELETE | `/api/book/<id>/bottles/<bottle_id>` | 删除自己的漂流瓶 |
| PATCH | `/api/admin/book/<id>/bottles/<bottle_id>` | 管理员隐藏/恢复，body 为 `{"status":"hidden"}` 或 `{"status":"public"}` |

投瓶与删除需要登录；留言最长 500 字符，地址最长 40 字符；定位结构同 `bottles[].locator`。频率限制默认每用户每分钟 3 次、每天 20 次，同一本书最多 200 条公开瓶；重复内容、空白内容、超长内容、含外链或命中敏感词的内容拒绝并返回具体原因。隐藏/恢复写审计日志，`hidden` 不参与导出。

存储：

- 派生文件放 `EPUB_VARIANT_DIR`，默认 `/data/epub-variants`，按 `book_id/variant_id.epub` 存放。
- `epub_variants` 表字段：`id`、`book_id`、`variant_id`、`variant_hash`、`label`、`status`、`file_path`、`file_size`、`sha256`、`source_sha256`、`params_json`、`report_json`、`created_by`、`create_time`、`update_time`。
- 删除书籍时同步删除派生文件与记录；每本书默认保留最近 10 个版本，超出时从最旧开始清理。
- `source_sha256` 与当前原书不一致的版本标记 `expired`，只提示不自动删除，由管理员决定重建或下架。

新增漂流瓶数据表 `book_bottles`：

| 字段 | 说明 |
| --- | --- |
| `id` | 主键 |
| `book_id` | 书籍 id |
| `reader_id` | 投放者 id |
| `message` | 留言，最长 500 字符 |
| `address` | 用户填写的地址，必填，最长 40 字符 |
| `address_consent` | 是否同意地址随派生文件公开，1/0，必填 |
| `address_consent_at` | 同意时间，`address_consent = 1` 时必填 |
| `locator_json` | 投放位置，结构同 `bottles[].locator` |
| `annotation_id` | 关联的批注 id，可空 |
| `status` | `public` / `hidden` |
| `create_time` / `update_time` | 时间 |
| `deleted_at` | 软删除 |

索引与状态：

- 建议索引 `(book_id, status, create_time)` 与 `(reader_id, book_id, create_time)`，分别服务列表与限流查询。
- `reader_id` 关联 `readers.id`；读者账号删除后瓶子保留但导出时跳过并报告，不写孤立 `author` 引用。
- `status` 只允许 `public` / `hidden`；作者删除使用 `deleted_at`，管理员隐藏只改 `status`。
- 隐藏/恢复、删除、导出都要写审计记录。

配置：

| 配置 | 默认值 | 说明 |
| --- | --- | --- |
| `EPUB_VARIANT_ENABLED` | false | 功能总开关 |
| `EPUB_VARIANT_DIR` | `/data/epub-variants` | 派生文件目录 |
| `EPUB_VARIANT_MAX_MB` | 500 | 原书大小上限 |
| `EPUB_VARIANT_MAX_ANNOTATIONS` | 2000 | 批注上限 |
| `EPUB_VARIANT_MAX_BOTTLES` | 200 | 漂流瓶上限 |
| `EPUB_VARIANT_MAX_REVIEWS` | 50 | 评论上限 |
| `EPUB_VARIANT_MAX_SOCIAL_MB` | 24 | `social.json` 大小上限 |
| `EPUB_VARIANT_AVATAR_MAX_KB` | 200 | 单张头像大小 |
| `EPUB_VARIANT_AVATAR_TOTAL_MB` | 15 | 头像总量上限 |
| `EPUB_VARIANT_MAX_OUTPUT_MB` | 600 | 派生 EPUB 产物总大小上限 |
| `EPUB_VARIANT_UNLOCATED_MAX_RATIO` | 0.2 | 未定位批注占比阈值，超过时要求管理员确认 |
| `BOTTLE_RATE_PER_MINUTE` | 3 | 单用户每分钟投瓶上限 |
| `BOTTLE_RATE_PER_DAY` | 20 | 单用户每天投瓶上限 |
| `BOTTLE_MAX_PER_BOOK` | 200 | 单本书公开漂流瓶上限 |
| `EPUB_VARIANT_MAX_CONCURRENT` | 2 | 全局并发生成任务数 |
| `EPUB_VARIANT_STRIP_SIGNATURE` | false | 为 true 时剥离 `META-INF/signatures.xml`，否则预检拒绝 |
| `EPUB_VARIANT_KEEP_PER_BOOK` | 10 | 每本书保留版本数 |

管理端：

- 书籍详情页新增「扩展版本」入口，仅管理员可见。
- 表单包含版本名、是否写入批注、漂流瓶、评论、是否生成 `anno.css`、替换规则列表。
- 规则支持逐条添加与 JSON 批量导入；任务完成后展示报告与下载地址。
- 删除与重新生成需要二次确认；所有文案进入现有 i18n 配置。

## 13. 数据来源与过滤

| 数据 | 来源 | 过滤条件 | 去向 |
| --- | --- | --- | --- |
| 批注 | `reading_records`，`kind = notes` | 未删除；作者已开启共享；有引文；`type != ink`；按 id 取最新 | 正文 `span.mbk-anno` + `social.annotations` |
| 漂流瓶 | `book_bottles` | `status = public`；未删除；最多 200 条 | `social.bottles` |
| 评论 | `book_reviews` | `status = approved`；`deleted_at` 为空；最多 50 条 | `social.reviews` |
| 昵称/头像 | `readers` | 活跃读者；昵称空时回退「匿名读者」 | `social.profiles` + `avatars/` |
| 地址 | `book_bottles.address` | 用户填写；必填；`address_consent = 1`；最长 40 字符 | `social.bottles[].address` |
| 文字修订 | 任务参数或规则文件 | 长度、数量、顺序校验通过 | 正文 + `revisions.json` |

开关依赖：

- 共享批注依赖 `ENABLE_SHARED_NOTES` 与共享阅读模块；关闭时只写任务发起人的公开批注。
- 评论依赖 `ENABLE_BOOK_REVIEW`；开启审核时只写通过审核的记录。
- 漂流瓶依赖新功能开关，关闭时不写入。

## 14. 安全与隐私

- 输入 EPUB 视为不可信：防 ZIP 炸弹、路径穿越、XML 外部实体、超大单文件。
- 正文批注只允许 `mbk-anno*`、`mbk-note*`、`mbk-anno-ref` 类名与固定结构，不写用户提供的 `style`、事件属性或脚本。
- 批注留言、漂流瓶留言、评论一律按纯文本处理，MyReader 渲染时转义。
- 头像不接受 SVG、GIF 与远程 URL，避免脚本与追踪；下载时限制大小、超时与格式。
- 地址是用户主动填写的展示信息，不做 IP、GPS 推断；按用户填写原样写入，建议只到城市级，最长 40 字符。
- 投瓶时必须勾选「地址会随公开 EPUB 分发」；`address_consent = 1` 且 `address_consent_at` 非空才允许导出，未同意的历史数据不写。
- 地址必填是本轮产品决策，风险由产品负责人接受；缓解手段是投瓶同意、城市级建议、管理员导出前确认与审计。
- 已分发的 EPUB 无法远程撤回；作者删除或管理员隐藏后，重新生成的版本不再包含，旧文件需管理员下架或重建。
- 管理员导出前必须看到包含范围确认（公开批注、漂流瓶、评论、头像、地址），操作写入审计日志。
- 只写公开数据；不写 `reader_id`、邮箱、IP、阅读时长。
- 漂流瓶与评论的作者可请求删除；删除后重新生成的版本不再包含。
- 删除版本同时删除派生文件与未被其他版本引用的头像，并写审计。
- MyReader 不执行扩展里的脚本，不根据扩展内容发起网络请求。

## 15. 验收用例

| 编号 | 场景 | 预期 |
| --- | --- | --- |
| A1 | 纯高亮批注写入正文 | span 同时带 `mbk-anno--highlight`、`mbk-anno--yellow`、`mbk-anno--id-*`，文字不变，无 `mbk-anno-ref`、无 `mbk-note`；MyReader 画高亮，其它阅读器按 CSS 显示背景色 |
| A2 | 下划线 + 留言批注 | span 带 `mbk-anno--underline` 与 `mbk-anno--id-*`，后接 `mbk-anno-ref`，章末有 `mbk-note`；MyReader 点 span 显示卡片，EPUBReader 点 `†` 跳到留言 |
| A3 | 波浪线批注 | span 带 `mbk-anno--squiggly` 与 `mbk-anno--id-*`；支持 CSS3 的阅读器显示波浪线，旧阅读器退化为下划线，不丢文字 |
| A4 | 仅笔记、无高亮批注 | span 带 `mbk-anno--noteonly` 与 `mbk-anno--id-*`，并有 `mbk-anno-ref`；MyReader 只画气泡，其它阅读器显示原文与脚注链接 |
| A5 | 漂流瓶带头像、昵称、地址、留言 | MyReader 卡片展示四项；其他阅读器不显示 |
| A6 | 投瓶未填写地址 | 接口拒绝投放；历史数据缺地址时卡片隐藏地址行，任务报告提示数据异常 |
| A7 | 头像下载失败 | 任务成功，档案无 `avatar`，MyReader 用首字占位 |
| A8 | 头像超过 200KB 或 256 像素 | 缩放并重新编码后写入，manifest 注册正确 |
| A9 | `social.json` 含 `<script>` 留言 | 文件中为转义文本，MyReader 不执行，显示原文 |
| A10 | 评论含待审核、已屏蔽、已通过 | 只写已通过；`total.reviews` 为通过总数 |
| A11 | 批注引文落在被替换文本内 | 能映射到替换后文本时保留批注并重定位；无法映射时按 A30 处理，不静默丢弃 |
| A12 | 同一引文在一个章节出现三次 | 报告 `ambiguous` 并写 `unlocated=true`，不写入任何内联 span，留言可在未定位列表查看 |
| A13 | 旧版本 MyReader 打开派生文件 | 正常打开，看到替换后的正文；批注样式、漂流瓶、评论按能力降级，不报错 |
| A14 | 其他阅读器打开派生文件 | 正文正常；高亮/下划线按 CSS 渲染，有留言时可点 `†` 跳到章末；漂流瓶与评论不出现 |
| A15 | EPUB 2 书籍 | 生成、发现、批注、漂流瓶都正常；批注标记不用 `data-*`，笔记块用 `div` |
| A16 | 固定版式 EPUB | 创建任务被拒绝，返回 `epub.fixed_layout` |
| A17 | 仅字体混淆的 EPUB | 允许生成，`encryption.xml` 与字体资源保持原样 |
| A18 | 生成前后对比原书 | 原书 SHA-256 不变，派生文件独立存放 |
| A19 | 相同参数与数据快照重复提交 | 命中已有产物，返回同一 `variantId` 与哈希 |
| A20 | 原书更新后下载旧版本 | 详情标记 `sourceSha256` 不一致，MyReader 提示过期 |
| A21 | 2000 条批注 + 200 条漂流瓶 + 1000 个头像 | 打开不卡死；`social.json` ≤24MB、头像总量 ≤15MB、产物总大小 ≤600MB，超出部分截断或降低头像质量并提示 |
| A22 | 自定义色批注 | 生成 `mbk-anno--c-<hash>`，CSS 写实际色值；MyReader 用同一个色值，其它阅读器不出现默认黄色 |
| A23 | 批注跨行内标签或跨段落 | 多个同 id 片段，共用一个脚注块；MyReader 合并成一个卡片 |
| A24 | 全局批注 | 每个出现处都有高亮 span；每章只有一个 `mbk-note`，`†` 只出现在首个出现处；MyReader 每个出现处都能点开卡片 |
| A25 | 批注落在链接文字内 | 不产生嵌套 `<a>`；引用标记放在最近链接之后；链接仍可点击 |
| A26 | EPUB 2 严格校验 | 正文无 `data-*`、无 `epub:type`、无 `aside`；笔记用 `div`，严格 XHTML 1.1 校验通过 |
| A27 | 无 CSS 的阅读器打开 | 正文可读，显示 `†` 与章末留言，不出现乱码或多余字符 |
| A28 | `social.json` 缺失 | 正文样式仍在；MyReader 用章末 `mbk-note` 兜底显示留言与作者 |
| A29 | 同一条笔记重复导出 | `noteId` 必填，批注 id 由 `noteId` 稳定推导；MyReader 不重复画高亮、不重复出卡片 |
| A30 | 批注引文落在被替换文本内 | 无法映射时写 `unlocated=true` 与 locator，MyReader 在「未定位批注」列表展示，不丢留言 |
| A31 | 批注没有引文但有 cfi | 写 `unlocated=true` 与 cfi 定位；两者都没有时跳过并报告 |
| A32 | 投瓶未勾选地址公开同意 | 接口拒绝投放；已同意但地址为空的记录在导出时跳过并报告 |
| A33 | 漂流瓶刷屏或违规 | 触发频率限制；管理员可隐藏/恢复，隐藏的瓶子不进入派生文件 |
| A34 | 输入带 `META-INF/signatures.xml` 的 EPUB | 默认预检拒绝并返回 `epub.signed`；`EPUB_VARIANT_STRIP_SIGNATURE = true` 时剥离签名并在报告中说明 |
| A35 | 原书已有 `mybooks/` 目录 | 预检拒绝并返回 `epub.path_conflict`，不覆盖原书文件 |
| A36 | 原书与派生版本同时阅读 | hash 分别解析为无 variant 与带 variant；统计行互不覆盖，共享批注仍按 book_id 查到 |
| A37 | 漂流瓶只有 `chapterIndex` + `position` | 按章节纯文本进度解析到唯一位置；无法唯一定位时回退章节起点并记录 |
| A38 | `social.json` 与头像总量接近上限 | `social.json` ≤24MB、头像 ≤15MB；超出部分按优先级降级或截断，任务成功并写报告 |

## 16. 开放问题

| 编号 | 问题 | 建议 |
| --- | --- | --- |
| Q1 | 批注留言放在 `social.json`、正文脚注，还是正文属性 | `social.json` 保存完整元数据，正文脚注保存纯文本留言与作者，供其它阅读器读取；正文属性会膨胀且 EPUB 2 不合法，不采用 |
| Q2 | 地址的填写方式与粒度 | 用户投瓶时手动填写，建议只到城市级；不做 IP/GPS 推断。需要在投瓶界面加输入框 |
| Q3 | 漂流瓶是否必须绑定位置 | 不必须。没有 `locator` 时只出现在漂流瓶面板，降低投瓶门槛 |
| Q4 | 是否附带 `anno.css` | 有内联批注时必须附带，否则其它阅读器只看到纯文本；MyReader 始终用自己的主题样式覆盖 |
| Q5 | 头像尺寸与体积上限 | 最长边 256 像素、单张 200KB，够用且不显著增大 EPUB |
| Q6 | 派生版本是否使用独立 `book_hash` | 已定：使用 `cloud-<id>-<format>-<variant_id>`，同步扩展解析正则与统计唯一键，详见 §10.7 |
| Q7 | 漂流瓶是否需要匿名模式 | v1 不做。需求明确要求昵称、头像、地址，匿名会与之一致性冲突 |
| Q8 | 评论只收录 50 条是否够用 | 先按 50 条；如果反馈需要，再增加全量选项与分页 |
| Q9 | 有留言时是否默认写入章末脚注 | 建议默认写。其它阅读器靠它才能看到留言；任务里提供关闭开关，关闭后只在 MyReader 显示 |
| Q10 | 全局批注是否导出所有出现 | 只有源数据带 `global` 时才 fan-out；当前同步载荷不一定带该字段，缺失时按单范围导出 |
| Q11 | 自定义颜色的保真度 | 笔记里存成 `#RRGGBB` 的颜色按原色导出；命名色使用默认色板，MyReader 本地覆盖色不导出，需在报告中提示 |

## 17. 附录

### 17.1 错误码

| 错误码 | 说明 |
| --- | --- |
| `epub_variant.disabled` | 功能未开启 |
| `book.no_epub` | 书籍没有 EPUB 格式或文件缺失 |
| `epub.rootfile_invalid` | container.xml 结构异常 |
| `epub.encrypted` | 内容加密，拒绝处理 |
| `epub.fixed_layout` | 固定版式，v1 不支持 |
| `epub.too_large` | 超过大小上限 |
| `epub.too_many_entries` | 条目数超限 |
| `epub.zip_bomb` | 压缩比异常 |
| `epub.unsafe_path` | 路径不安全 |
| `epub.path_conflict` | 原书已有 `mybooks/` 目录 |
| `epub.signed` | EPUB 带签名，默认拒绝处理 |
| `bottle.rate_limited` | 投瓶超过频率限制 |
| `bottle.consent_required` | 未同意地址随派生文件公开 |
| `epub.no_content` | 没有可解析正文 |
| `epub.write_failed` | 改写或打包失败 |
| `epub.verify_failed` | 产物自检失败 |
| `task.busy` | 同一本书已有生成任务 |

### 17.2 合规检查清单

- `mimetype` 是第一个条目、STORED、内容正确。
- OPF 声明了 `mybooks:extension`，`extension.json` 可解析。
- `social.json` 中每个 `author` 都能在 `profiles` 找到。
- 正文每个 `mbk-anno--id-*` 都能在 `annotations` 找到，反之允许未定位条目。
- 每个 `mbk-anno-ref` 都有对应的 `mbk-note`，每个 `mbk-note` 都有引用和 `annotations` 元数据。
- 正文没有 `data-*`、`style` 或 `epub:type` 误用；EPUB 2 章节可被 XHTML 1.1 严格校验。
- 每个 `avatar` 文件存在、格式正确、已在 manifest 注册。
- 漂流瓶 `locator.href` 指向真实章节。
- 原书 SHA-256 不变，产物 SHA-256 已记录；`variant.hash` 与 §10.7 一致。
- `social.json` ≤24MB、头像总量 ≤15MB、产物总大小 ≤600MB；没有残留的 `META-INF/signatures.xml` 或已在报告说明剥离。
- 旧版 MyReader 与其他阅读器均能正常打开。

### 17.3 代码落点建议

MyBooks：

| 位置 | 内容 |
| --- | --- |
| `webserver/services/epub_variant_service.py` | 任务编排、预检、打包、报告 |
| `webserver/services/epub_variant/` | 解包、XHTML 批注改写、头像处理、OPF 修补、ZIP 重打包 |
| `webserver/handlers/epub_variant.py` | 管理端接口与下载参数 |
| `webserver/models.py` | `EpubVariant`、`BookBottle` |
| `webserver/settings.py` | 第 12.7 节配置项 |
| `tests/test_epub_variant_*.py` | 预检、批注写入、漂流瓶装配、头像、打包、接口 |

MyReader：

| 位置 | 内容 |
| --- | --- |
| `app/src/services/epubExtension.ts` | 扩展发现、解析、校验、缓存 |
| `app/src/app/reader/components/FoliateViewer.tsx` | 批注样式与卡片、漂流瓶图标、过期提示 |
| `app/src/app/reader/components/sidebar/` | 漂流瓶面板、书籍评论面板 |
| `app/src/services/mybooksService.ts` | `epubVariants[]` 与变体下载 |
| `app/src/types/book.ts` | 扩展批注、漂流瓶、评论、档案类型 |
