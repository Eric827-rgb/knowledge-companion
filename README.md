# Knowledge Companion · 知识伙伴

一个帮助你把熟悉的名词讲清楚的 Codex Skill。给它一个概念，或者在讨论问题时开启伴随学习。

## 安装

把本仓库中的 `knowledge-companion/` 子目录复制到个人技能目录 `~/.codex/skills/`。在 macOS 或 Linux 上首次安装可以运行以下命令。如果已有同名技能，请先检查已有配置。

```sh
git clone https://github.com/Eric827-rgb/knowledge-companion.git knowledge-companion-src
mkdir -p ~/.codex/skills
test ! -e ~/.codex/skills/knowledge-companion && cp -R knowledge-companion-src/knowledge-companion ~/.codex/skills/
```

在 Codex 新对话中输入 `$knowledge-companion`。如果列表尚未刷新，重启 Codex。

## 试一试

- `$knowledge-companion 机会成本` 生成标准卡。也可以指定闪卡或深度卡。
- `$knowledge-companion 我在做游戏，用角色背包解释栈和队列` 用同一场景比较两个概念。
- `$knowledge-companion 开启静默伴随学习` 先处理手头的任务，等你说“整理本次”再汇总。涉及当前判断的关键误解会在回答时指出。
- `开启伴随学习` 允许简短提醒。说“暂停伴随学习”即可停止。每个新对话需重新开启。
- `考考我` 尝试用自己的话复述，再把概念用到新场景里。

它会优先使用你当前提供的背景。没有背景时，从日常例子开始。你可以随时说“换个例子”或纠正它对你知识水平的判断。

## 可选的本地知识库

默认仅在当前对话中整理。需要保存时，告诉它“把知识卡片保存到……”并给出个人目录。若希望跨对话沿用，在安装后的技能目录中创建 `.library-path`，文件内容为个人库的绝对路径，单独一行。请将个人库放在公开仓库之外。

配置后，技能会按需维护 Markdown 卡片、待学习清单和学习画像。说“本次不保存”可临时关闭写入。文件访问取决于当前环境的权限。没有后台服务，也不会自动监听其他对话。

## License

[MIT](LICENSE)
