# 你好,我是 JAKE1266 👋

> 用 Python 写**小而美**的命令行工具:零第三方依赖、纯函数核心、每个行为都有测试钉死、中文文档。

![Python](https://img.shields.io/badge/python-3.9--3.13-blue)
![Tests](https://img.shields.io/badge/tests-1139%20passing-success)
![Repos](https://img.shields.io/badge/repos-44-informational)
![License](https://img.shields.io/badge/license-MIT-green)
![Dependencies](https://img.shields.io/badge/third--party%20deps-0-brightgreen)

我维护一个**自洽的工具项目集**:44 个独立仓库,共享一套设计约定,
其中一批以两个基础微库(cjktable / mdown)为内核,以私有内嵌副本随包发布。1139 个单元测试全绿。

## 📌 项目集一览

| 项目 | 一句话 | 亮点 | 测试 |
|------|--------|------|:----:|
| [**PyToolBox**](https://github.com/JAKE1266/py-toolbox) | 多功能工具箱 | 同一核心,四种形态:库 / CLI / 网页 / 桌面 GUI | 39 |
| [**CashBook**](https://github.com/JAKE1266/cashbook) | 命令行记账本 | Decimal 精确金额、月度报表 + 分类条形图、预算预警 | 21 |
| [**gitdash**](https://github.com/JAKE1266/gitdash) | Git 终端仪表盘 | 提交热力图 / 贡献者 / 语言构成 / 编码作息 | 23 |
| [**DevBox**](https://github.com/JAKE1266/devbox) | 前端开发工具箱 | 纯 ES Modules 单页应用,7 个工具零构建零依赖 | 35 |
| [**csvq**](https://github.com/JAKE1266/csvq) | SQL 查 CSV | 内存 SQLite + 类型自动推断 + 终端表格/条形图 | 31 |
| [**cjktable**](https://github.com/JAKE1266/cjktable) | CJK 排版微库 | 中文在等宽终端真正对齐(组合字符/emoji 边界全覆盖) | 54 |
| [**duviz**](https://github.com/JAKE1266/duviz) | 磁盘占用可视化 | 树状占比 + Top 大文件 + 排除规则 | 21 |
| [**httpoke**](https://github.com/JAKE1266/httpoke) | HTTP 调试 | 计时三段分解(建连/首字节/总耗时)、重定向链 | 27 |
| [**mdown**](https://github.com/JAKE1266/mdown) | Markdown → HTML | 自研两层解析器,转义先于一切解析(XSS 安全) | 59 |
| [**msite**](https://github.com/JAKE1266/msite) | 静态文档站 | 一条命令把 md 目录变成带导航的站点(内嵌 mdown) | 23 |
| [**crony**](https://github.com/JAKE1266/crony) | cron 表达式解析 | Vixie「日×星期取或」语义、人话解释、矛盾表达式报错 | 36 |
| [**pomo**](https://github.com/JAKE1266/pomo) | 番茄钟 | 终端倒计时 + 标签统计,Ctrl+C 中断也按实际时长入账 | 20 |
| [**termplot**](https://github.com/JAKE1266/termplot) | 终端数据图表 | 管道进、折线/柱状/散点出,密集数据列折叠不失真 | 29 |
| [**filewatch**](https://github.com/JAKE1266/filewatch) | 目录变更监控 | 快照 diff:新增/修改/删除/重命名,轮询模式 | 16 |
| [**packpeek**](https://github.com/JAKE1266/packpeek) | 压缩包检查与安全解压 | 防 Zip-Slip:路径逃逸 / 盘符 / 链接条目全拒绝 | 32 |
| [**statline**](https://github.com/JAKE1266/statline) | 统计摘要 | min/max/均值/中位数/标准差/百分位 + 文本直方图 | 23 |
| [**difftool**](https://github.com/JAKE1266/difftool) | 文本差异 | unified / 并排 / 词级三种模式,相似度与统计 | 23 |
| [**wordfreq**](https://github.com/JAKE1266/wordfreq) | 词频统计 | 中英混排:英文按词、中文单字+双字组合 | 35 |
| [**envcheck**](https://github.com/JAKE1266/envcheck) | .env 校验 | 重复键 / 命名规范 / 必填键 / 环境比对 | 29 |
| [**ipcalc**](https://github.com/JAKE1266/ipcalc) | 子网计算器 | IPv4/IPv6 双栈,切分与包含判断 | 22 |
| [**dirsinc**](https://github.com/JAKE1266/dirsinc) | 目录增量同步 | 快照对比、只复制变化、--delete/--dry-run | 20 |
| [**quickjournal**](https://github.com/JAKE1266/quickjournal) | 速记日志 | JSON Lines 追加存储,今日/检索/统计 | 25 |
| [**hexview**](https://github.com/JAKE1266/hexview) | 十六进制查看器 | xxd 风格三列转储,文件/管道、范围读取 | 17 |
| [**quicktodo**](https://github.com/JAKE1266/quicktodo) | 待办清单 | 优先级排序、完成可撤销、JSON 原子存储 | 20 |
| [**mdtoc**](https://github.com/JAKE1266/mdtoc) | Markdown 目录生成器 | GitHub 风格锚点、围栏代码块感知 | 25 |
| [**csv2md**](https://github.com/JAKE1266/csv2md) | CSV→Markdown 表格 | 分隔符嗅探、竖线安全转义、列对齐可调 | 20 |
| [**namecase**](https://github.com/JAKE1266/namecase) | 命名风格转换 | snake/camel/Pascal/kebab/UPPER 五种互转,缩写词智能切分 | 29 |
| [**stopwatch**](https://github.com/JAKE1266/stopwatch) | 正计时秒表 | 单行刷新、Ctrl+C 按实际时长入账、标签统计 | 13 |
| [**wordwrap**](https://github.com/JAKE1266/wordwrap) | 按显示宽度换行 | 中文 2 列计、组合字符不拆、超宽硬切(内嵌 cjktable 内核) | 10 |
| [**checksum**](https://github.com/JAKE1266/checksum) | 批量校验和 | sha256sum 兼容清单、篡改/缺失明确报告 | 20 |
| [**gitignore-gen**](https://github.com/JAKE1266/gitignore-gen) | .gitignore 模板生成器 | 28 种模板拼接去重、别名解析 | 16 |
| [**filefind**](https://github.com/JAKE1266/filefind) | 文件搜索 | 通配符/大小/修改时间过滤、递归或单层、JSON 输出 | 15 |
| [**filedupe**](https://github.com/JAKE1266/filedupe) | 重复文件查找 | 大小→采样→sha256 三段式、只读安全、可回收空间报告 | 19 |
| [**passgen**](https://github.com/JAKE1266/passgen) | 密码/口令生成 | SystemRandom、字符类保底、256 词表口令短语、熵估算 | 27 |
| [**logparse**](https://github.com/JAKE1266/logparse) | 访问日志分析 | combined 格式解析、状态码/IP/路径 Top-N、多维过滤 | 24 |
| [**batchrename**](https://github.com/JAKE1266/batchrename) | 批量重命名 | 默认 dry-run、撤销日志回滚、改名链依赖排序、交换环拒绝 | 36 |
| [**srttool**](https://github.com/JAKE1266/srttool) | SRT 字幕工具 | 时间平移、倍速缩放(帧率换算)、去 HTML 标签、默认预览 | 25 |
| [**unitconv**](https://github.com/JAKE1266/unitconv) | 单位换算 | 七类 40+ 单位、温度开尔文锚定、跨类拒绝、大小写宽容 | 20 |
| [**csvlint**](https://github.com/JAKE1266/csvlint) | CSV 数据校验 | 六项规则分级、列类型画像、缺失值统计、--strict 进 CI | 28 |
| [**datecalc**](https://github.com/JAKE1266/datecalc) | 日期计算 | 加减时长月末钳位、工作日统计、星期查询、相对词 | 26 |
| [**jsonfmt**](https://github.com/JAKE1266/jsonfmt) | JSON 格式化 | 行列定位报错、美化/压缩/排序、点路径取值、结构画像 | 29 |
| [**colortool**](https://github.com/JAKE1266/colortool) | 颜色换算与对比度 | hex/rgb/hsl 互转、WCAG 对比度分级、黑/白文字建议、明暗调整 | 24 |
| [**codec**](https://github.com/JAKE1266/codec) | 编解码工具 | base64/hex/url 编解码、宽容输入(缺 padding/分隔符)、格式自动检测 | 27 |
| [**emoji**](https://github.com/JAKE1266/emoji) | emoji 处理 | 国旗/ZWJ 序列按一个表情聚类、剥离/提取/计数/描述 | 26 |

## 🧭 设计约定

- **零第三方依赖**:全部只用标准库(`sqlite3`、`http.server`、`tkinter`、
  `secrets`、`hashlib`、`argparse`…)。被各仓库内嵌复用的部分
  (如 [cjktable](https://github.com/JAKE1266/cjktable)、[mdown](https://github.com/JAKE1266/mdown))
  也是纯标准库实现——供应链风险为 0
- **纯函数核心 + 薄壳界面**:逻辑与 CLI/Web/GUI 严格分层,核心层不碰任何界面库
- **测试即文档**:行为变化必须先改测试;测试全部免安装可跑
  (`unittest` / `node:test`,连测试框架都是零依赖)
- **CI 门禁**:每个 Python 仓库的 GitHub Actions 都真实构建 wheel,安装后跑冒烟与全部测试
  (Ubuntu / Windows / macOS × 多个 Python 版本)
- **中文友好**:文档、报错、表格对齐(全角字符按 2 列计算)均照顾中文用户
- **数据自主**:工具类项目不做网络上传,本地文件原子写入

## 🛠 技术栈

- **Python 3.9–3.13**:`http.client` / `http.server` / `sqlite3` / `tkinter` /
  `secrets` / `hashlib` / `decimal` / `difflib` / `argparse` / `unicodedata`
- **JavaScript(无框架)**:原生 ES Modules + `node:test` + WebCrypto
- **Git 全家桶**:`git log` 解析、快照对比、hook 约定

## 📈 项目集状态

```
项目仓库    44 个
单元测试    1139 个,全绿
外部依赖    0 个
最近迭代    补发 12 个未上线仓库:统一为真实 wheel CI,修复英文 Windows(cp1252)下中文输出崩溃与 srttool 在 Python 3.9 上的落盘失败
```

<!-- 统计徽章(推送后启用):
![GitHub stats](https://github-readme-stats.vercel.app/api?username=JAKE1266&show_icons=true&count_private=true)
-->

## 📮 联系

- Issue / PR:各仓库均有 Issues 页,欢迎中文交流
- 主题建议:想要什么小工具?开个 Issue 说说
