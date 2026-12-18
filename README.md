# Ye1 医学论文检查

[`0.4.3-dev`](skills/ye1-paper-review/SKILL.md) · [`CC BY-NC 4.0`](LICENSING.md) · [源码](#source) · [更新](#changelog) · [反馈](https://github.com/Nzjye1/ye1-paper-review/issues)

对照研究方案、统计汇总、图表和参考文献检查医学论文。重要问题逐条写明 **位置、依据、影响和修改建议**。可处理的 DOCX 默认另存带 Word 原生批注的副本，另附简明问题清单。

[**安装**](#install) · [批注与清单](#comments) · [检查脚本](#scripts) · [相关 Skill](#related)

## 从摘要核对到分析汇总

| 对照材料 | 重点检查 |
| --- | --- |
| 研究方案与方法 | 研究对象、分组、结局和分析是否与实际执行一致。区分预先计划、已经完成和仍缺证据的内容。 |
| 摘要与正文 | 各处报告的样本量、组别名称、主要结果、效应方向和结论是否相符。 |
| 结果与表图 | 逐项核对分母、人数、百分比、单位与图表标记。对照可用的分析汇总，识别分析人群不同造成的分母变化。 |
| 讨论与结论 | 判断解释是否超出设计和结果的支持范围，核对探索性发现、因果表述和研究限制。 |
| 论述与参考文献 | 先核对题录身份，再回查可读摘要或全文。检查研究人群、结果方向和所引论文能否支撑对应观点。 |
| 修改前后版本 | 对照改写前后的数字、否定关系、限定词和引文归属，标出可能改变研究含义的修改。 |

可只检查指定章节、单张表或某一类问题。只有论文正文时先做稿件内部核对，需要方案或原始汇总才能判断的内容单独列出。

<a name="comments"></a>

## 批注与问题清单

**确定的问题** 给出冲突位置、可核实的依据和具体改法。涉及多个位置时，同时指出需要联动修改的摘要、正文或图表。

**待核事项** 说明缺少哪份材料或哪个定义。无法取得的全文、无法判定的分母和未见到的分析结果不会直接判错。

**交付方式** 取决于文件与授权。Word 可将批注直接放到对应文字旁。PDF 和纯文本用页码、章节、表号或原句定位。只要求检查时保留原文，明确要求修改时另交修改稿，并复核受影响的位置。

<a name="scripts"></a>

## 随包工具的检查范围

| 工具 | 能辅助查到什么 |
| --- | --- |
| [表格检查](skills/ye1-paper-review/scripts/ye1_table_check.py) | 检查 DOCX 或 Markdown 中可识别的人数与百分比。分母定义、缺失和复杂表头仍需结合原表判断。 |
| [参考文献核对](skills/ye1-paper-review/scripts/ye1_reference_audit.py) | 辅助解析和比对题录。未解析条目单列，观点是否有原文支持需另查。 |
| [改写对照](skills/ye1-paper-review/scripts/ye1_fidelity_audit.py) | 查找改写前后部分数值和标记变化，再结合语境判断含义是否改变。 |
| [Word 工具](skills/ye1-paper-review/scripts/ye1_word.py) | 读取 DOCX、写入原生批注，按要求为可处理的改动生成修订痕迹。 |

工具没有报出异常时，仍需确认它实际读到了哪些表格、参考文献和章节。问题清单会说明本次核对范围。

### 表格和引用的检查深度

- **表格可读范围**　表格核算工具处理普通 DOCX 顶层表格和 Markdown 管道表。嵌套表格、图片中的表格和复杂跨列结构需要另行查看。
- **人数与百分比**　先确认本列分母是全部入组人数、某一组人数，还是该变量实际可用人数，再判断差异能否由显示精度解释。
- **文献身份**　对可识别的 DOI、PMID 等公开标识，按需与 Crossref 或 PubMed 的题录核对。网络受限或来源未解析时保留待核记录。
- **论述支持**　逐条回到实际可读的摘要或全文，对照人群、干预或暴露、结局和数字。单靠题名或 DOI 一致无法判断论述是否成立。

<a name="install"></a>

## 安装

### 方式一 · 执行命令

```bash
npx skills add Nzjye1/ye1-paper-review
```

### 方式二 · 直接交给 Agent

```text
请安装这个 Skill https://github.com/Nzjye1/ye1-paper-review
```

命令行需要 [Node.js 22.20.0 或更高版本](https://github.com/vercel-labs/skills#readme)。交给 Agent 时，需要它能访问 GitHub 并导入 Skill。[指定 Agent](https://github.com/Nzjye1/ye1-clinical-article-assistant#agents) · [检查与更新](https://github.com/Nzjye1/ye1-clinical-article-assistant#manage)

<details>
<summary>手动导入</summary>

[下载通用 ZIP](https://raw.githubusercontent.com/Nzjye1/ye1-paper-review/main/downloads/ye1-paper-review-skill.zip)，解压后导入完整的 `ye1-paper-review` 文件夹。

</details>

## 所需材料与工具

从 Word、可读取的 PDF 或文字开始即可。已有方案、汇总表、前一稿或批注意见可一并使用。在线题录和全文核实依赖访问权限。患者逐行资料留在本机，核对数字优先使用汇总结果。

[引用核对](skills/ye1-paper-review/references/引用核对.md) · [Word 处理与环境](skills/ye1-paper-review/references/Word处理与环境.md) · [第三方说明](skills/ye1-paper-review/licenses/THIRD-PARTY.md)

<a name="related"></a>

## 相关 Skill

| 项目 | 可接续的工作 |
| --- | --- |
| [Ye1 医学文献调研](https://github.com/Nzjye1/ye1-medical-literature-research) | 查找无法核实的引文，检查原文能支持的论述。 |
| [Ye1 医学论文写作](https://github.com/Nzjye1/ye1-paper-writing) | 依据批注意见重组论证或修改相关章节。 |
| [Ye1 医学论文去AI味](https://github.com/Nzjye1/ye1-paper-humanizer) | 在科学内容确认后，调整措辞与句间衔接。 |
| [Ye1 医学论文返修](https://github.com/Nzjye1/ye1-paper-revision) | 按意见逐条落实修改，再核对回复和修改稿。 |

[临床文章助手 · 全部 15 项](https://github.com/Nzjye1/ye1-clinical-article-assistant#tools) · [安装与更新](https://github.com/Nzjye1/ye1-clinical-article-assistant#install)

<a name="source"></a>

## 仓库目录

[指引与工具](https://github.com/Nzjye1/ye1-paper-review/tree/main/skills/ye1-paper-review)位于 `skills/ye1-paper-review/`。

- [`SKILL.md`](skills/ye1-paper-review/SKILL.md)　区分确定问题、待核事项及授权修改范围。
- [`references/检查要点.md`](skills/ye1-paper-review/references/检查要点.md)　方案、分析结果、论文正文与证据的核对顺序。
- [`scripts/ye1_table_check.py`](skills/ye1-paper-review/scripts/ye1_table_check.py)　提取可识别表格并运行算术检查。
- [`scripts/ye1_reference_audit.py`](skills/ye1-paper-review/scripts/ye1_reference_audit.py)　通过公开题录来源核对明确的文献标识。
- [`scripts/ye1_word.py`](skills/ye1-paper-review/scripts/ye1_word.py)　将可定位的问题写入 Word 原生批注。

<a name="changelog"></a>

## 更新记录

- [2026-11-11](https://github.com/Nzjye1/ye1-paper-review/commit/4e48278e3c692a1bb4e837c552e983991b0e1003)　为 SkillHub 导入保留完整的许可文本。
- [2026-11-11](https://github.com/Nzjye1/ye1-paper-review/commit/cdb73488173ed72d1b71c96e161c4188f9b0ba00)　同步 Skill 内容与对应的独立导入包。

[查看完整提交记录](https://github.com/Nzjye1/ye1-paper-review/commits/main/)

## 许可

Ye1 有权授权的自有内容采用 [CC BY-NC 4.0](LICENSE)（署名、非商业性使用）。第三方材料保留原许可，历史 MIT 授权继续有效。详见[许可说明](LICENSING.md)。

反馈请附系统、Agent、版本和脱敏后的问题描述。请勿提交患者记录、未公开稿件、账号信息或原始日志。

[查看仓库](https://github.com/Nzjye1/ye1-paper-review/tree/main) · [浏览 Issues](https://github.com/Nzjye1/ye1-paper-review/issues) · [报告问题或建议功能](https://github.com/Nzjye1/ye1-paper-review/issues/new) · [Ye1 主页](https://github.com/Nzjye1/Nzjye1)
