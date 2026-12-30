<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo-white.svg">
    <img src="images/logo-black.svg" alt="Kaku" width="320">
  </picture>
</p>

<p align="center">線を1本ずつ残す、漫画とアニメーションのための描画ソフト。</p>

<p align="center">
  <a href="https://github.com/illbouze1994/kaku/releases/latest/download/Kaku-windows.zip"><b>Windows版をダウンロード</b></a>（約1GB・無料）　|　
  <a href="https://github.com/illbouze1994/kaku/releases/latest">Mac版とLinux版（お試し）</a>　|　
  <a href="https://illbouze1994.github.io/kaku/">紹介のページ</a>　|　
  <a href="README.en.md">English</a>
</p>

![Kakuの画面。左に紙、右に鉛筆やペンなどの道具が並ぶ](images/screen.png)

## 使い方

**開く**

1. ZIPを右クリックし、「すべて展開」を選びます。
2. 「Kaku」フォルダの `kaku.exe` を開きます。
3. 「WindowsによってPCが保護されました」と出たら、「詳細情報」、「実行」の順に押します。発行元を示す有料の署名を付けていないため、この画面が出ます。

**MacとLinuxで開く（お試し）**

入れ方は、[リリースのページ](https://github.com/illbouze1994/kaku/releases/latest)にあります。Macでは、初めて開くと「開発元を確認できない」と出て止まります。システム設定の「プライバシーとセキュリティ」の「このまま開く」を押すと、開きます。
声の指示と、AIで絵を探すことには、別のファイル（約900MB）も要ります。本物のペンタブ、日本語入力、本物のマイクとカメラでは、まだ確かめていません。

**描く**

1. 「コマ」を持って紙をクリックし、コマを横切る線を引くと、コマが割れます。
2. 「Gペン」で、コマの中に描きます。
3. 「吹き出し」を斜めに引き、「文字」で吹き出しをクリックして、セリフを打ちます。
4. 「道具箱」の「書き出す」で、画像や本の形にします。

描いたものは自動で保存されます。間違えたら、Ctrl+Zで戻します。くわしくは、[場面ごとの使い方](https://illbouze1994.github.io/kaku/use.html)と[操作マニュアル](https://illbouze1994.github.io/kaku/manual.html)にあります。

## できること

**コマは、線を引くだけで割れます。** 吹き出し、縦書きのセリフ、トーン、集中線も、同じ紙の上で入れられます。

![コマを横切る線を引くと、コマが割れていく様子](images/koma.gif)

**線は、引いた後から直せます。** 曲げると、塗りも付いてきます。

![髪の線をつまんで曲げると、髪の色も一緒に動く様子](images/nuru.gif)

**同じ道具で、アニメーションも作れます。** 前と次の絵から、間の絵を作れます。

![人物の絵が、間の絵でつながって動く様子](images/ugoku.gif)

- **描き分ける:** 今の絵を残したまま、別の案を描けます。
- **取り込む:** クリスタ（.clip）、PSD、画像、PDFを入れられます。線画のスキャンは、直せる線に起こせます。
- **カメラや動画から線を読む:** 紙に描いている手元をカメラで写すか、描いている動画を入れると、線を描いた順に取り込めます。筆圧は読めません。
- **書き出す:** PNG、TIFF、PSD、PDF、EPUB、SVG、MP4、GIFなどにできます。
- **AIとつなぐ:** Claude DesktopなどのAIから、紙を見たり、線を描いたりできます。使わなければ、つながりません。
- **いっしょに描く:** 同じWi-Fiの2台で、同じ紙に描けます。インターネット越しは、まだお試しです。

## コアコンセプト

<!-- TODO -->

## 哲学的背景

<!-- TODO -->

## 使用条件

無料で、仕事にも使えます。描いたものは、すべて描いた人のものです。くわしくは[使用条件.txt](使用条件.txt)にあります。
ほかの人が作った部品の条件は、[NOTICE.md](NOTICE.md)、[kaku-LICENSES.txt](kaku-LICENSES.txt)、[kaku-model-LICENSES.txt](kaku-model-LICENSES.txt)にあります。

## 不具合を見つけたら

[Issues](https://github.com/illbouze1994/kaku/issues)に書いてください。だれでも読める所なので、名前や連絡先、見せたくない絵は載せないでください。
