# cc-stretch

cc-stretch is a Claude Code plugin that makes replies short. Claude writes a short form and a long
form of each part of a reply, and you see the short form. Click it and the long form opens in the
same place. Click `«` and it closes. With your next message, Claude is told which parts
you opened. This is called stretchtext, and each
part that opens is a stretch.

![A reply in Claude Code growing in place as phrases are clicked](docs/stretch.gif)

The recording shows single phrases opening. Under the plugin's output style, `cc-stretch:bottom-line-stretch`,
a reply folds by section instead. Claude ends it with a **Bottom line** block, a short summary
that is never folded. Here the second section is open:

![A reply with three sections, each folded to one underlined sentence behind an arrow; the second section is open, and a Bottom line paragraph ends the reply](docs/sections.png)

This repository is a maintained copy of [pro-vi/cc-stretch](https://github.com/pro-vi/cc-stretch).
It adds the output style, the `▸` and `▾` fold arrows, the `/cc-stretch:stretch` command, and an extension for the
[pi coding agent](https://github.com/earendil-works/pi).

## What you need

- **Claude Code 2.1.300 or later.** An earlier version refuses the plugin.
- **The fullscreen renderer**, for clicks in the terminal. `/tui fullscreen` switches to it and
  restarts the session. The Claude desktop app needs no setting.

## Install

In a Claude Code session:

```
/plugin marketplace add kylesnowschwartz/cc-stretch
/plugin install cc-stretch@cc-stretch
/tui fullscreen
```

To update, run `claude plugin update cc-stretch@cc-stretch` in a shell.

## Use

Stretchtext is off after install. Turn it on in one of these ways:

| To get | Do this | How long it stays |
| --- | --- | --- |
| Phrases that open, as in the recording | Run `/cc-stretch:stretch` | This session. `/cc-stretch:stretch off` turns it off. |
| Phrases that open, in each session | Turn on **Stretchtext on at start** in `/plugin`, Configure options | Until you turn it off |
| Sections that fold, as in the picture | Choose `cc-stretch:bottom-line-stretch` in `/output-style` | Until you choose another style |

- **Open:** click the underlined words, or the `▸` arrow before a folded section.
- **Close:** click `«`, or the `▾` arrow.
- **Keyboard:** alt+↓ puts a letter over each closed stretch. Type the letter to open it.

Marks, colours, motion, the other keyboard chords, the pi extension and the measurements are in
[docs/details.md](docs/details.md).

## Settings

Change these in `/plugin`, under Configure options.

| Setting | What it does | Default |
| --- | --- | --- |
| `startOn` | Starts each session with stretchtext on | off |
| `motion` | How a stretch opens: `grow`, `fast`, `instant` or `auto` | `auto` |
| `marks`, `highlight` | How a closed stretch is marked | underline |
| `systemPromptGuide` | Sends Claude the rules for phrase stretches | on |
| `filterWhileStreaming` | While Claude is still writing a reply, shows only the short forms | on |

## Limits

- **Managed settings, Team and Enterprise accounts:** Claude Code skips the two parts of the
  plugin behind `systemPromptGuide` and `filterWhileStreaming`. Claude then never gets the rules for
  phrase stretches, so `/cc-stretch:stretch` alone gives no stretches.
  Use the `cc-stretch:bottom-line-stretch` output style, which holds its own rules, and turn both
  settings off to stop the notice about skipped hooks.
- **Cost:** Claude writes both forms, so a reply costs about as many tokens as before.
- **Where clicks work:** the terminal's fullscreen layout and the Claude desktop app. Elsewhere each
  stretch is drawn open, so nothing is hidden.
- **Without the plugin:** the `{{short|long}}` markup shows as raw text, for example in a transcript
  that someone else opens.
- **Plugin API:** cc-stretch uses Claude Code's function hooks, which are early access and change
  between releases. A Claude Code update can break it.

## Development

```
npm test            # claude plugin validate . && claude plugin test .
npm run typecheck   # the benchmark scripts
```

`scripts/try` starts Claude Code with this checkout loaded and stretchtext on.

---

MIT license. The original plugin is by [pro-vi](https://github.com/pro-vi/cc-stretch). Not
affiliated with Anthropic. Stretchtext is Ted Nelson's idea, from 1967.
