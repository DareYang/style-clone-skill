<div align="center">
  <img src="assets/icon.svg" alt="Style Clone" width="96" />
  <h1>笔下有师 · Style Clone</h1>
  <p><b>学会导师的笔法，让自己的论文更符合师门的表达逻辑。</b></p>
  <p>Learn the style. Master the craft.</p>
  <p>
    <img alt="Version" src="https://img.shields.io/badge/version-1.0.0-47AD4D" />
    <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-23452D" /></a>
    <img alt="Agent Skill" src="https://img.shields.io/badge/type-Agent%20Skill-23452D" />
    <img alt="Language" src="https://img.shields.io/badge/language-中文%20%7C%20Chinese-47AD4D" />
  </p>
  <p><a href="README.en.md">English</a> · <a href="SKILL.md">Skill 源文件</a> · <a href="references/profile-template.md">文风档案模板</a></p>
</div>

## 为什么做这个 Skill？

导师改论文时，往往不只是在修改几个词。段落怎样开头、论据怎样衔接、结论怎样收束，背后都有一套长期形成的写作习惯。

**笔下有师（Style Clone）** 是一个面向中文学术写作的 AI Skill。提供有权使用的导师论文、笔记或修改意见，AI 就能从样本中提炼写作规律，建立可复用的写作指纹档案，再用它来修改你自己的初稿。

推荐从 10–15 篇同类论文开始；样本较少也能建立初步档案，但必须标注证据局限。

## 核心功能

| 功能 | 能做什么 |
| --- | --- |
| 文风学习 | 分析论文、笔记、报告和修改前后对照稿 |
| 写作指纹 | 从词汇、句式、论证等 12 个维度提炼可追溯规则 |
| 文风改稿 | 将自己的初稿调整为符合参考样本文风的表达 |
| 写作蓝图 | 梳理摘要、引言、理论机制、结论等章节的组织方式 |
| 持续更新 | 用新的参考材料修订文风档案，保留版本记录 |
| 事实锁定 | 校验原文数据、观点、引用、限定条件与结论 |

## 工作流程

![工作流程：提供导师论文、学习与提炼、建立文风档案、改写初稿](assets/workflow.png)

1. 提供有权使用的参考样本。
2. 从样本中提炼写作规律，并记录支持证据与置信度。
3. 建立一人一档的写作指纹档案。
4. 上传自己的初稿、研究笔记或大纲，选择轻度、标准或深度改写。
5. 完成事实忠实度与文风匹配双重校验。

## 改稿效果示例

以下是虚构的图书馆检索示例。假设参考样本习惯先交代比较对象，再报告结果。

**改写前**

> 我们比较了两种图书检索界面。使用甲界面时，读者找到指定图书所需的平均时间比使用乙界面时短。

**改写后（示意）**

> 两种图书检索界面的比较结果显示，读者使用甲界面查找指定图书的平均用时短于使用乙界面的平均用时。

改写保留了检索任务、平均用时和比较方向。仅凭用时差异，无法判断哪种界面更受欢迎。

## 快速开始

本项目是由 Markdown 指令和参考模板组成的 Agent Skill，不是需要独立启动的应用。

1. 下载并将解压后的目录命名为 `style-clone`，保留 `SKILL.md` 与 `references/` 的相对目录结构。
2. 在支持本地 Skill 的智能体中，将 `style-clone` 文件夹放进客户端认可的 Skill 目录；具体安装位置请以客户端文档和实际版本为准。
3. 在不支持 Skill 安装的聊天工具中，也可以提供 `SKILL.md` 作为任务指令，并附上所需的参考模板、样本和目标稿。

### 第一次：建立导师写作指纹

```text
使用 style-clone，学习我上传的参考论文，按 12 个维度提炼写作规律，
建立有样本证据和置信度的写作指纹档案。
```

### 第二次：改写自己的论文

```text
调用我提供的写作指纹档案，标准改写这段论文初稿。
保持原有数据、观点、引用、限定条件和研究结论不变。
```

### 第三次：学习导师的修改意见

```text
对比我提供的修改前后两个版本，提炼有证据支持的新增写作规则，
更新对应的文风档案并列出版本差异。
```

## 文件结构

```text
style-clone/
├── SKILL.md                   # 核心指令
├── README.md / README.en.md  # 中英文文档
├── LICENSE                    # MIT 许可证
├── CHANGELOG.md
├── CONTRIBUTING.md
├── PRIVACY.md
├── RELEASE_NOTES.md
├── .github/                   # Issue 与 PR 模板
├── .gitignore
├── examples/demo.md           # 合成改稿示例
├── references/profile-template.md
└── assets/                    # 图标和流程图
```

## 使用边界

- 仅提供有权处理的参考文本，避免公开上传未发表论文、审稿意见和私人档案。
- 多作者论文中的语言特征未必属于某一位导师；档案应如实标注来源。
- 学习可迁移的写作方法，保留独立表达，不复制原文或冒充导师本人。
- AI 的输出仍需作者核查；不保证通过查重、AI 检测或导师审阅。
- 当前版本为初始指令包，尚未开展真实导师样本测试，也不自动同步或保存用户资料。

## 更多资源

[完整演示](examples/demo.md) · [参与贡献](CONTRIBUTING.md) · [隐私说明](PRIVACY.md) · [版本日志](CHANGELOG.md) · [MIT License](LICENSE)
