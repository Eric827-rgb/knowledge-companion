# Knowledge Companion · 知识伙伴

**简体中文** · [English](README.en.md)

知识伙伴是一个 Codex Skill，帮助你把听过却讲不清的概念弄明白。它用你熟悉的场景举例，再换一道题，检验你能否用上刚学的知识。

工作时可以开启伴随学习，先处理手头的任务，结束后再集中回顾对话中值得补学的问题。

[查看流形学习案例 · 两个参数一定能画出一个平面吗？](examples/manifold.md)

## 从一句话开始

[安装](#安装)后，在 Codex 新对话里任选一句试试。

| 你想做什么 | 可以这样说 |
| --- | --- |
| 快速认识一个词 | `$knowledge-companion 给“机会成本”做一张闪卡` |
| 深入理解一个概念 | `$knowledge-companion 流形，用一个能手算的例子` |
| 边工作边学习 | `$knowledge-companion 开启伴随学习，有重要问题再提醒我` |
| 先专心做事，稍后回顾 | `$knowledge-companion 开启静默伴随学习`，结束时说 `整理本次` |

**主动学习**默认生成标准卡，也可以指定闪卡、深度卡或比较卡。告诉它你正在做什么，它会优先用你熟悉的场景。没有背景时，从日常例子讲起。

**伴随学习**只在当前对话开启。提到一个词不会自动被判定为“不懂”。静默模式省略额外的学习提醒，直接影响任务结论的问题仍会在回答中指出。随时可以说“暂停伴随学习”。

## 动态学习画像

同样问一句 `$knowledge-companion 解释一下栈`，如果 Codex 记得你最近在做编辑器，知识伙伴可以从“连续撤销三次编辑”讲起。如果你说今天在写解析器，它会优先用括号匹配举例。上次需要提示才能答对的地方，下次可以换个场景让你先独立试试。

知识伙伴会参考 Codex 实际提供的近期任务、偏好和历史摘要。如果当前环境提供获准使用的记忆检索工具，还可以按主题查找相关经历和学习难点。能回忆起什么取决于环境和设置，无法保证覆盖所有聊天。没有相关背景时，就从日常例子讲起。

| 可以这样说 | 会发生什么 |
| --- | --- |
| `$knowledge-companion 查看学习画像` | 区分已确认背景、待确认推测和实际答题证据。 |
| `为什么选这个例子？` | 说明这次讲解用到了哪些线索。 |
| `这次用做饭举例` | 只换本次例子，保留长期偏好。 |
| `之前的游戏项目结束了，现在主要做音频剪辑，更新画像` | 立即按新背景回答，有可写的个人库时同步更正。 |
| `只用本次对话` | 忽略跨对话信息，跳过个人库读写。 |
| `本次不保存` | 仍可参考已有背景，Skill 不写文件，Codex 自身的记忆设置保持不变。 |

配置[本地知识库](#可选的本地知识库)后，三个 Markdown 文件会按需更新。`学习画像.md` 记录长期偏好，`研究背景.md` 记录近期工作或学习目标，`知识掌握状态.md` 记录能独立完成什么、哪里需要提示、下次怎么检验。未经确认的推测只在本次使用，除非你明确要求保存为待确认。已有笔记可以继续使用。

## 更多使用示例

### 1. 游戏开发 · 用同一个场景比较两个概念

> **你**　`$knowledge-companion 我在做游戏。用玩家连续发出的指令解释栈和队列。`
>
> **知识伙伴**　玩家依次发出“移动、拾取、开门”。如果指令都还没执行，队列先取出最早的“移动”。如果三步都做完了，现在要撤销一步，记录操作历史的栈先取出最近的“开门”。
>
> **知识伙伴**　假设玩家连续撤销两步，再点一次“重做”，应该恢复哪一步？你会怎样保存撤销记录？

### 2. 产品分析 · 先写周报，再回顾判断依据

> **你**　`$knowledge-companion 开启静默伴随学习。改版前后各有 1000 次访问，注册数从 40 变成 50。帮我写一句周报，说改版让注册率提升了 25%。`
>
> **知识伙伴**　建议写“改版后，注册率从 4% 升至 5%，增加 1 个百分点，相对增长 25%。” 仅凭前后两组数据，还无法排除流量来源等因素的影响。
>
> **你**　整理本次。
>
> **知识伙伴**　优先回顾一个问题：要把增长归因于改版，还需要什么证据？你的相对增长率算对了，需要补的是从“先后发生”到“存在因果关系”的那一步。

## 安装

这个 Skill 只包含 Markdown 和 YAML 文件，无需安装 Python 或 Node.js。以下步骤使用 [Codex 官方文档中的个人技能目录](https://developers.openai.com/codex/skills/)。如果之前装在 `~/.codex/skills/` 且能正常使用，无需重复安装。

### Windows · 文件资源管理器

1. [下载 ZIP 压缩包](https://github.com/Eric827-rgb/knowledge-companion/archive/refs/heads/main.zip)，右键选择「全部解压缩」。
2. 在文件资源管理器地址栏粘贴 `%USERPROFILE%\.agents\skills`。如果目录不存在，打开 `%USERPROFILE%`，依次新建 `.agents` 和其中的 `skills` 文件夹。
3. 打开解压后的 `knowledge-companion-main`，把里面的 **`knowledge-companion` 子文件夹**复制到 `skills`。如果已有同名目录，请先保留原有配置。
4. 确认能找到 `%USERPROFILE%\.agents\skills\knowledge-companion\SKILL.md`。

### Windows · PowerShell

与手动安装二选一。打开普通 PowerShell 窗口，粘贴下面的命令。无需 Git 或管理员权限。最后一行返回 `True` 表示已找到技能文件。

```powershell
$dest = Join-Path $HOME '.agents\skills\knowledge-companion'
if (Test-Path -LiteralPath $dest) {
    Write-Warning "Already installed or folder exists: $dest"
} else {
    $work = New-Item -ItemType Directory -Path (Join-Path $env:TEMP ([guid]::NewGuid().ToString())) -ErrorAction Stop
    $zip = Join-Path $work.FullName 'skill.zip'
    Invoke-WebRequest -UseBasicParsing -Uri 'https://github.com/Eric827-rgb/knowledge-companion/archive/refs/heads/main.zip' -OutFile $zip -ErrorAction Stop
    Expand-Archive -LiteralPath $zip -DestinationPath $work.FullName -ErrorAction Stop
    $src = Join-Path $work.FullName 'knowledge-companion-main\knowledge-companion'
    if (!(Test-Path -LiteralPath (Join-Path $src 'SKILL.md'))) { throw 'SKILL.md missing' }
    New-Item -ItemType Directory -Path (Split-Path $dest) -Force -ErrorAction Stop | Out-Null
    Copy-Item -LiteralPath $src -Destination $dest -Recurse -ErrorAction Stop
}
Test-Path -LiteralPath (Join-Path $dest 'SKILL.md')
```

### macOS / Linux

已安装 Git 时，在终端运行以下命令。

```sh
git clone https://github.com/Eric827-rgb/knowledge-companion.git knowledge-companion-src
mkdir -p ~/.agents/skills
test ! -e ~/.agents/skills/knowledge-companion && cp -R knowledge-companion-src/knowledge-companion ~/.agents/skills/
```

### 在 Codex 中验证

打开新对话，输入 `$knowledge-companion 给“机会成本”做一张闪卡`。如果找不到技能，重启 Codex 并检查是否多套了一层文件夹。如果在 WSL 内运行 Codex，请在对应的 Linux 环境中按 Linux 步骤安装。

## 可选的本地知识库

未配置个人库时，Skill 默认不写本地文件，仍可利用 Codex 提供的记忆。想保留卡片时，可以在对话中指定一个有写入权限的个人目录。若想跨对话沿用，在安装后的技能目录中创建 `.library-path`，其中只写一行个人知识库的绝对路径。请把个人库放在公开仓库之外。

Windows 用户可以用记事本在 `SKILL.md` 旁新建 `.library-path`，内容例如 `C:\Users\Alex\Documents\Knowledge`。请把 `Alex` 换成实际用户文件夹名。另存时选择「所有文件」，避免自动加上 `.txt`。

配置后，知识伙伴会按需维护 Markdown 卡片、待学习清单和学习画像。说“本次不保存”即可临时关闭写入。它没有后台服务，也不会自动监听其他对话。

## 许可证

[MIT](LICENSE)
