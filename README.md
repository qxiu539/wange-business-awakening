# business-awakening（挽歌《新青年的商业觉醒》）

《新青年的商业觉醒》（挽歌）的 Agent Skill 版读书笔记，覆盖全书 24 节：上篇商业认知、中篇商业技能、下篇个人能力。每节一个章节文件，提炼框架、概念、思维模型、反模式、书中案例和要点。

另有三个跨章节文件：`cheatsheet.md`（决策速查表：遇到什么情况先查什么、判断规则、选择表）、`glossary.md`（核心术语及出处）、`patterns.md`（全书所有几步法）。

## 安装

**方式一：插件安装（推荐，可跟随更新）**

在 Claude Code 里输入：

```text
/plugin install wange --marketplace qxiu539/wange-business-awakening
```

较早版本的 Claude Code 分两步：

```text
/plugin marketplace add qxiu539/wange-business-awakening
/plugin install wange@qxiu539
```

更新：在 `/plugin` 的 Installed 里选它点 Update now，或运行 `claude plugin update wange@qxiu539`。插件方式装的 Skill 调用名是 `/wange:business-awakening`。

从 1.x 升级（旧插件名 `wange-business-awakening`）：先运行 `claude plugin uninstall wange-business-awakening@qxiu539`，再按上面的命令安装 `wange`。

**方式二：手动复制目录**

```bash
git clone https://github.com/qxiu539/wange-business-awakening.git ~/.agents/skills/business-awakening
# Claude Code 另需软链：
ln -sfn ~/.agents/skills/business-awakening ~/.claude/skills/business-awakening
```

Codex 等读取 `~/.agents/skills/` 的 Agent 不需要软链。两种方式只留一种，避免同一个 Skill 出现两份。

## 使用

装好后不用点名这本书，直接说你的事就行。最省事的问法：

```text
我在做___，卖给___，现在卡在___。给我一个这周能试的方案。
```

例如："我大二，想接单帮别人做 AI PPT，不知道值不值得花时间。"不知道能问什么，就问"这个 Skill 能做什么"。

想查某个概念或章节，在 Claude Code 中输入 `/business-awakening <主题或章节>`（插件安装则是 `/wange:business-awakening`），例如 `/business-awakening 增长飞轮`、`/business-awakening ch05`。

## 说明

- 内容是对原书的提炼整理，不含原书全文；原书版权归作者所有。
- 使用 [book-to-skill](https://github.com/virgiliojr94/book-to-skill) 的章节格式生成。
