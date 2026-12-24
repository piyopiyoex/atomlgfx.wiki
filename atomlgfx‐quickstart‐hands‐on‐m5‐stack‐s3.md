## はじめに

AtomLGFX は、組み込み機器向けのグラフィックスライブラリである LovyanGFX を、AtomVM 上の Elixir から利用するためのライブラリです。

今回は、M5Stack CoreS3 を使い、カスタム AtomVM ファームウェアの構築から、LCD への描画、アニメーション、タッチ入力までを体験します。

本ハンズオンは、以下の2つのパートで構成されています。

- **Part 1 — 体験する**：開発環境を準備し、サンプルアプリケーションを実機で動かす。
- **Part 2 — 仕組みを理解する**：ファームウェアの構成や、Elixir から LCD に描画するまでの仕組みを学ぶ。

まずは実際に動かし、その後で内部の仕組みを見ていきます。

![715474393-f2e5db7d-2a52-4fb7-b34b-e3689d4b3f2a.gif](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/82804/1c7e0d69-d136-42ce-98a2-1016f0919643.gif)

## 使用するハードウェア

本ハンズオンでは、ESP32-S3、LCD、タッチスクリーンが一体化された M5Stack CoreS3 を使用します。追加の配線は不要です。

### 必要なもの

- M5Stack CoreS3
- USB Type-C ケーブル（データ通信対応）
- 開発用 PC

### CoreS3 の主な仕様

| 項目 | 仕様 |
|---|---|
| MCU | ESP32-S3 |
| Flash | 16 MB |
| LCD | ILI9342C（320 × 240 ピクセル、SPI） |
| タッチ | FT6336U（I2C） |

### ハードウェアの構成

![atomlgfx-hardware.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/82804/383b258d-0201-4b47-9f7c-11efceb03493.png)

開発用 PC と CoreS3 を USB で接続し、ファームウェアやアプリケーションの書き込み、実行時のログ確認を行います。

LCD やタッチスクリーンの制御は AtomLGFX が担うため、Elixir 側では描画や入力処理に集中できます。

参考：[M5Stack CoreS3 — 公式ドキュメント](https://docs.m5stack.com/en/core/CoreS3)

---

## Part 1 — 体験する

まずは開発環境を準備し、M5Stack CoreS3 上で Elixir のサンプルアプリケーションを動かしてみましょう。

### 開発環境を準備する

#### 必要なツール

以下のツールを事前にインストールしておきます。

| ツール | 用途 |
|---|---|
| [Git](https://git-scm.com/) | ソースコードの取得 |
| [Elixir / Erlang/OTP](https://elixir-lang.org/install.html) | Elixir アプリケーションの開発 |
| [EIM（CLI 版）](https://github.com/espressif/idf-im-ui) | ESP-IDF のインストール・管理 |
| [just](https://github.com/casey/just) | 開発タスクの実行 |
| [esptool](https://github.com/espressif/esptool) | ESP32 への書き込み |
| [tio](https://github.com/tio/tio) | シリアル通信・ログ確認 |

ESP-IDF のビルドに必要なシステムパッケージについては、[ESP-IDF 公式ドキュメント](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/get-started/) を参照してください。

なお、現行の ExAtomVM では `esptool.py` コマンドを使用するため、このコマンドも利用可能な状態にしておきます。

#### リポジトリを取得する

```bash
git clone --recursive https://github.com/piyopiyoex/atomlgfx.git
cd atomlgfx
```

LovyanGFX は Git submodule として管理されているため、`--recursive` を指定します。

#### セットアップする

```bash
just setup
```

このコマンドで以下の準備を行います。

- Hex・Rebar のセットアップ
- ESP-IDF v5.5.4 の準備
- Git submodule の取得
- Elixir ライブラリ・サンプル・ドキュメントの依存関係の取得

利用可能な ESP-IDF v5.5.4 の環境が既にある場合は、それを再利用します。

#### CoreS3 を接続する

CoreS3 を USB ケーブルで開発用 PC に接続し、シリアルポートを確認します。

Linux の場合：

```bash
ls /dev/ttyACM*
```

macOS の場合：

```bash
ls /dev/cu.usbmodem*
```

デフォルトのシリアルポートは `/dev/ttyACM0` です。

異なるポートを使用する場合は、環境変数 `ATOMLGFX_PORT` で指定します。

```bash
export ATOMLGFX_PORT=/dev/cu.usbmodemXXXX
```

実際に検出されたポート名に置き換えてください。

#### 開発環境を確認する

```bash
just info
```

ESP-IDF のバージョンや AtomVM の構築に使用する設定を確認できます。

主な確認項目は以下のとおりです。

```text
target:      esp32s3
eim_version: 5.5.4
idf_ok:      yes
```

これでカスタム AtomVM ファームウェアを構築する準備ができました。

![setup-flow.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/82804/cfe9dca5-d050-41b5-ae5d-1bad3b47ab3c.png)

### カスタム AtomVM ファームウェアを構築する

AtomLGFX を利用するには、LovyanGFX と AtomLGFX のネイティブコードを組み込んだ AtomVM ファームウェアが必要です。

今回は、CoreS3 向けのファームウェアをソースコードから構築します。

#### ファームウェアを構築・書き込みする

```bash
just install-cores3-firmware
```

このコマンドで以下の処理を行います。

- AtomVM のソースコードの取得
- AtomLGFX のネイティブコンポーネントの組み込み
- CoreS3 向けのビルド設定
- ESP-IDF によるファームウェアの構築
- CoreS3 への書き込み

初回のビルドには数分以上かかります。開発用 PC の性能やネットワーク環境によって所要時間は異なります。

> この操作により、CoreS3 に書き込まれている既存のファームウェアが上書きされます。

#### 書き込み結果を確認する

以下のようなメッセージが表示されれば、書き込みは成功です。

```text
Hash of data verified.
Hard resetting via RTS pin...
```

AtomVM や AtomLGFX のネイティブコードに変更がなければ、カスタムファームウェアの構築は最初の一度だけで十分です。

以降、Elixir アプリケーションを変更するたびに AtomVM ファームウェアを再構築する必要はありません。

![firmware-build-flow.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/82804/248ab8b8-2d47-4c59-9605-000b80436af9.png)

### Hello World を動かす

CoreS3 に Elixir アプリケーションを書き込み、LCD に文字を表示してみましょう。

#### アプリケーションを書き込む

```bash
just hello
```

このコマンドで、`examples/hello_world/` にある Elixir アプリケーションをビルドし、CoreS3 に書き込みます。

先ほど書き込んだカスタム AtomVM ファームウェアはそのまま利用します。

LCD に白い文字で `Hello World!` と表示されれば成功です。

#### 実行時のログを確認する

```bash
just monitor
```

必要に応じて CoreS3 のリセットボタンを押してください。

以下のようなログが表示されます。

```text
Starting application...
...
hello_world: draw complete
Return value: ok
```

Hello World は一度描画して終了するアプリケーションです。
実行終了後、AtomVM がスリープ状態になるのは正常な動作です。

ログの確認を終了するには、`Ctrl + T` に続けて `Q` を押します。

#### ソースコードを確認する

`examples/hello_world/lib/sample_app.ex` を開いてみましょう。

描画処理は `start/0` に記述されています。

```elixir
def start do
  :ok = LGFX.init(@display_options)
  :ok = LGFX.set_rotation(1)

  :ok =
    LGFX.render([
      {:fill_screen, :black},
      {:set_font, :ascii},
      {:set_text_color, :white},
      {:draw_string, "Hello World!", 16, 16}
    ])

  IO.puts("hello_world: draw complete")
end
```

主な処理は以下のとおりです。

| 処理 | 内容 |
|---|---|
| `LGFX.init/1` | LCD などの初期化 |
| `LGFX.set_rotation/1` | 画面の向きを設定 |
| `LGFX.render/1` | 描画コマンドをまとめて実行 |
| `IO.puts/1` | シリアルコンソールにログを出力 |

Elixir のタプルとリストを使って描画内容を記述できるのが、AtomLGFX の特徴の一つです。

#### 画面の座標系

CoreS3 の画面を横向きにすると、描画領域は 320 × 240 ピクセルになります。

画面の左上を原点 `(0, 0)` とし、右方向に X 座標、下方向に Y 座標が増加します。

今回のコードでは、黒い背景の上に、座標 `(16, 16)` から白い文字を描画しています。

![Hello World の描画イメージ](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/82804/7dd09eda-4ca8-4605-8903-48fd3c547d31.png)

### Hello World を改造する

Hello World のソースコードを変更し、文字や図形を描画してみましょう。

#### ソースコードを変更する

`examples/hello_world/lib/sample_app.ex` の `start/0` を以下のように変更します。

```elixir
def start do
  :ok = LGFX.init(@display_options)
  :ok = LGFX.set_rotation(1)

  :ok =
    LGFX.render([
      {:fill_screen, :black},
      {:set_font, :ascii},
      {:set_text_color, :white},
      {:draw_string, "Hello CoreS3!", 16, 16},
      {:fill_rect, 16, 64, 120, 48, :red},
      {:fill_circle, 220, 88, 24, :yellow}
    ])

  IO.puts("hello_world: draw complete")
end
```

#### アプリケーションを書き込む

```bash
just hello
```

LCD に文字、赤い長方形、黄色い円が表示されます。

AtomVM ファームウェアを再構築する必要はありません。
Elixir アプリケーションだけを書き換えています。

#### 描画コマンドを理解する

今回使用した主な描画コマンドは以下のとおりです。

| コマンド | 引数 |
|---|---|
| `:draw_string` | 文字列、x、y |
| `:fill_rect` | 左上の x、左上の y、幅、高さ、色 |
| `:fill_circle` | 中心の x、中心の y、半径、色 |

長方形は左上の座標を、円は中心の座標を指定します。

![LCD の座標系と図形描画](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/82804/40cc9701-a02f-4fc8-9c7f-beca3f8d5be2.png)

#### 自由に改造してみる

描画コマンドの引数を変更し、画面の変化を確認してみましょう。

- 表示する文字列を変更する。
- 背景色や図形の色を変更する。
- 図形の位置や大きさを変更する。
- 描画コマンドを追加する。

変更するたびに `just hello` を実行します。

![Elixir アプリケーションの開発サイクル](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/82804/9c9b2ea1-1403-4cf3-99f8-5fbab54dab90.png)

利用できる描画コマンドについては、[AtomLGFX のドキュメント](https://github.com/piyopiyoex/atomlgfx/tree/main/docs) を参照してください。

### Face デモを動かす

Face デモは、目や口の動き、表情の変化、タッチ入力への反応を表現するアニメーションアプリケーションです。

![Face デモのアニメーションとタッチ入力](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/82804/01aaf38c-3c88-48db-a8aa-e264162946b7.png)

#### アプリケーションを書き込む

```bash
just flash-app face
```

LCD に顔のアニメーションが表示されます。

#### アニメーションとタッチ入力を体験する

以下の動作を確認してみましょう。

- 自動的にまばたきする。
- 時間の経過とともに表情が変化する。
- 画面をタッチすると、タッチした方向に視線が移動する。
- 画面をタッチすると口が開き、指を離すと閉じる。

Hello World とは異なり、Face デモは入力処理、状態の更新、描画を繰り返し実行するアプリケーションです。

![静的な描画と動的な描画の違い](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/82804/5d200fbd-215e-4141-83e0-7842bdd4cb31.png)

#### 実行時のログを確認する

```bash
just monitor
```

以下のようなログが定期的に出力されます。

```text
Expression: Happy
face stats frame=120 touch_ms=5 draw_ms=96 touched=false touch_mode=:screen
```

| 項目 | 内容 |
|---|---|
| `frame` | 描画したフレーム数 |
| `touch_ms` | タッチ入力の処理時間（ms） |
| `draw_ms` | 描画処理時間（ms） |
| `touched` | タッチの検出状態 |

画面に数秒間触れたままにして、`touched` が `true` になることを確認してみましょう。

ログの確認を終了するには、`Ctrl + T` に続けて `Q` を押します。

#### ソースコード

Face デモの主な実装は以下のファイルにあります。

`examples/elixir/lib/sample_app/face.ex`

### Part 1 のまとめ

ここまでに、以下のことを体験しました。

- 開発環境のセットアップ
- カスタム AtomVM ファームウェアの構築
- Elixir アプリケーションのビルドと書き込み
- 文字や図形の描画
- アニメーションとタッチ入力

AtomLGFX では、文字や図形、画像の描画に加え、Sprite を利用した描画やタッチ入力など、さまざまな機能を利用できます。

![atomlgfx-features.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/82804/7aed7bc0-2e84-40ea-8886-779c17fe9ade.png)

カスタム AtomVM ファームウェアを一度構築すれば、以降は Elixir アプリケーションの変更と書き込みを繰り返すことで開発を進められます。

Part 2 では、`just` コマンドの裏側で何が行われているのか、Elixir のコードがどのように LCD の描画につながるのかを見ていきます。

---

## Part 2 — 仕組みを理解する

Part 1 では、カスタム AtomVM ファームウェアを構築し、Elixir アプリケーションを実機で動かしました。

Part 2 では、開発ツールの役割、ファームウェアの構成、Elixir アプリケーションのビルド、LCD への描画の仕組みを順番に見ていきます。

### Justfile の役割を理解する

これまで使用してきた `just setup` や `just hello` などの開発タスクは、リポジトリ直下の `Justfile` に定義されています。

[just](https://github.com/casey/just) は、複数のコマンドや処理をまとめて実行するためのコマンドランナーです。

#### 利用できるタスクを確認する

```bash
just --list
```

主なタスクは以下のとおりです。

| タスク | 内容 |
|---|---|
| `just setup` | 開発環境のセットアップ |
| `just info` | 開発環境・ビルド設定の確認 |
| `just install-cores3-firmware` | CoreS3 向けファームウェアの構築・書き込み |
| `just build-hello` | Hello World のビルドのみ |
| `just hello` | Hello World のビルド・書き込み |
| `just flash-app face` | Face デモのビルド・書き込み |
| `just monitor` | シリアルコンソールの起動 |

#### タスクの内部処理を確認する

`just --show` を使うと、各タスクに定義されている処理を確認できます。

```bash
just --show setup
just --show install-cores3-firmware
just --show hello
just --show flash-app
just --show monitor
```

例えば、`just hello` では Mix を使ってアプリケーションのビルドと書き込みを行い、`just monitor` では tio を使ってシリアルコンソールに接続します。

#### 各開発ツールの役割

![atomlgfx-justfile-tools.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/82804/4919c73c-bf6a-4d26-9538-99ba6ed3afd6.png)

| ツール | 役割 |
|---|---|
| just | 開発タスクの実行 |
| EIM | ESP-IDF の管理 |
| ESP-IDF / CMake | ネイティブファームウェアの構築 |
| Mix | Elixir プロジェクトの管理・コンパイル |
| ExAtomVM | AVM ファイルの生成・書き込みのための Mix タスク |
| esptool | ESP32 のフラッシュメモリへの書き込み |
| tio | シリアル通信・ログ確認 |

just 自体がファームウェアを構築したり、Elixir をコンパイルしたりするわけではありません。

それぞれのツールを組み合わせ、開発者が少ないコマンドで操作できるようにしています。

### カスタム AtomVM ファームウェアの構造を理解する

AtomLGFX は、Elixir で実装されたライブラリ部分と、C/C++ で実装されたネイティブ部分で構成されています。

ネイティブ部分は AtomVM に組み込まれ、LovyanGFX を通じて LCD やタッチスクリーンを制御します。

![atomlgfx-architecture.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/82804/91c363aa-a6e3-4a54-a747-1234fc468c3d.png)

#### ビルド環境を確認する

```bash
just info
just component-status
git submodule status native/third_party/LovyanGFX
```

今回の検証環境は以下のとおりです。

| 項目 | 値 |
|---|---|
| AtomVM | 0.7.0-beta.0+git.e2cacc99 |
| ESP-IDF | v5.5.4 |
| LovyanGFX | Git revision `6b09d5c3` |
| ターゲット | ESP32-S3 |

AtomVM の Git リビジョン、ESP-IDF のバージョン、LovyanGFX の Git リビジョンを固定することで、ビルド環境の再現性を高めています。

#### ネイティブコンポーネントの構成

AtomLGFX の主なディレクトリ構成は以下のとおりです。

```text
atomlgfx/
├── lib/                        # Elixir API
├── native/
│   ├── CMakeLists.txt          # コンポーネント定義
│   ├── sdkconfig.defaults      # ビルド設定
│   ├── include/                # ヘッダーファイル
│   ├── src/                    # C/C++ 実装
│   └── third_party/
│       └── LovyanGFX/          # Git submodule
├── examples/                   # サンプルアプリケーション
├── tools/                      # 開発用スクリプト
└── Justfile                    # 開発タスク
```

`native/` は、AtomVM の ESP-IDF コンポーネントディレクトリからシンボリックリンクで参照されます。

これにより、AtomVM 本体とは独立して AtomLGFX のソースコードを管理できます。

![atomlgfx-component-integration.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/82804/a585707b-32e5-471e-8f55-020153f27ecf.png)

#### ファームウェアの構築と書き込み

ファームウェアの構築と書き込みは、別々の処理です。

```bash
just --show build-firmware
just --show flash-firmware
just --show install-firmware
```

| タスク | 内容 |
|---|---|
| `build-firmware` | ファームウェアの構築 |
| `flash-firmware` | 構築済みファームウェアの書き込み |
| `install-firmware` | 構築と書き込みの両方 |

ここでは汎用タスクの内部処理を確認しています。

CoreS3 向けのファームウェアを再構築・書き込みする場合は、Part 1 で使用した `just install-cores3-firmware` を利用します。

#### ビルド成果物を確認する

デフォルトの構成では、以下のディレクトリにビルド成果物が生成されます。

```bash
BUILD_DIR="$HOME/atomvm/AtomVM-atomlgfx/src/platforms/esp32/build"

ls -lh "$BUILD_DIR/atomvm-esp32.bin"
cat "$BUILD_DIR/flasher_args.json"
```

環境によってパスが異なる場合は、`just info` の `platform_build_dir` を参照してください。

| ファイル | 内容 |
|---|---|
| `atomvm-esp32.bin` | AtomVM や AtomLGFX のネイティブコードなどを含むバイナリ |
| `flasher_args.json` | フラッシュメモリへの書き込み位置や書き込み設定 |

#### フラッシュメモリの構成

今回の構成では、主なファイルは以下のアドレスに配置されます。

| アドレス | 内容 |
|---|---|
| `0x000000` | ブートローダー |
| `0x008000` | パーティションテーブル |
| `0x010000` | AtomVM のネイティブファームウェア |
| `0x1D0000` | 起動用 AVM（boot.avm） |
| `0x250000` | アプリケーション用 AVM（main.avm） |

![atomlgfx-flash-layout.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/82804/3dbc5415-d4dd-4500-b823-0179fc9eb0f3.png)

AtomVM のネイティブファームウェアと Elixir アプリケーションは、異なる領域に配置されています。

そのため、Elixir アプリケーションを変更するだけであれば、通常はファームウェアを再構築する必要がありません。

なお、上図は主要な領域を示したものであり、すべてのパーティションを表しているわけではありません。

### Elixir から AVM への変換を理解する

AtomVM 上で Elixir アプリケーションを実行するには、Elixir のソースコードをコンパイルし、AVM ファイルにまとめる必要があります。

AtomLGFX のサンプルでは、[ExAtomVM](https://github.com/atomvm/ExAtomVM) が提供する Mix タスクを利用しています。

#### Mix プロジェクトの設定を確認する

```bash
cat examples/hello_world/mix.exs
```

AtomVM に関係する主な設定は以下のとおりです。

```elixir
atomvm: [start: SampleApp, flash_offset: 0x250000],
deps: [
  {:atomlgfx, path: "../.."},
  {:exatomvm, github: "atomvm/ExAtomVM"}
]
```

| 設定 | 内容 |
|---|---|
| `start: SampleApp` | アプリケーションの起動モジュール |
| `flash_offset: 0x250000` | フラッシュメモリ上の書き込み位置 |
| `atomlgfx` | 描画やタッチ入力のためのライブラリ |
| `exatomvm` | AtomVM 向けの開発用 Mix タスク |

AtomVM はアプリケーションの起動時に `SampleApp.start/0` を実行します。

#### アプリケーションをビルドする

これまでは `just hello` でビルドと書き込みをまとめて行ってきました。

今回はビルドだけを実行します。

```bash
just build-hello
```

この操作では CoreS3 への書き込みは行いません。

タスクの内部処理も確認してみましょう。

```bash
just --show build-hello
```

内部では `mix atomvm.packbeam` が実行され、コンパイルされた BEAM ファイルなどが AVM ファイルにまとめられます。

#### ビルド成果物を確認する

生成された BEAM ファイルと AVM ファイルを確認します。

```bash
find examples/hello_world/_build -name 'Elixir.SampleApp.beam'
ls -lh examples/hello_world/hello_world.avm
```

| 拡張子 | 内容 |
|---|---|
| `.ex` | Elixir のソースコード |
| `.beam` | コンパイルされた BEAM バイトコード |
| `.avm` | AtomVM 向けに BEAM ファイルなどをまとめたファイル |

AVM ファイルには、アプリケーションや依存ライブラリの BEAM ファイルなどが格納されます。

![Elixir から AVM への変換](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/82804/c548a82b-3b55-4676-8379-01e883d4cc32.png)

#### アプリケーションを書き込む

```bash
just hello
```

このコマンドでアプリケーションをビルドし、生成された AVM ファイルを CoreS3 のフラッシュメモリ上の `0x250000` に書き込みます。

AtomVM はこの領域からアプリケーションを読み込み、実行します。

#### 2 種類のビルドの違い

ネイティブファームウェアと Elixir アプリケーションでは、使用するツールや生成されるファイルが異なります。

![ファームウェアとアプリケーションのビルドの違い](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/82804/10234eb2-3fd0-4b51-8ab0-7ed44ba0804a.png)

このように、ネイティブファームウェアと Elixir アプリケーションは独立してビルド・書き込みできます。

### Elixir から LCD までの描画経路を理解する

ここまで、Elixir アプリケーションが AtomVM 上で実行される仕組みを見てきました。

次に、Elixir の描画コマンドがどのように LCD に届くのかを確認します。

#### 描画処理の流れ

例えば、赤い長方形を描画する以下のコードを考えます。

```elixir
LGFX.render([
  {:fill_rect, 16, 64, 120, 48, :red}
])
```

この描画コマンドは、Elixir 側でバイナリ形式に変換され、NIF を介してネイティブコードに渡されます。

ネイティブ側では LovyanGFX の描画処理が呼び出され、SPI 経由で LCD に描画内容が送られます。

![atomlgfx-render-flow.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/82804/ae11df91-f17a-4498-8f75-f9de593b379f.png)

#### NIF の役割

NIF（Native Implemented Function）は、Elixir や Erlang からネイティブコードを呼び出すための仕組みです。

AtomLGFX では、NIF を介して C/C++ で実装された描画処理を呼び出しています。

![atomlgfx-nif.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/82804/4c931a8d-7dcd-4aaa-801a-4fa136b10c14.png)

AtomLGFX の Elixir 側の NIF 関数には、対応するネイティブ実装が利用できない場合に `:nif_not_loaded` を返す実装があります。

カスタム AtomVM では、ファームウェアに組み込まれたネイティブ関数が呼び出されます。

これが、AtomLGFX を利用するためにカスタム AtomVM ファームウェアが必要となる理由です。

#### バッチ描画の仕組み

`LGFX.render/1` には、複数の描画コマンドをまとめて渡すことができます。

```elixir
LGFX.render([
  {:fill_screen, :black},
  {:set_text_color, :white},
  {:draw_string, "Hello!", 16, 16},
  {:fill_rect, 16, 64, 120, 48, :red},
  {:fill_circle, 220, 88, 24, :yellow}
])
```

Elixir 側では、描画コマンドを正規化し、一つのバイナリにまとめます。

ネイティブ側では、そのバイナリを解析し、対応する描画処理を順番に実行します。

![atomlgfx-batch-rendering.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/82804/a4d11810-d47a-4f2d-a2d5-c95fff22e4c2.png)

複数の描画コマンドを一度の描画用 NIF 呼び出しにまとめることで、Elixir とネイティブコードの境界をまたぐ回数を減らせます。

デフォルトでは、空でないコマンド列の末尾に `:display` がなければ自動的に追加されます。`LGFX.render/2` で `display: false` を指定すると、この自動追加を無効にできます。

なお、バッチ描画は非同期の描画キューではなく、ネイティブ側でコマンドを順番に実行する同期的な処理です。

#### ソースコードを確認する

実装の詳細に興味がある場合は、以下のファイルを参照してください。

| ファイル | 役割 |
|---|---|
| `lib/atom_lgfx.ex` | 公開 API |
| `lib/atom_lgfx/facade.ex` | 描画コマンドの準備・状態確認 |
| `lib/atom_lgfx/command.ex` | 描画コマンドの正規化 |
| `lib/atom_lgfx/render_batch.ex` | 描画コマンドのエンコード処理 |
| `lib/atom_lgfx/render_batch/encoder.ex` | バイナリへの変換 |
| `lib/atom_lgfx/native.ex` | Elixir 側の NIF 定義 |
| `native/include/atom_lgfx/nif.inc` | ネイティブ側の NIF 実装 |
| `native/src/render_batch.cpp` | 描画コマンドの解析・実行 |
| `native/src/device/primitives.cpp` | LovyanGFX への橋渡し |

例えば、長方形の描画処理は以下のコマンドで追跡できます。

```bash
grep -n 'def render' lib/atom_lgfx.ex

grep -n 'render_common' \
  lib/atom_lgfx/facade.ex \
  lib/atom_lgfx/native.ex \
  native/include/atom_lgfx/nif.inc

grep -n 'LGFX_OP_fillRect' native/src/render_batch.cpp

grep -n 'fillRect' native/src/device/primitives.cpp
```

すべての実装を理解する必要はありません。Elixir API から NIF、LovyanGFX へと処理がつながっていることを確認できれば十分です。

ここでは公開 API の `LGFX.render/1` を例にしています。Face デモなどで使用されているハンドルベースの API は、一部異なる内部経路を通ります。

### Part 2 のまとめ

ここまでに、以下の仕組みを見てきました。

- Justfile による開発タスクの管理
- カスタム AtomVM ファームウェアの構成
- Elixir アプリケーションのコンパイルと AVM ファイルの生成
- NIF を介したネイティブコードの呼び出し
- LovyanGFX による LCD への描画

AtomLGFX を利用することで、ハードウェアに近い処理はネイティブ側に任せながら、アプリケーションのロジックを Elixir で記述できます。

---

## トラブルシューティング

| 症状 | 確認事項 |
|---|---|
| USB ポートが見つからない | データ通信対応ケーブル、実際のデバイス名、アクセス権限 |
| 書き込み時に接続できない | モニターを終了、USB 接続、必要に応じて CoreS3 の公式ダウンロードモード手順を確認 |
| ESP-IDF が見つからない | `eim list`、`just setup-idf`、`just info` |
| `:nif_not_loaded` | 通常の BEAM で実行していないか、カスタム AtomVM ファームウェアを書き込んだか |
| LCD に何も表示されない | CoreS3 向けファームウェア、ボード設定、画面の向き、初期化ログ |
| タッチが反応しない | FT6336U の初期化ログ、Face デモの `touched` の値、実機操作 |
| モニターに何も表示されない | シリアルポート、通信速度（115200 baud）、接続後のリセット |

### 既知の警告

今回の検証環境では、以下の警告やメッセージが表示される場合がありました。

| 警告・メッセージ | 内容 |
|---|---|
| `esptool.py`、`write_flash`、`--flash_mode` などの非推奨警告 | ExAtomVM の外部 CLI 経路が旧表記を使用しています。esptool v5.7.0 で書き込みは成功しています。 |
| `i2c: This driver is an old driver` | AtomVM と基板制御との互換性を保つため、LovyanGFX も従来の I2C API を使用するようにしています。 |
| `No avm_deps directory found` | 今回のサンプルでは、このメッセージが表示されても正常に実行できました。 |
| EIM の `compote cooking` に関する警告 | 検証環境では該当するサブコマンドが存在しませんでしたが、ESP-IDF とツールチェーンは正常に動作しました。 |

警告とエラーを区別し、書き込み時の検証結果、アプリケーションの起動ログ、実機の表示を確認してください。

## 検証環境

本ハンズオンの手順は、Linux Mint Debian Edition 7（LMDE 7）を使用した開発環境と M5Stack CoreS3 の組み合わせで検証しました。

| 項目 | 検証結果 |
|---|---|
| 既存の LMDE 環境でのセットアップ | 確認済み |
| カスタム AtomVM ファームウェアの構築・書き込み | 実機確認済み |
| Hello World の実行・改造 | 実機確認済み |
| Face デモ | 起動・描画ログ確認済み |

新規 Linux 環境および macOS での一連の手順は未検証です。また、Face デモのタッチ操作に関する詳細な検証結果は記録していません。

掲載している模式図は、ハードウェアの構成や処理の流れを説明するためのものです。

## おわりに

今回は、M5Stack CoreS3 を使い、AtomLGFX の開発環境の構築から、Elixir による描画やタッチ入力までを体験しました。

また、カスタム AtomVM ファームウェアの構成、AVM ファイルの生成、NIF を介したネイティブコードの呼び出しについても見てきました。

今回使用したサンプルを出発点として、センサーや通信機能などと組み合わせ、自分なりの組み込みアプリケーションを作ってみてください。

## 参考資料

### AtomLGFX

- [AtomLGFX — GitHub](https://github.com/piyopiyoex/atomlgfx)
- [AtomLGFX — ドキュメント](https://github.com/piyopiyoex/atomlgfx/tree/main/docs)
- [Hello World サンプル](https://github.com/piyopiyoex/atomlgfx/tree/main/examples/hello_world)
- [Elixir サンプル集](https://github.com/piyopiyoex/atomlgfx/tree/main/examples/elixir)

### Elixir / AtomVM

- [Elixir — 公式ドキュメント](https://elixir-lang.org/docs.html)
- [Mix — 公式ドキュメント](https://hexdocs.pm/mix/Mix.html)
- [AtomVM — 公式ドキュメント](https://doc.atomvm.org/)
- [AtomVM — GitHub](https://github.com/atomvm/AtomVM)
- [ExAtomVM](https://github.com/atomvm/ExAtomVM)
- [Erlang — NIF](https://www.erlang.org/doc/apps/erts/erl_nif.html)

### ハードウェア・ネイティブ開発

- [M5Stack CoreS3 — 公式ドキュメント](https://docs.m5stack.com/en/core/CoreS3)
- [LovyanGFX](https://github.com/lovyan03/LovyanGFX)
- [ESP-IDF — 公式ドキュメント](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/)
- [ESP-IDF — Build System](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-guides/build-system.html)
- [ESP-IDF — Partition Tables](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-guides/partition-tables.html)

### 開発ツール

- [ESP-IDF Installation Manager（EIM）](https://github.com/espressif/idf-im-ui)
- [just — マニュアル](https://just.systems/man/en/)
- [esptool — 公式ドキュメント](https://docs.espressif.com/projects/esptool/en/latest/esp32s3/)
- [tio](https://github.com/tio/tio)