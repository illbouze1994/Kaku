# 借りた考えと部品

ペンの点を1つずつ読む方法(`crates/kaku-app/src/pen.rs`)は、Sueの
`sue-winpen`と`wintab_pen.rs`を参考にして書き直したものです。

Sayn was here

## Sueの使用条件

The Sayn License

Copyright (c) 2026 Sayn

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

1. The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

2. Any distribution, modification, or project incorporating this Software must
include the exact string "Sayn was here" in at least one file.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## 原稿の取り込みで使う部品

`crates/kaku-import`は、次の公開されている部品を使います。

- `csp-format`(MIT)。クリスタの`.clip`の並びを解きます。
- `effectcraft-psd`(MITまたはApache-2.0)。PSDとPSBのレイヤーの一覧を解きます。
- `hayro-interpret`(MITまたはApache-2.0)。PDF互換の`.ai`とPDFを解きます。
- `i_overlay`、`moxcms`、`flate2`、`png`、`rayon`。形の合成、色の決まり、圧縮、画像、並べて動かすことに使います。

ベクター線の点とブラシの値の意味は、`csp-format`の説明書と、`clipvec`(MIT)が公開している
ファイルの観察の記録を参考にしました。CELSYSの製品のプログラムや素材は使っていません。

### MITの使用条件

Copyright (c) 2026 nanikasheila(csp-format)
Copyright (c) 2026 nekomimianko(clipvec)
Copyright (c) The Hayro Authors(hayro-interpret)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## 資料の窓で使う部品

`crates/kaku-refs`は、次の公開されている部品を使います。使用条件は、上のMITと同じです。

- `hayro`(MITまたはApache-2.0)。PDFのページを絵にします。
- `zune-jpeg`、`zune-core`(MIT、Apache-2.0またはZlib)。JPEGを読みます。
- `jpeg-encoder`(MITまたはApache-2.0、とIJG)。JPEGを作ります。
- `memmap2`(MITまたはApache-2.0)。大きなPDFを、要る所だけ読みます。
- `TEED`(MIT、Copyright (c) 2022 Xavier Soria Poma)。「線だけ」で、線のある所を見つける重みです。
  作者が公開している重み(`checkpoints/BIPED/5/5_model.pth`)を、並べ替えて`teed/重み.bin`に入れました。
  学習に使われた写真集BIPEDは非商用ですが、Kakuには入っていません。作者は、重みの商用利用を認めています。

This software is based in part on the work of the Independent JPEG Group.

## 声を聞く部品

- `earshot`(MITまたはApache-2.0)。話している所を見分けます。
- `opus-pure`(BSD-3-Clause)。独り言を小さく残します。
- `symphonia`(MPL-2.0)。音楽のファイル(MP3、M4A、FLACなど)を読みます。手を入れずに使っています。
  元のプログラムは https://github.com/pdeljanov/Symphonia にあります。
- 言葉の聞き取りは、`声`のフォルダに置く別のプログラム`haas-gguf`(Apache-2.0、中の`ggml`はMIT)と、聞き取りの重み`Haas-ja-v1.5`(Apache-2.0)が行います。
  Kakuの中には入っていません。使用条件は`声`のフォルダの`LICENSES.txt`にあります。

## スマートフォンをつなぐ部品

- `qrcodegen`(MIT、Copyright (c) Project Nayuki)。カメラで読む模様を作ります。

## 部品の使用条件の全文

`kaku.exe`と`kaku-find.exe`に入っているすべての部品の使用条件は`kaku-LICENSES.txt`に、
`kaku-model.exe`の分は`kaku-model-LICENSES.txt`にあります。配るときは、一緒に置いてください。

## 紹介に使った絵

紹介ページ(`docs/`)とREADMEの録画には、保護期間が終わった次の絵と映像を使っています。絵はKakuで線を取り込み、蛙と兎には色を足しました。踊りの映像と「リトル・ニモ」は、Kakuで上からなぞりました。

- チャールズ・ダナ・ギブソン(Charles Dana Gibson、1867-1944)「The Eternal Question」1903年ごろ
- 作者不詳「鳥獣人物戯画」甲巻、12-13世紀。写真は https://commons.wikimedia.org/wiki/File:Chouju_sumou.jpg
- ウィリアム・K・L・ディクソン(William K. L. Dickson、1860-1935)、ウィリアム・ハイス(William Heise、1847ごろ-1910)「Annabelle Serpentine Dance」1895年。映像は https://commons.wikimedia.org/wiki/File:Serpentine_Dance_(1895)_-_yt.webm
- ウィンザー・マッケイ(Winsor McCay、1870ごろ-1934)「Little Nemo in Slumberland」1908年7月26日。絵は https://commons.wikimedia.org/wiki/File:Little_Nemo_Walking_Bed_detail.jpg

独り言の録画の声は、VOICEVOX:玄野武宏 です。
