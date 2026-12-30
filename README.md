# Visual reports

Ask an AI to **show** you that your software works, instead of telling you.

It runs the real program and gives you a page you can open with a double click: each action, what was expected, and
proof of what really happened. You read it, send notes by number ("9.3: this should be sorted by time"), and the next
version shows only what changed.

[**See the examples live**](https://yonixw.github.io/visual-reports/)

## Use it in your project

Tell your AI coding tool:

> Look at https://github.com/yonixw/visual-reports and make a visual report of *(a feature, a plan file, the whole program)*.

Or copy [VISUAL_REPORT.md](VISUAL_REPORT.md) into the project and say: *Read VISUAL_REPORT.md and make a visual report of ...*

**For the AI:** the instructions and the code are all in one file. Download it into the project whole, then read it and
follow it. Don't work from a summary of it.

```
curl -L -o VISUAL_REPORT.md https://raw.githubusercontent.com/yonixw/visual-reports/main/VISUAL_REPORT.md
```

## Examples

### A web app, with screenshots

The yellow box says where to look, and the cursor shows what was pressed. Each test follows an action to what the other
person sees.

[![A step of the web app report](previews/web-app.webp)](https://yonixw.github.io/visual-reports/examples/web-app/report.html)

- [Version 1](https://yonixw.github.io/visual-reports/examples/web-app/report.html): 40 tests, 198 pictures, 7 MB
- [Version 2](https://yonixw.github.io/visual-reports/examples/web-app/report-v2.html): after the first round of notes, only the 35 tests that are new or changed

### A command-line tool, with folder trees

A package manager. Every step shows the command, its output, and what changed in the folders.

[![A step of the command-line report](previews/command-line.webp)](https://yonixw.github.io/visual-reports/examples/command-line/report.html)

- [Version 1](https://yonixw.github.io/visual-reports/examples/command-line/report.html): 78 steps
- [Version 2](https://yonixw.github.io/visual-reports/examples/command-line/report-v2.html): after the first round of notes, 93 steps. `[+]` marks what's new or different, `[!]` what needs a decision

These two reports are the originals that the instructions were made from. Names, addresses and logos in
them were replaced with neutral ones afterwards. The page you get now is a little different: it
shows both kinds, and test numbers never change between versions.

Without the live site, download the repository and open the HTML files in `examples/`.

## Turning on the live site

GitHub Pages serves this repository as it is, with no workflow file. Once per repository: **Settings → Pages → Deploy
from a branch → `main`, `/ (root)` → Save**. On a free account the repository has to be public.
