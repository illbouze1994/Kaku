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
3. If "Windows protected your PC" appears, click "More info", then "Run anyway".

**Mac and Linux (trial)**

- **Mac:** open `Kaku-mac.zip`, move `Kaku.app` to Applications and open it. If macOS blocks it, go to System Settings > Privacy & Security and click Open Anyway.
- **Ubuntu, Debian:** `sudo apt install ./kaku-amd64.deb`
- **Arch, CachyOS:** `sudo pacman -U ./kaku-x86_64.pkg.tar.zst`
- **Other Linux:** extract `Kaku-linux-x86_64.tar.gz` and run `入れる.sh` inside it.

AI picture search and voice commands also need `Kaku-models.tar`, and video needs `ffmpeg`. The steps are on the release page.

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

**A single drawing can move.** Pin the drawing and pull, or apply 「なびく」 (Flutter) to the hair. Draw the in-betweens yourself, let an AI draw them, or start from ones generated between your two drawings. You can fix every line afterwards.

![A pinned frog throws a hare into the air](images/ugoku.gif)

![In a pen drawing of a profile, only the hair flutters](images/kaze.gif)

- **Try another version:** draw an alternative while keeping the current drawing.
- **Import:** CLIP STUDIO PAINT files (.clip), PSD, images and PDF. Scanned line art can be turned into editable lines.
- **Read lines from a camera or video:** point a camera at your hand as you draw on paper, or load a video of drawing, and Kaku brings the lines in, in the order they were drawn.
- **Export:** PNG, TIFF, PSD, PDF, EPUB, SVG, MP4, GIF and more. MP4 needs `ffmpeg` installed separately.
- **Connect an AI:** AI apps such as Claude Desktop can look at your page and draw lines on it. Whether to use it, and which lines stay, is always up to the artist.
- **Draw together:** two people can draw on the same page, on the same Wi-Fi or far apart. To connect from afar, send an invitation text.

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

## Using Kaku commercially

If you use Kaku in commercial work, we would be glad to see the Kaku logo ([black](images/logo-black.svg), [white](images/logo-white.svg)) in it. This is a request, not a requirement.

For customization to suit your production, write to [illbouze@bridges-association.jp](mailto:illbouze@bridges-association.jp).

## Support Kaku

If you like Kaku, you can support its development through [GitHub Sponsors](https://github.com/sponsors/illbouze1994).

## Found a bug?

Please open an [issue](https://github.com/illbouze1994/Kaku/issues). English is fine. Issues are public.
