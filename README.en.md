<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo-white.svg">
    <img src="images/logo-black.svg" alt="Kaku" width="320">
  </picture>
</p>

<p align="center">Drawing software for manga and animation that keeps every line you draw.</p>

<p align="center">
  <b>Downloads are coming soon</b> (final testing in progress) |
  <a href="https://illbouze1994.github.io/Kaku/">Website (Japanese)</a> |
  <a href="https://github.com/sponsors/illbouze1994">Sponsor</a> |
  <a href="README.md">日本語</a>
</p>

![The Kaku window, with the page on the left and pencils, pens and other tools on the right](images/screen.png)

> The interface and the manual are in Japanese only for now. The names of the buttons you need are given in Japanese below.

## Getting started

**Open Kaku**

1. Right-click the ZIP file and choose "Extract All".
2. Open `kaku.exe` in the "Kaku" folder.
3. If "Windows protected your PC" appears, click "More info", then "Run anyway". It appears because Kaku does not have a paid publisher signature.

**Mac and Linux (trial)**

The files and install steps will be on the release page. On a Mac, the first launch is blocked because Kaku has no paid developer signature. Open System Settings, go to Privacy & Security, and click Open Anyway.
Voice commands and AI picture search need one more download (about 900 MB). We have not yet tested the Mac and Linux versions with a real pen tablet, Japanese input, or a real microphone or camera.

**Draw a page**

1. Pick コマ (panel) and click the page to place a panel. Draw a line across the panel to split it.
2. Pick Gペン (G-pen) and draw inside a panel.
3. Pick 吹き出し (speech balloon) and drag diagonally. Then pick 文字 (text), click the balloon and type.
4. Open 道具箱 (toolbox) and choose 書き出す (export) to save images or a book.

Your work is saved automatically. Press Ctrl+Z to undo.

## What you can do

**Split panels by drawing a line.** Speech balloons, vertical text, screentone and focus lines all go on the same page.

![Panels splitting as lines are drawn across them](images/koma.gif)

**A photo of a drawing becomes editable lines.** Drop it on the 「取り込む」 (Import) window. You can then grab and bend each line.

![A photo of an old scroll turns into lines, and the frog's belly line is pulled out](images/sen.gif)

**A single drawing can move.** Pin the drawing and pull, or apply 「なびく」 (Flutter) to the hair. Kaku can also make the drawings between two of yours.

![A pinned frog throws a hare into the air](images/ugoku.gif)

![In a pen drawing of a profile, only the hair flutters](images/kaze.gif)

- **Try another version:** draw an alternative while keeping the current drawing.
- **Import:** CLIP STUDIO PAINT files (.clip), PSD, images and PDF. Scanned line art can be turned into editable lines.
- **Read lines from a camera or video:** point a camera at your hand as you draw on paper, or load a video of drawing, and Kaku brings the lines in, in the order they were drawn. Pen pressure is not captured.
- **Export:** PNG, TIFF, PSD, PDF, EPUB, SVG, MP4, GIF and more.
- **Connect an AI:** AI apps such as Claude Desktop can look at your page and draw lines on it. Nothing is connected unless you turn it on.
- **Draw together:** two PCs on the same Wi-Fi can draw on the same page. Drawing together over the internet is still experimental.

## Core concept

When people draw, what they are actually doing is drawing lines. It makes no difference whether the result becomes a painting, a manga or an animation.

So I decided to make software that lets you feel you can do anything with a single pencil. The person drawing can focus on drawing and on the story. And not only the finished picture but also the process that led to it can be kept. These two ideas are where Kaku began.

## Philosophical background

Software, too, is a statement of philosophy.

At the root of Kaku is the idea of holding the line as the basic unit. This draws on the French philosopher Jacques Derrida and his theory of writing (écriture). To this line I brought the idea of "correctability" (teisei kanōsei), as argued by the Japanese philosopher Hiroki Azuma.

When you fix a line in Kaku, the original line itself does not change. A different line, much like it, is simply added. The earlier line remains.

The full text is in [Why I made Kaku](https://illbouze1994.github.io/Kaku/why.html) (Japanese).

## Terms of use

Kaku is free, including for commercial work. Everything you draw belongs to you. You may not sell Kaku itself or distribute a modified copy. The full terms are in Japanese in [使用条件.txt](使用条件.txt).
Terms for third-party components are in [NOTICE.md](NOTICE.md), [kaku-LICENSES.txt](kaku-LICENSES.txt) and [kaku-model-LICENSES.txt](kaku-model-LICENSES.txt).

## Support Kaku

If you like Kaku, you can support its development through [GitHub Sponsors](https://github.com/sponsors/illbouze1994). Every feature is available to everyone, whether or not you sponsor.

## Found a bug?

Please open an [issue](https://github.com/illbouze1994/Kaku/issues). English is fine. Issues are public, so do not post personal details or drawings you want to keep private.
