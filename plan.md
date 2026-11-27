# 重构前的编辑器与 demo 计划

本文件是 pm-all-in-one 大型重构之前的备忘，记录已经形成的判断、编辑器原型的约束和下一步。它不是产品规格；结论经原型验证后，应迁入 dogfood 库的 wiki 节点，届时本文件可以删除。

原型目录已从本仓库的 `demo/` 移到 `/Users/wenchuanzhao/Desktop/my-projects/submodules/phereclus/phereclus-editor`。下文里写成 `phereclus-editor/` 的路径都相对于那个目录。

更新：2026-11-11。

## 一、已形成的判断

以下判断不以「AI 是否读得懂」为前提，只考虑编辑是否顺手和交互上限，并假设未来对交互要求很高。

1. 编辑模型与落盘格式是两个选择。交互上限由编辑模型决定，git 中是否顺手由落盘格式决定，二者可以分别选。
2. 现行 Live 是 CodeMirror 文本加装饰，即 Obsidian 式。在这种模型里，任何交互都必须翻译成一次文本编辑，因此单元格编辑、拖动块、整块选择、可操作的嵌入卡、评论锚点都会碰到上限。表格可视化编辑做过又撤掉，应读作这一上限的表现，而不是用户不需要可视化编辑。
3. 未来的编辑模型应当是结构化文档树，取 ProseMirror 一系（Tiptap、Milkdown），Lexical 作备选。现有 CodeMirror 保留为 Source 模式。
4. 落盘仍用 Markdown，加一套受限扩展：块用指令语法（如 `::: issue-query{status=todo}`），块级锚点用行尾 `^blockId`，提及仍是裸 `@issue-…`。序列化必须确定；无法识别的片段作为原样节点保留。
5. Jira 式整棵树落盘（ADF 那样的 JSON 或 `.ts`）不采用。原因在于人在 git 中审阅 diff 和解冲突，而 JSON 树的冲突无法手动解开。这一理由与 AI 无关。
6. Phereclus 式 `.tsx` 不作正文格式。任意 TSX 无法可视化往返；正文即可执行代码，会在 git 协作的工作区里构成执行风险；每篇文档还都需要编译。`.tsx` 的位置是应用内的块组件库：文档只按名称和参数引用组件，不携带代码。
7. Notion 式交互（斜杠菜单、拖动把手、转换为、整块选择、输入 `## ` 即成标题）不改变上述选型，因为它们的结果都是标准 Markdown 块。实现上用 ProseMirror 单文档承载全文，再在块级节点上叠加交互，以保留跨块的连续文字选择；不照搬 Notion「每块一个独立可编辑单元」的做法。
8. 真正会改变落盘选型的是 Notion 的文档能力（多栏、任意块嵌套子块、逐块颜色、同步块、块内评论锚点），以及正文协作是否离开 git。若改走 Yjs 一类的 CRDT 实时同步，块树 JSON 落盘就是正确选择，git 退为快照。这是另一种产品，须在重构开始前明确决定。
9. 规则：凡是无法序列化为可读 Markdown 的文档能力，要么不做，要么正式重开第 8 条的决定；不得悄悄增加 JSON 旁路文件。

## 二、`phereclus-editor/` 的约束

- 位置在 phereclus 工作区的 `phereclus-editor/`，不在本仓库内，因此不进入本仓库的构建和 CI。
- 不得从 pm-all-in-one 的 `app/` 或 `extension/` 导入；需要的类型或常量复制过来。
- 只做浏览器版，不接 Electron、preload 和 `PmApi`。磁盘访问经一个薄接口（`load(path)` / `save(path, text)`），由 fixtures 或 File System Access API 实现，日后改用 `PmApi` 实现。
- 依赖主版本对齐 `app/package.json`：React 19、Vite 5、TypeScript 5.6；测试用 Vitest 2。
- GitHub 仓库 `WenchuanLiliZhao/pm-all-in-one` 是公开的，而根 `AGENTS.md` frontmatter 写着 `visibility: private`，二者不一致。dogfood 库的真实正文不得复制进仓库；真实样本经环境变量从仓库外的 `new-world` 读取，仓库内只放自写的脱敏样本。

## 三、按问题分区

| 问题 | 做法 | 去向 |
| --- | --- | --- |
| UI 长什么样 | 静态草图（Figma 或并列的几版 HTML） | 用完即弃，只留结论 |
| 交互怎么做 | React 加 Tiptap 或 Milkdown 的真实原型，含块组件、斜杠菜单、拖动把手 | schema、序列化器、块组件迁回产品 |
| harness 怎么做 | 往返金样测试、交互端到端测试、并列展示各种块状态的 lab 页 | 整体迁回，作为产品的验收底座 |

## 四、步骤

- [x] 搭骨架：`phereclus-editor/` 为 Vite + React + TypeScript + Vitest；补根 `.gitignore`；写 `phereclus-editor/AGENTS.md`；在根 `AGENTS.md` 路径表加一行。
- [x] 往返金样测试先行。35 份自写样本在 `phereclus-editor/fixtures/md/`。外部语料读 `PM_DEMO_CORPUS`，未设置时跳过，失败只打印路径和行号。
- [x] 在同一组测试下接入 Tiptap 3.33 与 Milkdown 7.23。结论见附录「引擎对比结果」。工作引擎定为 Tiptap。Milkdown 的目录和依赖已删除。
- [x] 扩展语法的解析与原样序列化在 `phereclus-editor/src/syntax/`。文法见附录「扩展语法」。编辑器 schema 尚未把指令变成节点。
- [x] 块组件库。`phereclus-editor/src/blocks/` 用 `import.meta.glob` 收集 callout、toggle、issue、issue-query、mermaid、plot。mermaid 以 `securityLevel: "strict"` 出 SVG。plot 只显示源码，不执行。表格、任务列表、代码高亮和 KaTeX 走 Tiptap 扩展。表格还没有单独的增删行列界面。
- [x] Notion 式交互的第一批：斜杠菜单、提及菜单、转换为标题、Escape 选块后 Backspace 删除、`# ` 变标题、跨段文字拖选、拖动手把、纯文本粘贴。组字中的 Enter 不触发菜单。
- [x] UI 外观先按草图里的保守一版落到 React：灰底、白页、细边。三份草图仍在 `phereclus-editor/sketches/`。若要改成紧凑或写作一版，可以再换。
- [ ] 结论迁入 dogfood wiki。草稿见附录「wiki 草稿」。写入 `new-world` 之前需要单独批准。

## 五、待决问题

- 正文协作是否继续走 git，还是改走 CRDT 实时同步（见第一节第 8 条）。这一项决定落盘格式。
- 「harness」是指验证与开发闭环，还是 agent 的工作框架。本计划暂按前者理解。
- 目录名已定为 `phereclus-editor`，并且放在 phereclus 工作区里。
- 仓库可见性与 `AGENTS.md` frontmatter 的不一致，应改哪一边。

## 附录、引擎对比结果

样本是 `phereclus-editor/fixtures/md/` 里的自写文件。identity、structure、local-edit 都走保真层（`phereclus-editor/src/fidelity/bind.ts`）：未改动的顶层块输出原来的字节。native identity 是引擎自己的序列化器，不经保真层。

| 适配器 | Identity | Structure | Local edit | Native identity | 5000 行 load+serialize |
| --- | --- | --- | --- | --- | --- |
| identity | 40/40 | 40/40 | 40/40 |  |  |
| remark-naive | 20/40 | 40/40 | 33/40 |  | 约 140 ms |
| tiptap | 39/40 | 39/40 | 38/40 | 1/40 | happy-dom 下约 27 s；同一配置在无 DOM 的 Node 里约 215 ms |
| milkdown | 39/40 | 39/40 | 38/40 | 21/40 | happy-dom 下约 300 ms |

两边共同失败的样本是 `link-reference.md`（引用式链接的定义被丢掉，块数对不上）和 `indented-code.md` 的 local-edit（改过的缩进代码被重新序列化成围栏，行数变了）。remark 的默认序列化会改写下划线强调、Setext 标题和 `+` 列表；星号列表保持不变，因为 remark 的默认列表记号就是 `*`。

工作引擎选 Tiptap。保真分数与 Milkdown 相同，而后面的块组件和斜杠菜单是 React 节点，Tiptap 的 React node view 直接能接。Milkdown 自带序列化器更接近原文，保真层把这个差距补上了，所以它不构成继续用 Milkdown 的理由。happy-dom 里 25 秒是视图环境的开销，不是解析器本身。Milkdown 已从 demo 删除。`#/compare` 现在只放 Tiptap。

依赖：`@tiptap/react` 3.33.1 声明支持 React 19；`@milkdown/react` 7.23.0 的 peer 是 `react: *`。安装时没有 peer 冲突，没有使用 `legacy-peer-deps`。

手测还没有做。打开 `npm run dev` 后的 `#/compare`：中文输入法、从网页粘贴、撤销、列表缩进、打开 `table-aligned.md`。

## 附录、扩展语法

实现在 `phereclus-editor/src/syntax/index.ts`。序列化写回每个块保存的原文，所以往返是字节级的。

- 容器：`:::name{key=value key2="a b"}` 开头，至少同样数量的冒号结尾。嵌套容器用更长的冒号。
- 叶指令：`::name[label]{attrs}`。issue 的 label 放裸提及。
- 块锚点：段落、标题或列表项末行的 `^[A-Za-z0-9-]{1,32}`。解析器不给没有锚点的块补 id。
- 已知名称：`callout`、`toggle`、`issue`、`issue-query`。其他指令和未闭合的容器是 raw 块，原文照留。
- 提及仍是正文里的裸文本。语法模块不把它们改写成链接。

## 附录、wiki 草稿

以下是准备写入 dogfood 库的正文。状态应为 `todo`。尚未写入。

标题：编辑器重构：结构化文档，Markdown 落盘。

正文协作继续走 git。编辑器内存里用 ProseMirror 文档树，工作引擎是 Tiptap 3。落盘仍是 Markdown。未改动的块写回原来的字节，这一层在 `phereclus-editor/src/fidelity/`。扩展是容器指令、叶指令和行尾 `^blockId`。无法序列化成可读 Markdown 的能力先不做。

`phereclus-editor/` 是浏览器原型，不接 Electron。工作引擎是 Tiptap 3。替换 `app/src/components/markdown-editor/` 时，把 `phereclus-editor/src/fidelity/`、`phereclus-editor/src/blocks/`、`phereclus-editor/src/syntax/` 和 Tiptap 装配搬过去，CodeMirror 留作 Source 模式。

尚未完成：表格的增删行列界面；plot 的实际绘制；把这一页写入 dogfood 库。
