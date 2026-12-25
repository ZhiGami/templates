# 智笺模板规则 v1

本目录为目录版本 `4bdbb11e7be8584a04d1b8b5449fae6ebd8fbf05` 提供统一的格式数据。保留上游模板、原始附件、许可和下载路径。既有软件可以继续使用原 ZIP。本分支用于验证，不改变发布版本。

## 数据入口

- [profiles.json](profiles.json) 提供 1,514 条身份记录。schema 为 1，revision 对应 releases 的 ZIP 提交。id、version、hash 和 purpose 标明编号、版本、ZIP 的 SHA-256 和用途。只匹配编号及哈希完全相同的记录。版本或资源变动时重测，不能挪用旧版固定页。
- [defaults.json](defaults.json) 保存六类基础方案。按用途读取 [毕业论文](thesis.json)、[期刊论文](journal.json)、[会议论文](conference.json) 或 [其他](other.json)，以 id 连接身份记录。会议和期刊可以使用同一基础方案，搜索用途保持独立。
- 按 base 取默认设计，递归覆盖 design 得到 Word 设计，再以 latex 覆盖得到 LaTeX 设计。对象按键合并，数组、标量和 null 整体替换。未写的键沿用默认值。数值未变化的设置也可以由原包直接声明。纸张、四边距、栏距和页眉页脚距离用毫米，字号、段距、缩进和固定行距用磅。倍数行距另标 multiple。
- slots 和 params 保留源栏目次序和字段名。starter 记录可映射的学校、语言、目录、引文、封面字段和起稿选项。citationStyle 指向本地样式。校徽、签名页、声明和授权文字等素材仍查原包，不能将某校的附件移作另一校标识。
- cover.mode 保留 reviewed、measured、editable、none 四类。reviewed 使用原有的学位和送审版式。measured 按独立前置页、文后固定页分开截取，默认页数为 front 和 end。withEnglish 表示填写英文题名时的前置页数。editable 保持可编辑，none 用于非学位模板。
- profiles 的 cover.rest 是常量短稿扣除固定页及两页续页后的页数，仅供识别字段溢出。cover.withEnglish 同时记录英文题名分支的 front 和 rest。anchor 给出未填及填写英文题名时用于复查边界的字段，缺省为主标题。contentsFirst 指明目录排在摘要前，romanStart 指定已有罗马页码后可编辑部分的接续起点。文后可提取独立表单和已确认的图形封底，试排页码须先分离。trailingReview 表示仍需检查原包末尾的栏目。
- starter.opening 的 inline 表示题名、作者与摘要同页，contents 表示目录先行，abstract 表示摘要先行。按 slots 原顺序查 [栏目词表](sections.json)，scope 为 blind 时对应匿名栏目，unspecified 不推断适用版本，review 需查原包。栏目名称不授予隐去作者或代填声明的权限。
- profiles 的 header 和 footer 是测量得到的位置与内容，roman 为前置页码候选。starter.running 的 odd、even 对应正文奇偶页。{title}、{chapter}、{number}、{cnNumber}、{page} 依次表示题名、章名、阿拉伯章号、中文章号、页码。章号按正文一级标题更新。evenFooter 指定偶数页页码对齐方式。分段页眉和镜像页码限 Word。旧客户端不应套用不认识的字段，仍可使用原包。
- headerImages 对应当前 ZIP 的 PNG 或 JPEG。file 是包内路径，x、y 是距页面左上角的点数，w、h 为宽高。只允许经过本地核对的资源。starter.mixedHeader 开启图文共存，headSides 为奇偶页文字对齐位置。profiles.line 是横线粗细的候选值，blankHead、blankFoot 指探测中未见重复文字，仍应保留装饰线和明确的静态设置。
- starter.folioRule.pattern 含一个 {page}，可用 {last} 引用最后一段可编辑内容所在的页码。全文件物理页数另用 {pages}。continuous 表示正文接续前置页的阿拉伯数字。页眉带 {page} 时，除指定章首页的规则外，不重复输出页脚页码。
- starter.referenceSection 指定 Word 结构化文献的另页标题。cover.backArt 表示识别到封底图。cover.numberedEnd 表示从附页开头接续编页的张数，在 profiles.cover.numberedEnd 下另存 count 和探针数值 first，仅用于定位并移除原图中的试排页码。sensitiveEnd 是需要复核个人资料、签字与授权的附页下标，从 0 开始，不构成匿名安全保证。
- frame 保存三组相邻页实测一致的正文纸张和页边距，单位毫米。mirror 为真时，margins 的左右值指奇数页，偶数页交换。starter.mirrorMargins 与 evenFooter 各自控制内外边距和页码位置。更改条件后须重新确认，未验证的动态设置仍提示核对。
- starter.running 中的 {author}、{department} 由项目可见封面填写，目录不含作者和学号。intro 的 odd、even 指定绪论或引言例外。omitFirst 隐藏章首页页眉。firstMode 为 footer 时章首页在页脚印号，续页改在页眉。zero 表示正文首页页码从零起，首面省去页眉。
- starter.trailingAbstract 为 english 或 both 时，英文或中英文摘要位于正文后，resultsSection 提供可填写的成果栏目。cover.restart 让固定附页从 1 计数，cover.recto 让各表单从奇数页开始。backLabel 是已验证的固定封底文字。profiles 的 numberedEnd 保留原始测量依据。
- inactiveGraphics 列出当前固定条件下未启用且原包未附带的图片。它们没有被补入 ZIP。重新启用对应条件时要检查资源，未知条件和实际引用缺图不得免检。
- review 列出未确认的页带、动态栏目和缺图等情况。profiles 是识别依据，实际设置以分类文件中的 starter、cover、design 和 review 为准。ZIP 和目录均不授予执行权限。

## 更新

使用同一组本机可信 ZIP。以 probe-oni-pages.py 分别生成 base、--alternate 和 --chapters 三组实排，覆盖字段替换、有无英文题名、真实跨章与每章连续三页。用 list-oni-frames.mjs 筛选动态设置，再对该清单执行三组 --geometry --only 探测，依次生成 frame-base、frame-alt、frame-chapters 的 JSONL。通过 build-oni-profiles.mjs 生成本地索引，核对后使用 verify-oni-catalog.mjs 和 export-oni-overlay.mjs 生成并验证全部分类。按 ID 与 SHA-256 绑定，原包更新后重新测量。不要提交用户文件、测试稿或截图。
