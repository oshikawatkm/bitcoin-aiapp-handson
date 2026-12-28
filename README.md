# AIと始めるビットコインアプリ開発超入門講座

Tokyo Bitcoin Base で開催するハンズオン講座のトップページです。スライド・デモサイト・AIに渡すプロンプト・事前準備をまとめています。

- 日時：2026年12月29日（火）13:00–16:00
- 会場：Tokyo Bitcoin Base
- 講師：押川拓夢（[@Oskwtkm](https://x.com/Oskwtkm)）
- 公開ページ：https://oshikawatkm.github.io/bitcoin-aiapp-handson/
- スライド：https://oshikawatkm.github.io/bitcoin-aiapp-handson/slides/
- スライドのPDF（ダウンロード用）：[bitcoin-aiapp-handson-slides.pdf](https://github.com/oshikawatkm/bitcoin-aiapp-handson/raw/main/slides/bitcoin-aiapp-handson-slides.pdf)

## デモサイト

講座で作る2つのアプリの完成イメージです。どちらも画面の動きを見るためのモックで、本物のビットコインは動きません。

### ① ビットコインレジ（ハンズオン①）

- デモ：https://oshikawatkm.github.io/cafe3104-mock/
- Tokyo Bitcoin Base のカフェ「cafe3104」のレジです。メニューを選んで「Lightningで払う」を押すと、Lightning の invoice（QRコード）が出ます。払うと注文番号が表示されて完了します。
- 使う道具：Polar・Bitcoin Core・LND・BTCPay Server
- AIに渡すプロンプト：[prompts/cafe3104-register.txt](prompts/cafe3104-register.txt)

### ② ビットコインお年玉（ハンズオン②）

- デモ：https://oshikawatkm.github.io/otoshidama-mock/
- 9つのポチ袋から1つ選び、5回たたくと金額が決まります。1回だけ使える引き出しQR（LNURL-withdraw）で sats を受け取ります。
- 使う道具：Polar・LND・LNbits
- AIに渡すプロンプト：[prompts/otoshidama.txt](prompts/otoshidama.txt)

## 事前準備

当日すぐに手を動かせるよう、できれば事前に入れておいてください。

### 1. Docker

Polar はノードを Docker のコンテナで動かします。Docker には4GB以上のメモリを割り当ててください。

| 環境 | 入れるもの | インストール方法 |
|---|---|---|
| Mac | Docker Desktop | https://docs.docker.com/desktop/setup/install/mac-install/ |
| Windows | Docker Desktop（WSL 2） | https://docs.docker.com/desktop/setup/install/windows-install/ |
| Linux | Docker Engine（Linux では Docker Desktop ではなく Engine を入れる） | https://docs.docker.com/engine/install/ |

### 2. Polar

regtest の Bitcoin・Lightning ノードをクリックで立てるツールです。

- 公式サイト：https://lightningpolar.com/
- インストール方法（OSごとの説明）：https://github.com/jamaljsr/polar#readme
- ダウンロード（最新版）：https://github.com/jamaljsr/polar/releases/latest
  - Mac：`.dmg`
  - Windows：`.exe`
  - Linux：`.deb` / `.AppImage` / `.rpm`

### 3. 開発ツール

curl・jq・Python または Node.js・エディタ・AIツール（Claude Code など）

### 4. Blockstream app（ハンズオン②・時間に余裕があれば）

スマホのウォレットです。testnet3 で使います。

- iPhone：https://apps.apple.com/app/id1402243590
- Android：https://play.google.com/store/apps/details?id=com.greenaddress.greenbits_android_wallet

## ファイル

- `index.html`：トップページ（GitHub Pages で公開）
- `slides/`：スライド（`slides/index.html` を開く。→ / ← / スペースでページ送り、URL の `#10` でページ指定）
- `slides/bitcoin-aiapp-handson-slides.pdf`：スライドのPDF（全95ページ）
- `prompts/`：AIに渡すプロンプト（デモサイトの prompt.txt と同じ内容）
- `assets/`：アプリの画面画像
