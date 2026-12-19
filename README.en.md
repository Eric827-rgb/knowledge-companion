# Knowledge Companion

[简体中文](README.md) · **English**

Knowledge Companion is a Codex skill for concepts you recognize but struggle to explain. It uses examples from your work and follow-up questions to check whether you can apply an idea in a new setting.

During a task, companion mode collects questions worth revisiting so you can review them when you’re ready.

[Worked example · Why do two parameters sometimes trace a line?](examples/manifold.en.md)

## Try it

After [installation](#installation), try one of these prompts in a new Codex chat.

| Goal | Prompt |
| --- | --- |
| Get a quick introduction | `$knowledge-companion Give me a flashcard on opportunity cost.` |
| Work through an idea | `$knowledge-companion Explain manifolds with an example I can work out by hand.` |
| Learn while working | `$knowledge-companion Turn on companion mode. Flag important gaps as we go.` |
| Save questions for later | `$knowledge-companion Turn on silent companion mode.` Then ask `What should I revisit from this chat?` |

**Active learning** gives you a standard concept card by default. Ask for a flashcard, a deep dive, or a side-by-side comparison. Mention what you’re working on to get examples from your field. Without that context, it starts with everyday examples.

**Companion mode** lasts for the current chat. Using a term alone doesn’t count as evidence that you misunderstand it. Silent mode skips extra study notes but still flags issues that affect the task at hand. Say “Pause companion mode” at any time.

## More examples

### 1. Game development · Compare two ideas in a familiar setting

> **You** — `$knowledge-companion I’m building a game. Explain stacks and queues using player commands.`
>
> **Companion** — A player issues three commands in order. Move, pick up an item, open a door. If all three are waiting in a queue, “move” runs first. If all three have run and the player hits undo, a history stack gives you the most recent action first, “open a door.”
>
> **Companion** — The player hits undo twice, then redo once. Which action should come back? How would you store the undone actions?

### 2. Product analytics · Write the update first, review the reasoning later

> **You** — `$knowledge-companion Turn on silent companion mode. We had 1,000 visits each week. Signups went from 40 to 50 after the redesign. Write a weekly update saying the redesign lifted our signup rate by 25%.`
>
> **Companion** — “After the redesign, the signup rate rose from 4% to 5%, up one percentage point or 25% in relative terms.” The before-and-after figures alone can’t rule out other explanations, such as a change in traffic sources.
>
> **You** — What should I revisit from this chat?
>
> **Companion** — What evidence would let you attribute the increase to the redesign? Your relative growth calculation was correct. The step to revisit is the jump from sequence to causation.

## Installation

This skill contains Markdown and YAML files. No Python or Node.js runtime is required. The instructions use the [Codex personal skills directory](https://developers.openai.com/codex/skills/). If your existing installation under `~/.codex/skills/` already works, skip the second copy.

### Windows · File Explorer

1. [Download the ZIP](https://github.com/Eric827-rgb/knowledge-companion/archive/refs/heads/main.zip) and choose **Extract All**.
2. Paste `%USERPROFILE%\.agents\skills` into File Explorer’s address bar. If needed, create the `.agents` and `skills` folders under `%USERPROFILE%`.
3. Inside `knowledge-companion-main`, copy the inner `knowledge-companion` folder into `skills`. Keep any existing installation intact.
4. Check that `%USERPROFILE%\.agents\skills\knowledge-companion\SKILL.md` exists.

### Windows · PowerShell

Alternatively, run this in a regular PowerShell window. No Git or administrator privileges are needed. The last line returns `True` when the skill file exists.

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

With Git installed, run the following in a terminal.

```sh
git clone https://github.com/Eric827-rgb/knowledge-companion.git knowledge-companion-src
mkdir -p ~/.agents/skills
test ! -e ~/.agents/skills/knowledge-companion && cp -R knowledge-companion-src/knowledge-companion ~/.agents/skills/
```

### Verify in Codex

Open a new chat and try `$knowledge-companion Give me a flashcard on opportunity cost.` If the skill is missing, restart Codex and check for an extra folder level. If you run Codex inside WSL, follow the Linux steps in that distribution instead.

## Optional local library

By default, the skill keeps study notes in the current conversation. To save them, specify a writable personal directory in chat. To reuse that location across chats, create a file named `.library-path` in the installed skill directory. Put the absolute path to your library on a single line. Keep your personal library outside public repositories.

On Windows, create `.library-path` beside `SKILL.md` using a text editor. Enter a path such as `C:\Users\Alex\Documents\Knowledge`, replacing `Alex` with your Windows user folder name. In Notepad, select **All files** when saving to avoid an extra `.txt` extension.

With a library configured, the skill maintains Markdown cards, a review list, and a learner profile as needed. Say “Don’t save anything this time” to skip writing files. There’s no background service or automatic monitoring of other conversations.

## License

[MIT](LICENSE)
