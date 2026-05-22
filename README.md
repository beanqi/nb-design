# NB Design

面向软件系统需求分析、整体架构设计和模块设计的 Codex Skill。

它适合用来把一个软件想法或粗略需求，逐步沉淀成 `docs/` 下的编号 Markdown 文档。使用时会优先理解需求、和用户确认关键问题，再输出简单、可读、性能优先、不过度抽象的设计文档。

## 安装

这个仓库的根目录就是 Skill 目录，包含必需的 `SKILL.md`。

把仓库 clone 到 Codex 的 skills 目录：

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
git clone https://github.com/beanqi/nb-design.git "${CODEX_HOME:-$HOME/.codex}/skills/nb-design"
```

然后重启 Codex，让新 Skill 被加载。

## 使用

重启后，可以在 Codex 里这样调用：

```text
Use $nb-design 帮我把这个需求整理成需求文档：...
```

也可以用于架构设计或模块设计：

```text
Use $nb-design 基于当前需求做整体架构设计。
Use $nb-design 为 xxx 模块写模块设计文档。
```

Skill 会默认把产出的设计文档写入当前项目的 `docs/` 目录，并按已有文档习惯编号；如果项目没有编号习惯，会使用类似 `001-...md` 的文件名。

## 更新

如果已经安装过，可以进入本地 Skill 目录拉取最新版本：

```bash
git -C "${CODEX_HOME:-$HOME/.codex}/skills/nb-design" pull
```

更新后建议重启 Codex。

## 卸载

删除本地 Skill 目录即可：

```bash
rm -rf "${CODEX_HOME:-$HOME/.codex}/skills/nb-design"
```

然后重启 Codex。
