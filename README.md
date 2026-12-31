<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo-white.svg">
    <img src="images/logo-black.svg" alt="Kaku" width="320">
  </picture>
</p>

<p align="center">線を1本ずつ残す、漫画とアニメーションのための描画ソフト。</p>

<p align="center">
  <b>ダウンロードは準備中です</b>（最後の試験をしています）　|　
  <a href="https://illbouze1994.github.io/Kaku/">紹介のページ</a>　|　
  <a href="https://github.com/sponsors/illbouze1994">応援する</a>　|　
  <a href="README.en.md">English</a>
</p>

![Kakuの画面。左に紙、右に鉛筆やペンなどの道具が並ぶ](images/screen.png)

## 使い方

**開く**

1. ZIPを右クリックし、「すべて展開」を選びます。
2. 「Kaku」フォルダの `kaku.exe` を開きます。
3. 「WindowsによってPCが保護されました」と出たら、「詳細情報」、「実行」の順に押します。

**MacとLinuxで開く（お試し）**

- **Mac:** `Kaku-mac.zip` を開き、`Kaku.app` を「アプリケーション」へ移して開きます。止められたら、システム設定の「プライバシーとセキュリティ」で「このまま開く」を押します。
- **Ubuntu、Debian:** `sudo apt install ./kaku-amd64.deb`
- **Arch、CachyOS:** `sudo pacman -U ./kaku-x86_64.pkg.tar.zst`
- **そのほかのLinux:** `Kaku-linux-x86_64.tar.gz` を展開し、中の `入れる.sh` を動かします。

AIの絵探しと声の指示には `Kaku-models.tar`、動画には `ffmpeg` も要ります。入れ方は、リリースのページにあります。

**描く**

1. 「コマ」を持って紙をクリックし、コマを横切る線を引くと、コマが割れます。
2. 「Gペン」で、コマの中に描きます。
3. 「吹き出し」を斜めに引き、「文字」で吹き出しをクリックして、セリフを打ちます。
4. 「道具箱」の「書き出す」で、画像や本の形にします。

描いたものは自動で保存されます。間違えたら、Ctrl+Zで戻します。くわしくは、[場面ごとの使い方](https://illbouze1994.github.io/Kaku/use.html)と[操作マニュアル](https://illbouze1994.github.io/Kaku/manual.html)にあります。

## できること

**コマは、線を引くだけで割れます。** 吹き出し、縦書きのセリフ、トーン、集中線も、同じ紙の上で入れられます。

![コマを横切る線を引くと、コマが割れていく様子](images/koma.gif)

**紙に描いた絵の写真が、直せる線になります。** 「取り込む」の窓へ落とすだけです。入った線は、つまんで曲げられます。

![絵巻の写真が線に変わり、蛙の腹の線をつまんで太らせる様子](images/sen.gif)

**1枚の絵のまま、動かせます。** 絵にピンを留めて引くか、髪に「なびく」を掛けます。間の絵は、自分で描いても、AIに描かせても、前と次の絵から起こしてもかまいません。できた絵は、線を1本ずつ直せます。

![ピンを留めた蛙が、兎を投げ上げる様子](images/ugoku.gif)

![ペン画の横顔の、髪だけがなびく様子](images/kaze.gif)

- **描き分ける:** 今の絵を残したまま、別の案を描けます。
- **取り込む:** クリスタ（.clip）、PSD、画像、PDFを入れられます。線画のスキャンは、直せる線に起こせます。
- **カメラや動画から線を読む:** 紙に描いている手元をカメラで写すか、描いている動画を入れると、線を描いた順に取り込めます。
- **書き出す:** PNG、TIFF、PSD、PDF、EPUB、SVG、MP4、GIFなどにできます。MP4には、別に `ffmpeg` が要ります。
- **AIとつなぐ:** Claude DesktopなどのAIから、紙を見たり、線を描いたりできます。使うかどうかも、どの線を残すかも、決めるのは描く人です。
- **いっしょに描く:** 同じWi-Fiでも、離れた場所でも、同じ紙に2人で描けます。離れているときは、招待の文字を送ってつなぎます。

## コアコンセプト

ひとが絵を描くとき、実際にしていることは「線を描く」ことです。それはその結果が絵画になるか、漫画になるか、アニメになるかに関係ありません。

そこで、鉛筆が一本あれば何でもできると思えるようなソフトを作ることにしました。描く人が、描くことと物語に集中できること。そして、完成した絵だけでなく、そこに至る過程も残せること。この二つがKakuの出発点です。

## 哲学的背景

ソフトウェアも哲学の表明です。

Kakuの根本にあるのは「線を基本単位」としてもつことです。これはフランスの哲学者ジャック・デリダのエクリチュール論を参照しています。そのうえでこの線にたいして、日本の哲学者の東浩紀が論じた「訂正可能性」の議論を導入することにしました。

Kakuにおいて、線を直すとき、元の線そのものが変わるのではありません。よく似た別の線が、新しく書き足されるだけです。前の線は残ります。

全文は、[なぜKakuを作ったか](https://illbouze1994.github.io/Kaku/why.html)にあります。

## 使用条件

無料で、仕事にも使えます。描いたものは、すべて描いた人のものです。くわしくは[使用条件.txt](使用条件.txt)にあります。
ほかの人が作った部品の条件は、[NOTICE.md](NOTICE.md)、[kaku-LICENSES.txt](kaku-LICENSES.txt)、[kaku-model-LICENSES.txt](kaku-model-LICENSES.txt)にあります。

## 仕事で使うとき

商業の作品で使ったときは、Kakuのロゴ（[黒](images/logo-black.svg)、[白](images/logo-white.svg)）を載せてもらえるとうれしいです。強制ではありません。

作品や現場に合わせた細かいカスタマイズの相談は、[illbouze@bridges-association.jp](mailto:illbouze@bridges-association.jp) へどうぞ。

## 応援する

Kakuを気に入ったら、[GitHub Sponsors](https://github.com/sponsors/illbouze1994)から開発を応援できます。

## 不具合を見つけたら

[Issues](https://github.com/illbouze1994/Kaku/issues)に書いてください。だれでも読める所です。
