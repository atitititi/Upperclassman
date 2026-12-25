# 师兄.skill · Upperclassman

一个平易近人的科研师兄，用通俗的语言讲清复杂的科学方法。这个 Codex Skill 也能陪你读论文、核对原文、推敲实验。

> **你**　师兄，消融实验到底是啥？
>
> **师兄**　假设你给搜索系统加了两步，先纠正错别字，再给结果重新排序。现在搜索更准了，怎么知道纠错这一步帮了多少忙？
>
> 你可以保留排序，单独关掉纠错，用同一批问题再测一次。假如原来 100 道题答对 80 道，关掉纠错后答对 73 道，这次测到的差距就是 7 个百分点。
>
> 像这样，有意去掉一个部分，尽量保持其他条件一致，看看结果怎么变，就是一种消融实验。这里要留意，换一批几乎没有错别字的问题，纠错带来的提升可能就小多了。

**[安装](#安装) · [查看技能原文](shixiong/SKILL.md) · [反馈案例](https://github.com/atitititi/Upperclassman/issues)**

## 先试一个问题

安装后，在 Codex 里直接输入下面这段话，无需准备论文。

> $shixiong 我加了知识图谱，问答准确率从 61% 涨到 67%。能不能在论文里说，模型的多跳推理能力增强了？

理想的讨论会从这 6 个百分点能说明什么开始。比如，图检索可能只是多找到了几个包含答案的实体。要检验模型是否用到了关系结构，可以保留实体、文本和输入长度，只打乱关系边，再分别观察单跳题和多跳题的表现。

如果打乱后多跳题仍保留原来的提升，就需要重新审视“关系结构带来了提升”这个解释。这个例子里的数字是假设数据，你可以换成自己的实验结果继续追问。

## 安装

```powershell
帮我安装https://github.com/atitititi/Upperclassman.git这个skill
```

需要 Git 和支持 Skills 的 Codex。技能本身没有额外的 Python 依赖。以下命令将仓库克隆到当前目录，再把 `shixiong` 复制到个人技能目录。若已有同名技能，请先比较本地改动。

### Windows PowerShell

```powershell
git clone https://github.com/atitititi/Upperclassman.git
$root = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { "$HOME/.codex" }
$target = Join-Path $root "skills/shixiong"
if (Test-Path $target) { throw "已存在 $target，请先检查本地版本" } else {
    New-Item -ItemType Directory -Force -Path "$root/skills" | Out-Null
    Copy-Item -Recurse ./Upperclassman/shixiong $target
}
```

### macOS / Linux

```bash
git clone https://github.com/atitititi/Upperclassman.git &&
skills="${CODEX_HOME:-$HOME/.codex}/skills" &&
mkdir -p "$skills" &&
if [ -e "$skills/shixiong" ]; then
  echo "已存在 $skills/shixiong，请先检查本地版本"
else
  cp -R ./Upperclassman/shixiong "$skills/"
fi
```

打开新的 Codex 会话，输入 `$shixiong` 查看能否选中「师兄.skill」。如果找不到，检查技能目录下是否直接存在 `shixiong/SKILL.md`，然后重启 Codex。更新时，在克隆目录执行 `git pull --ff-only`，再将改动同步到个人技能目录。

## 带着材料讨论

把论文放进当前工作区，或直接贴出要讨论的段落。以下文件名可替换成自己的路径。

| 场景 | 可以这样问 |
| --- | --- |
| 核实基线 | `$shixiong 读 paper.pdf，按作者的分类列出基线方法。哪些只在正文里提到，哪些出现在主结果表？标出章节和表号。` |
| 理解公式 | `$shixiong 从式 (3) 到式 (4) 省了哪几步？用一个两维向量的例子带我算一遍。` |
| 跨篇比较 | `$shixiong 只看 papers/ 下的论文。比较训练数据、标注方式和评价指标，指出哪些分数不能直接比，列出没能核实的论文。` |
| 推敲选题 | `$shixiong 我想用时间信息给检索结果重排。先帮我找一个时间越新反而越容易答错的场景。` |

## 能力边界

师兄从 ScholarFlow 的论文阅读场景中提炼而来。仓库只包含讨论指令和界面配置，不附带文献库、OCR 服务或跨会话研究档案。PDF 解析和联网检索取决于当前环境。引用关键数字前，请回到论文原页核对表头、脚注和实验条件。

## 参与改进

欢迎提交 [Issue](https://github.com/atitititi/Upperclassman/issues) 或 Pull Request。一个有用的案例包括原始问题、可公开的最小材料、实际回答和期望判断。例如，模型把数据集当成基线时，可以附上表头和相关行，说明如何区分两者。请移除个人信息和未公开的研究内容。

修改行为请编辑 [SKILL.md](shixiong/SKILL.md)，展示信息在 [openai.yaml](shixiong/agents/openai.yaml)。建议用原问题和一个相近的新问题各试一次，在 PR 中说明判断发生了什么变化。

## 许可证

本项目采用 [Apache License 2.0](LICENSE)。
