# 你好，我是 JAKE1266 👋

> 写**小而美**的零依赖命令行工具：Python 或 Node.js 标准库，不装任何第三方包，每个行为都有测试钉死，中文文档。

![Node](https://img.shields.io/badge/node-%E2%89%A518-brightgreen)
![Python](https://img.shields.io/badge/python-3.9--3.13-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Dependencies](https://img.shields.io/badge/third--party%20deps-0-brightgreen)

我维护一套**自洽的工具项目集**：零依赖、有测试、中文文档。
过去一年积累了 80+ 个单命令仓库，最近把它们归并成了 [devkit](https://github.com/JAKE1266/devkit) 和 [pykit](https://github.com/JAKE1266/pykit) 两个套件。
全部项目的在线索引：[jake1266.github.io/portfolio-site](https://jake1266.github.io/portfolio-site/) —— 可按主题筛选、搜索，数字直接从 GitHub 实测生成。

如果只挑一个看，先看 `devkit`。

## 🗺️ 在线索引

[![portfolio-site](https://jake1266.github.io/portfolio-site/assets/og-card.png)](https://jake1266.github.io/portfolio-site/)

> 按主题筛选、搜索全部 86 个仓库 —— 数字直接从 GitHub 实测生成。

## ⭐ 先看这几个

### [devkit](https://github.com/JAKE1266/devkit) — 一个入口，9 个工具

把原本分散的 conf-check / md-linkcheck / repo-audit / git-changelog / log-sift /
csv-lens / text-norm / diff-lab 收进一个命令：

```bash
devkit config check config.yaml app.toml   # 多格式配置检查
devkit links .                              # Markdown 死链/锚点检查
devkit audit .                              # 发布前仓库体检
devkit changelog . --tag                    # 变更日志生成
devkit norm README.md                       # 编码/换行规范化
devkit diff a.txt b.txt                     # 文本/JSON 差异
devkit log app.log --level ERROR            # 日志过滤
devkit csv data.csv                         # CSV 分析
```

→ [README](https://github.com/JAKE1266/devkit#readme)

### [pykit](https://github.com/JAKE1266/pykit) — Python 工具箱，18 个子命令

Python 标准库实现，零依赖：

```bash
pykit codec b64 encode "hello"       # aGVsbG8=
pykit unitconv 100 cm m              # 100 cm = 1 m
pykit datecalc add 2026-01-01 7d     # 日期加减
pykit hexview data.bin               # 十六进制查看
pykit wordwrap -c 40 article.txt     # 按显示宽度换行(中文 2 列)
pykit passgen -c 1                   # 密码生成 + 熵估算
pykit namecase -s snake HelloWorld   # hello_world
```

→ [README](https://github.com/JAKE1266/pykit#readme)

### [conf-check](https://github.com/JAKE1266/conf-check) — 一个命令，检查所有格式的配置

YAML、TOML、JSON、JSONC、`.env`、INI 全部读进同一个值模型。

```bash
conf-check check config.yaml app.toml settings.json   # 语法 + 结构
conf-check get config.yaml server.tls.certs[1]        # 按路径取值
conf-check diff base.yaml prod.toml                   # 跨格式语义 diff
conf-check lint .env                                  # 明文密钥、字符串数字
```

最常用的是跨格式 diff：TOML 的 `[server.tls]` 和 YAML 的嵌套 `server: {tls:}` 能正确配对，不用先把格式转来转去。

→ [README](https://github.com/JAKE1266/conf-check#readme) · 97 项测试

### [md-linkcheck](https://github.com/JAKE1266/md-linkcheck) — 找出你自己 Markdown 里的死链

`link-checkr` 爬网站；这个检查仓库里的文件：

- 文件改名后留下的 `./old-name.md`
- 标题改了之后失效的 `#section`（GitHub slug 规则，含重复标题 `-1`/`-2`）
- `[text][ref]` 的引用定义被删了
- 目录链接指向的文件夹没有 `README.md`

代码块和行内代码里的链接会被掩码跳过——示例里的 URL 是文档，不是死链。

→ [README](https://github.com/JAKE1266/md-linkcheck#readme) · 48 项测试

### [repo-audit](https://github.com/JAKE1266/repo-audit) — 发布前仓库体检

`git push` 之前，检查你真正要发布的东西：

```bash
repo-audit .
```

只读**已跟踪文件**（`git ls-files`），查的就是这次 push 的内容。覆盖：缺 README/LICENSE、跟踪了 `.env`/密钥/`node_modules`、大文件、`package.json` 路径写错、JSON 损坏、明文密钥。`test/` 里的假密钥默认忽略。

→ [README](https://github.com/JAKE1266/repo-audit#readme) · 41 项测试

### [agnes-video-studio](https://github.com/JAKE1266/agnes-video-studio) — 本地 AI 视频工作台

我做过最大的东西：双站多 Key、分镜工作流、音乐 MV、配乐合成、字幕烧录，带 429 流控熔断和断点续传的本地 Web UI。

→ [README](https://github.com/JAKE1266/agnes-video-studio#readme) · 230 项测试

## 🧰 其余工具（按主题）

80+ 个仓库都是同一个思路，单命令、零依赖、有测试。常用的几个：

| 领域 | 工具 |
|---|---|
| 文本处理 | [text-norm](https://github.com/JAKE1266/text-norm) 编码/换行规范化 · [codec](https://github.com/JAKE1266/codec) 编解码 · [wordwrap](https://github.com/JAKE1266/wordwrap) 显示宽度换行 · [hexview](https://github.com/JAKE1266/hexview) 十六进制 |
| 数据 | [csv-lens](https://github.com/JAKE1266/csv-lens) · [csvq](https://github.com/JAKE1266/csvq) · [jsonfmt](https://github.com/JAKE1266/jsonfmt) · [json-query](https://github.com/JAKE1266/json-query) |
| 文档 | [mdown](https://github.com/JAKE1266/mdown) MD→HTML · [mdwiki](https://github.com/JAKE1266/mdwiki) · [msite](https://github.com/JAKE1266/msite) 静态文档站 |
| Git/发布 | [git-changelog](https://github.com/JAKE1266/git-changelog) 变更日志 · [gitdash](https://github.com/JAKE1266/gitdash) · [gitignore-gen](https://github.com/JAKE1266/gitignore-gen) |
| Python | [py-toolbox](https://github.com/JAKE1266/py-toolbox) 库/CLI/网页/GUI 四用 · [cjktable](https://github.com/JAKE1266/cjktable) CJK 对齐 |

全部仓库：[github.com/JAKE1266?tab=repositories](https://github.com/JAKE1266?tab=repositories)

## 🧭 设计约定

- **零第三方依赖**：Node ≥ 18 或 Python ≥ 3.9 标准库
- **测试即文档**：每个仓库都有 `npm test` / `unittest`，CI 矩阵覆盖 Linux / Windows / macOS
- **中文优先**：README 与报错是中文，代码与提交信息是英文
- **小到能一口气读完**：一个工具超过几百行就拆分或重新想

## 📮 联系

- Issue / PR 欢迎，中文交流
- 想要什么小工具？开个 Issue 说说
- 在线项目索引：[jake1266.github.io/portfolio-site](https://jake1266.github.io/portfolio-site/)
