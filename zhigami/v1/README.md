# 智笺模板规则 v1

本目录为目录版本 `4bdbb11e7be8584a04d1b8b5449fae6ebd8fbf05` 提供统一的格式数据。保留上游模板、原始附件、许可和下载路径。既有软件可以继续使用原 ZIP。本分支用于验证，不改变发布版本。

## 数据入口

- [profiles.json](profiles.json) 提供 1,514 条身份记录。schema 为 1，revision 对应 releases 的 ZIP 提交。id、version、hash 和 purpose 标明编号、版本、ZIP 的 SHA-256 和用途。只匹配编号及哈希完全相同的记录。版本或资源变动时重测，不能挪用旧版固定页。
- [defaults.json](defaults.json) 保存六类基础方案。按用途读取 [毕业论文](thesis.json)、[期刊论文](journal.json)、[会议论文](conference.json) 或 [其他](other.json)，以 id 连接身份记录。会议和期刊可以使用同一基础方案，搜索用途保持独立。
- 按 base 取默认设计，递归覆盖 design 得到 Word 设计，再以 latex 覆盖得到 LaTeX 设计。对象按键合并，数组、标量和 null 整体替换。未写的键沿用默认值。数值未变化的设置也可以由原包直接声明。纸张、四边距、栏距和页眉页脚距离用毫米，字号、段距、缩进和固定行距用磅。倍数行距另标 multiple。
- slots 和 params 保留源栏目次序和字段名。starter 记录可映射的学校、语言、目录、引文、封面字段和起稿选项。citationStyle 指向本地样式。校徽、签名页、声明和授权文字等素材仍查原包，不能将某校的附件移作另一校标识。
- cover.mode 分为 reviewed、measured、editable、none。reviewed 优先使用经审查的特例和选项，front 是默认基数，英文题名和不同学位可改变实际页数。measured 表示两组不同题名的短稿实排结果一致，使用时仍核题名、页数与摘要边界。editable 使用可编辑工作稿。none 表示无学位封面。
- profiles 的可选 cover、header、footer、roman、running 记录测量候选。cover.front 为前置固定页数，rest 为短探针的其他页数，不能解释为实际论文总页数。页带为位置和文本。{title}、{chapter}、{page} 为受控字段。running 的 odd / even 分别作用于正文奇偶页，checkPrefix 提示核对章号。正文测量结果只补可确认的缺项，显式禁用和特例优先。实际设置以分类文件中的 starter、cover、design 和 review 为准。
- review 记录需复核的项目。复杂条件、图文页带、装饰线、院系自定栏目和文献标点均须核对原始要求。模板存在或能生成文件不代表逐页相同。原始 ZIP 和此目录均不授予脚本执行权限。

## 更新

更新时从受控目录核对 ZIP 哈希，分别用不同题名、作者、英文题名有无、章节和连续三页测量。仅在两组确认的情况下提取通用规则。不能可靠定位时保留工作稿和复核提示。使用智笺项目的 probe-oni-pages.py、build-oni-profiles.mjs、verify-oni-catalog.mjs 和 export-oni-overlay.mjs 重新生成并回读。不要手改派生数据，也不要提交作者要求原件、学生姓名、项目文件或个人截图。
