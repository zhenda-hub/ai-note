# AGENTS.md

本站是公开的技术笔记（MkDocs + Material），`mkdocs build` 后发布到 GitHub Pages。
读者是**全网所有人**，不假定任何人的硬件、系统、环境和个人经历。

## 写作规则

### 禁止第二人称与私有语境

- 不写「你这张卡」「你的机器」「本机」「我们」「本人」这类表述。
- 不假定读者就是作者当前的环境。具体配置只能作为**案例**出现，写法是「以 X 为例」。
- 用第三人称或客观陈述：把「你这张卡是 448 GB/s」改成「RTX 5060 Ti 16GB 是 448 GB/s」。

| 不要写 | 应该写 |
| --- | --- |
| 你这张卡带宽 448 GB/s | RTX 5060 Ti 16GB 的带宽是 448 GB/s |
| 本机 16 GB 装得下 | 16 GB 显存可以运行 |
| 我们实测 67 t/s | 实测 67 t/s（注明硬件与模型） |

涉及具体数字时，一并给出**硬件 + 模型 + 量化**，否则数字对其他读者没有意义。

### 标题层级

页面主标题用 `##`，小节 `###`，再下一级 `####`。不用 `#`，因为 `nav` 已经提供了页面标题。

### 不用 ASCII 字符画

`mkdocs.yml` 全局开启了 `pymdownx.highlight` 的 `linenums` 和 `auto_title`，代码块会自动带行号和「Text Only」标题栏。而等宽字体里一个汉字占两格，手画的中文对齐图必然错位。

- 对照关系、参数、优缺点 → **Markdown 表格**
- 公式、结论 → **引用块** `>`
- 需要强调的风险点 → **admonition** `!!! warning`

代码块里只放真正的代码或命令。

### 语言

中文，简洁直接。先给结论，再给依据。

## 项目结构

```
docs/            文章源文件（Markdown）
  dl/llm/        大模型相关：原理、优化、部署、应用
mkdocs.yml       导航与主题配置，新增页面要在这里登记 nav
```

## 常用命令

```bash
uv sync                    # 安装依赖
uv run mkdocs serve        # 本地预览，默认 http://127.0.0.1:8000
uv run mkdocs build        # 构建到 site/，改完先跑一次确认不报错
```

## 已知坑

### 热重载静默失效：`click` 必须 ≥ 8.4

`mkdocs serve` 启动后不报错，但改文件不重建、页面永远是首次构建的版本。日志里没有这一行：

```text
INFO - Watching paths for changes: 'docs', 'mkdocs.yml'
```

**原因**：`mkdocs/__main__.py` 把同一个参数名定义两次：

```python
@click.option('--no-livereload', 'livereload', flag_value=False, ...)
@click.option('--livereload', 'livereload', flag_value=True, default=True, hidden=True)
```

Click 8.3.x 改了成对 flag 的默认值仲裁规则，`--no-livereload` 的 `flag_value=False` 覆盖掉 `default=True`，于是 livereload 默认关闭。

**修复**：Click 8.4.0 已修正（[pallets/click#3404](https://github.com/pallets/click/pull/3404)），本项目在 `pyproject.toml` 里钉了 `click>=8.4`。若某天又出现同样症状，先查版本：

```bash
uv run python -c "import importlib.metadata as m; print(m.version('click'))"
```

兜底手段是启动时显式加 `--livereload`。

mkdocs 侧不会修：最新发布仍为 1.6.1，相关 PR 未合并，因为根因在 Click。
