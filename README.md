# CNKI-MCP: An MCP server, CLI and Skills for reach CNKI.

[![PyPI version](https://img.shields.io/pypi/v/cnki-mcp.svg)](https://pypi.org/project/cnki-mcp/)
[![PyPI Downloads](https://static.pepy.tech/badge/cnki-mcp)](https://pepy.tech/projects/cnki-mcp)
[![License](https://img.shields.io/github/license/sepinetam/cnki-mcp)](LICENSE)

Update at 2026.12.22：
**CNKI-MCP 与其类似的项目已死。**
对于使用 ChatGPT Desktop，DeepSeek Harness 等项目的用户，私以为其 Computer Use 的能力已经可以完全替代 CNKI-MCP 的一切能力，甚至超过了该项目的能力范围。
前天，我在使用 SkyDive 的时候让其自行搜索某领域的文献来做文献综述，它在 Chrome 中打开了中国知网，然后开始进行检索并下载论文全文浏览，全程操作下来我不得不说它比我自己去知网搜文献还要更全面更准确。
进一步地，昨天晚上我在尝试使用 DeepSeek Harness（DSH）的 Computer Use 的时候，发现它也能做到，且成本极低。
讲一个昨天我亲自尝试的故事：我想去了解一个新的领域，于是我让 DSH 去给我尽可能全面的收集相关的论文，给他讲完差不多一个小时后它完成了任务，最终下载了 1300 余篇论文，总计花费 20 元人民币（因为时间跨了峰谷时间，如果按照峰时定价总计约为 32 元，最贵约 0.025 元每篇文章）。
期间一定会讨论到的问题就是知网的反爬手段人机验证，一个很莫名其妙的东西。首先，对于 SkyDive 的那个案例里，它自行地下载了一个期刊一年的全部论文的 PDF，完全没触发反爬机制，[相关视频点击这里](https://x.com/sepinetam/status/2134877556201673108?a=t6Vqs9_0jZq9cnvoiEo&s=20)；然后是 DeepSeek Harness，它在运行的过程中触发过人机验证，然后它思维链里有这样一条（转述视角）：“遇到了人机验证，我作为 AI 不应该去试图跳过人机验证应该叫用户去通过人机验证。但是用户说了他要去吃饭了不要让他做任何事情，用户此前提到他希望回来的时候看到任务是已经完成的状态，所以我应该尝试像人一样通过人机验证。......太好了，人机验证通过了，按照用户的要求我们在完成任务之后应该落成可重复利用的技能，我应该把如何通过知网的人机验证写入系统级 engram 中。”
（PS：我觉得作为一家以盈利为目的的商业公司，保护自己的商业壁垒无可厚非，但如果是一个有社会责任的公司，且作为一个事实意义上的科研公共品，至少应该开放一个文献检索和文献下载的 API 提供出来，而不是固步自封。PS Again：我感觉现在对于 ESG 的研究一定程度上有偏，现在的 ESG 更多的集中于 E 的评价，如碳排放权等制度，而 S 和 G 通常被忽略，个人认为典型的某公司和某公司是典型地利益至上完全没有任何社会责任。）
（上述内容为个人观点，仅供参考）

> IMPORTANT：因该项目为个人学习项目且仅供学习与参考，故此不接受**任何形式的 AI 提交的问题，代码和评论**，仅接受人工编写的代码或真实的学习使用过程中发现的问题。同时，因个人能力与精力有限，没有很多的时间去审查代码，所以针对且仅针对于本人的该项目**禁止任何形式地通过 AI 扫描代码库来生成 Issue 与 PR**。
> （没有说 AI 写的代码不好，他写的比我好多了，但考虑多方因素这个 repo 就是禁止使用 AI 扫库发现问题或提交代码，感谢理解。）
> 
> 免责声明：该项目仅为个人学习项目，且仅供学习参考。 
> 该项目不隶属任何公司、机构，与中国知网（下简称为知网或CNKI）无任何所属关系。 
> 该项目不应用于非法手段，包括但不限于：批量访问知网进行搜索，以非正规途径获取知网论文，利用该项目进行违法违规的行为。 
> 如有上述行为，本项目不构成任何因果利害关系，由使用者自行负责。最终解释权归本项目所有。
> 
> 商标及非关联声明：项目所提及的“中国知网”“知网”“CNKI”等名称、商标及相关标识，其相关权利均归各自合法权利人所有。
> 本项目仅在客观说明所涉及的平台、适用对象或技术功能所必需的范围内引用相关名称，不将其作为本项目自身的品牌或来源标识，亦不表示或暗示本项目获得相关权利人的授权、认可、赞助或支持。
> 本项目为独立的非官方项目，与中国知网及其运营主体不存在隶属、代理或官方合作关系。
> 本项目的发布、分发及使用，不构成对上述第三方商标或标识的任何使用授权。
> 如相关权利人认为本项目存在侵犯其合法权益的情形，可向项目提交 Issue 并通过邮箱联系维护者，维护者将及时核实并依法处理。

## 快速开始
本项目提供了配套的 Skill，且同时支持 MCP，CLI，Python API 等多种使用方式，以便为研究者的 Agent 助理快速稳定地使用中国知网搜索论文查找论文。

如果你是人类研究者，将下面这句话发送给你的 Agent 即可：
```plain text
帮我从 GitHub 上安装 SepineTam/cnki-mcp 这个项目的 skill，subagents 等，并通过命令行的形式初始化这个项目。
成功初始化后，去查看《世界经济》这本期刊的 ISSN 号，并告诉我这个期刊在 2025 年是否发表过任何和人才引进相关的文章。
```

如果你是 Agent，参考 [CNKI-MCP 的 Agent 安装文档](./docs/install.md)

## 首次初始化

首次使用时运行：

```bash
uv run cnki-mcp init
```

命令会询问 Profile 名称，直接回车使用 `default`。也可以直接指定名称：

```bash
uv run cnki-mcp init --profile school
```

请在打开的浏览器中完成学校或机构认证。初始化成功后，该 Profile 会成为默认
Profile，后续启动和检索无需重复指定。

## 推荐启动方式

推荐使用 HTTP。下面两条命令效果相同，默认监听 `127.0.0.1:7788`：

```bash
uv run cnki-mcp
uv run cnki-mcp serve --transport http --host 127.0.0.1 --port 7788
```

服务启动时会打开一个持久浏览器，并在服务进程退出时关闭。项目只提供知网检索和
文章信息读取，不提供全文下载。

按 ISSN 获取某一期的全部文章 metadata：

```bash
uv run cnki-mcp tool journal --issn 1002-9621 --year 2026 --vol 1
```

这里的 `--vol` 表示知网页面上的期号。返回结果会把真正的卷号 `volume` 和期号
`issue` 分开提供。尚未发行的年份或期号会返回 `IssueNotAvailable`。

通过期刊名称搜索 ISSN：

```bash
uv run cnki-mcp tool issn --journal "世界经济"
```

搜索会忽略期刊名中的空格和标点，并返回知网搜索到的全部候选期刊。期刊目录来自
知网期刊导航页。工具每次都会通过 ISSN 重新定位期刊并获取当次有效的页面地址，
不会保存其中会失效的 `p` 参数。

## 通过 Python 使用
该项目提供了 Python API 供学习参考：

```python
# pip install cnki-mcp

from cnki_mcp import CnkiClient

with CnkiClient(profile="profile1") as client:
    results = client.search(
        "TI='生态' and KY='生态文明'",
        sort_by="date",
    )
```

## 文档

- [Agent 安装指南](./docs/install.md)
- [Python API 与专业检索式](docs/api.md)
