## はじめに

AtomLGFX は、組み込み機器向けのグラフィックスライブラリである LovyanGFX を、AtomVM 上の Elixir から利用するためのライブラリです。

今回は、M5Stack CoreS3 を使い、カスタム AtomVM ファームウェアの構築から、LCD への描画、アニメーション、タッチ入力までを体験します。

本ハンズオンは、以下の3つのパートで構成されています。

- **Part 1 — 体験する**：開発環境を準備し、サンプルアプリケーションを実機で動かす。
- **Part 2 — 仕組みを理解する**：ファームウェアの構成や、Elixir から LCD に描画するまでの仕組みを学ぶ。
- **Part 3 — 応用する**：サンプルコードを改造し、自分なりのグラフィックスアプリケーションを作る。

まずは実際に動かし、その仕組みを理解したうえで、少しずつ応用していきます。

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

### Step 1. 開発環境を準備する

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


### Step 2. カスタム AtomVM ファームウェアを構築する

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

次のステップでは、構築した AtomVM 上で Hello World を動かします。

### Step 3. Hello World を動かす

CoreS3 に Elixir アプリケーションを書き込み、LCD に文字を表示してみましょう。

#### アプリケーションを書き込む

```bash
just hello
```

このコマンドで、`examples/hello_world/` にある Elixir アプリケーションをビルドし、CoreS3 に書き込みます。

Step 2 で書き込んだカスタム AtomVM ファームウェアはそのまま利用します。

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

次のステップでは、このコードを改造して文字や図形を描画します。


### Step 4. Hello World を改造する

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


### Step 5. Face デモを動かす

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

Part 3 では、このソースコードを読み解き、タッチ入力に対する動作を改造します。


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

# Part 2 — 仕組みを理解する

## Step 7. Justfile の中身を読む

```bash
just --list
just --show setup
just --show setup-idf
just --show install-cores3-firmware
just --show hello
just --show flash-app
just --show monitor
```

| レシピ | 内部で行う処理 |
|---|---|
| setup | Hex/Rebar、IDF、submodule、依存関係 |
| setup-idf | `tools/setup_esp_idf.sh` による IDF の確認・準備 |
| install-cores3-firmware | `tools/atomvm_esp32.exs install` に CoreS3 用設定を渡す |
| hello | Hello World の依存解決、`mix atomvm.esp32.flash` |
| flash-app | サンプルの依存解決、`mix clean`、モード指定、flash |
| monitor | `tio -b 115200` |

`just` はビルドシステムそのものではなく、既存ツールを組み合わせるタスクランナーです。

## Step 8. カスタムファームウェアの構造

```bash
just info
just component-status
git submodule status native/third_party/LovyanGFX
```

検証時の構成：

| 項目 | 値 |
|---|---|
| AtomVM | `e2cacc998f455ad66b1aa9e6391f7b32928cc38d` |
| AtomVM version | 0.7.0-beta.0+git.e2cacc99 |
| ESP-IDF | v5.5.4 |
| LovyanGFX | `6b09d5c3bec906ad1b4b736ef5bb0060f097cdf9` |
| Target | esp32s3 |

AtomLGFX の `native/` は AtomVM の ESP-IDF components ディレクトリからシンボリックリンクで参照されます。LovyanGFX は固定された Git submodule です。`native/CMakeLists.txt` と `sdkconfig.defaults` が native component の構築に関わります。

```text
atomlgfx/
├── lib/                         Elixir API
├── native/
│   ├── CMakeLists.txt
│   ├── sdkconfig.defaults
│   ├── src/                     NIF / C++ adapter
│   └── third_party/LovyanGFX/   Git submodule
├── examples/
│   ├── hello_world/
│   └── elixir/
├── tools/
└── Justfile
```

### ビルドと書き込みの分離

```bash
just --show build-firmware
just --show flash-firmware
just --show install-firmware
```

汎用レシピを読むためのコマンドです。CoreS3 への再構築・書き込みは Step 2 の専用レシピを使います。汎用レシピに CoreS3 の設定が自動で適用されるとは限りません。

### 成果物とフラッシュ配置

検証時の既定 checkout を使用する例（異なる場合は `just info` のパスを使う）：

```bash
BUILD_DIR="$HOME/atomvm/AtomVM-atomlgfx/src/platforms/esp32/build"
ls -lh "$BUILD_DIR/atomvm-esp32.bin"
cat "$BUILD_DIR/flasher_args.json"
```

| Offset | 内容 |
|---|---|
| 0x000000 | bootloader.bin |
| 0x008000 | partition-table.bin |
| 0x010000 | atomvm-esp32.bin（検証時 1,792,480 bytes） |
| 0x1D0000 | boot.avm（512 KiB partition） |
| 0x250000 | main.avm（1 MiB partition） |

```mermaid
flowchart TD
  A[Bootloader 0x0] --> B[AtomVM native firmware 0x10000]
  P[Partition table 0x8000] -.配置情報.-> A
  B --> C[boot.avm 0x1D0000]
  C --> D[main.avm 0x250000]
  D --> E[SampleApp.start/0]
```

これは主要領域と起動関係の概念図であり、全パーティションや正確な境界を示すものではありません。ファームウェアの再書き込み時に既存アプリが保存されるかは保証しません。

## Step 9. Elixir から AVM への変換

```bash
just --show build-hello
cat examples/hello_world/mix.exs
time just build-hello
ls -lh examples/hello_world/hello_world.avm
find examples/hello_world/_build -name 'Elixir.SampleApp.beam'
```

Mix プロジェクトの主要設定：

```elixir
atomvm: [start: SampleApp, flash_offset: 0x250000],
deps: [
  {:atomlgfx, path: "../.."},
  {:exatomvm, github: "atomvm/ExAtomVM"}
]
```

```mermaid
flowchart LR
  A[Elixir .ex] -->|Mix compile| B[BEAM .beam]
  B -->|ExAtomVM packbeam| C[AVM archive .avm]
  C -->|esptool| D[main.avm partition]
  D --> E[AtomVM executes BEAM]
```

`just build-hello` は書き込みなしで AVM を生成します。検証時は約2.6秒、SampleApp.beam は 2,884 bytes、AVM は約318 KB（実験時のファイルによって変動）でした。AVM の全収録モジュールは未調査です。

## Step 10. Elixir から LCD までの描画経路

例：`LGFX.render([{:fill_rect, 16, 64, 120, 48, :red}])`

```mermaid
flowchart TD
  A[SampleApp.start/0] --> B[AtomLGFX.render/1]
  B --> C[Facade.render/2]
  C --> D[RenderBatch.encode/2]
  D --> E[Command.normalize / Encoder]
  E -->|binary| F[Native.render_common/1]
  F -->|NIF| G[lgfx_nif_render_common_1]
  G --> H[Native batch dispatcher]
  H --> I[lgfx_dev::fill_rect_locked]
  I --> J[LovyanGFX fillRect]
  J --> K[LCD via SPI]
```

| 層 | 主なファイル | 役割 |
|---|---|---|
| API | `lib/atom_lgfx.ex` | 公開 API |
| Facade | `lib/atom_lgfx/facade.ex` | 命令の準備、状態確認、エラー変換 |
| Encoder | `lib/atom_lgfx/render_batch.ex`、`render_batch/encoder.ex` | 正規化、バイナリ化 |
| NIF | `lib/atom_lgfx/native.ex`、`native/include/atom_lgfx/nif.inc` | Elixir と native の境界 |
| Dispatcher | `native/src/render_batch.cpp` | 命令の解析・実行 |
| Adapter | `native/src/device/primitives.cpp` | LovyanGFX への橋渡し |

```bash
grep -n 'def render' lib/atom_lgfx.ex
sed -n '1,180p' lib/atom_lgfx/facade.ex
cat lib/atom_lgfx/render_batch.ex
grep -n 'render_common' lib/atom_lgfx/native.ex native/include/atom_lgfx/nif.inc
grep -nE 'fill_rect_locked|LGFX_OP_fillRect|run_checked_stream|dispatch_run' native/src/render_batch.cpp
grep -n 'fillRect' native/src/device/primitives.cpp
```

公開 `render/1` は命令を準備してエンコードし、初期化済みか確認した後、空でない命令列を `Native.render_common/1` に渡します。既定で末尾に `:display` がなければ追加されます。`render(commands, display: false)` では自動追加しません（明示的な display は別）。

NIF は通常の BEAM 上では `:nif_not_loaded` のフォールバックを持ちます。カスタム AtomVM では登録済み native 関数が呼ばれます。C/C++ の dispatcher は命令コードと引数を読み取り、描画を実行します。

バッチは複数の命令を一度の描画 NIF 呼び出しにまとめます（初期化確認は別の呼び出し）。非同期の描画キューや GPU ではありません。Face デモの handle-based API は別の経路を持つため、上図は公開 `render/1` の経路に限定しています。

検証では dispatcher の `fill_rect_locked` 呼び出しと primitives.cpp の `fillRect` 呼び出しを確認しました。locked 関数本体の厳密な追跡と実際のバイナリダンプは未実施です。

### Part 2 チェックポイント

- [ ] Justfile が呼ぶツールを説明できる
- [ ] native firmware と AVM の違いを説明できる
- [ ] NIF が必要な理由を説明できる
- [ ] Elixir の描画命令が LCD に届く経路を説明できる

---

# Part 3 — 応用する

## Step 11. 温度表示画面を作る

固定値を使った IoT ダッシュボードを作ります。実際の温度センサーは使いません。

`examples/hello_world/lib/sample_app.ex` の `start/0` を置き換えます。既存の board 設定と alias は残します。

```elixir
def start do
  :ok = LGFX.init(@display_options)
  :ok = LGFX.set_rotation(1)

  temperature = 23.5
  bar_width = trunc(temperature / 40 * 284)

  :ok = LGFX.render([
    {:fill_screen, :black},
    {:set_font, :ascii},
    {:set_text_color, :white},
    {:set_text_size, 2},
    {:draw_string, "Temperature", 16, 16},
    {:set_text_size, 5},
    {:draw_string, "#{temperature} C", 16, 60},
    {:draw_rect, 16, 140, 288, 24, :white},
    {:fill_rect, 18, 142, bar_width, 20, :green},
    {:set_text_size, 1},
    {:draw_string, "0", 16, 174},
    {:draw_string, "40 C", 272, 174},
    {:set_text_size, 2},
    {:set_text_color, :green},
    {:draw_string, "Status: Normal", 16, 204}
  ])

  IO.puts("temperature: draw complete")
end
```

```bash
time just hello
just monitor
```

```text
+--------------------------------+
| Temperature                    |
|                                |
|  23.5 C                        |
|                                |
| [#################...........] |
| 0                         40 C |
|                                |
| Status: Normal                 |
+--------------------------------+
```

23.5 / 40 × 284 を整数化すると 166 pixels。変数から描画命令を組み立てられることが重要です。検証では 3.961秒で書き込み、`temperature: draw complete` と `Return value: ok` を確認しました。画面のレイアウトの目視確認は未記録です。

発展課題：温度を変更し、バーの長さを比較する。0〜40 の範囲外を clamp し、幅が 0 の場合は `fill_rect` を省く。閾値に応じて色と状態文字列を変える。固定値の Normal は実際の判定ではありません。

## Step 12. Face デモを改造する

### 12-1. 状態と描画ループ

```bash
sed -n '50,75p' examples/elixir/lib/sample_app/face.ex
sed -n '163,240p' examples/elixir/lib/sample_app/face.ex
sed -n '302,329p' examples/elixir/lib/sample_app/face.ex
sed -n '435,444p' examples/elixir/lib/sample_app/face.ex
```

```mermaid
flowchart TD
  A[loop/3: face state] --> B[apply_touch_timed/3]
  B --> C[maybe_rotate_expression]
  C --> D[update: breath / blink / saccade]
  D --> E[draw]
  E -->|ok| F[stats / wait_for_next_frame]
  F -->|tail recursion| A
  E -->|error| G[Log and return error]
```

`face` 構造体が表情、視線、口の開き具合、フレーム数などを保持します。更新した構造体を次の再帰呼び出しに渡します。表情は neutral、happy、angry、sad、doubt、sleepy の6種類で、切り替え間隔は10秒です。

### 12-2. タッチ入力を状態に反映する

```mermaid
flowchart LR
  A[FT6336U] --> B[AtomLGFX.get_touch]
  B --> C{Touch?}
  C -->|Yes| D[set_gaze + set_mouth_open]
  C -->|No or error| E[mouth_open = 0.0]
  D --> F[face state]
  E --> F
  F --> G[draw_mouth_commands]
```

`set_mouth_open/2` は数値を 0.0〜1.0 に制限します。口の高さと幅は次の式で決まります。

```elixir
h = @mouth_min_h + trunc((@mouth_max_h - @mouth_min_h) * open_ratio)
w = @mouth_min_w + trunc((@mouth_max_w - @mouth_min_w) * (1.0 - open_ratio))
```

```text
ratio = 0.0       ratio = 0.7       ratio = 1.0
  o     o           o     o           o     o
                      ###              ##
  -------             ###              ##
                      ###              ##
                                       ##
```

口が開くほど縦長になる概念図です。寸法は実際のピクセル値ではありません。

### 12-3. 1行だけ変更する

まず変更前の Face を書き込み、タッチ時の口を観察します。

```bash
just flash-app face
just monitor
```

モニターを終了し、`examples/elixir/lib/sample_app/face.ex` を編集します。

```diff
-  @mouth_touch_open 0.7
+  @mouth_touch_open 1.0
```

```bash
time just flash-app face
just monitor
```

- [ ] タッチすると口が最大まで開く
- [ ] タッチした位置へ視線が移動する
- [ ] 指を離すと口が閉じる
- [ ] 表情・まばたきが引き続き動く
- [ ] 数秒以上タッチし続け、統計ログの `touched=true` を確認する

検証では改造後のビルド・書き込み（5.637秒）、初期化、60フレーム到達まで確認しました。タッチの目視比較と `touched=true` のログは未記録です。

### 12-4. Sprite とパフォーマンス

```text
face config sprite=320x240 depth=4
face stats frame=60 touch_ms=5 draw_ms=83 touched=false touch_mode=:screen
```

Sprite はメモリ上の描画領域です。Face の既定 renderer は同期バッチ方式で Sprite に描画します。

| 色深度 | 理論上のピクセルデータ容量 |
|---|---:|
| 4-bit (16色) | 37.5 KiB |
| 16-bit (RGB565) | 150 KiB |

```text
4-bit   [#####               ]  37.5 KiB
16-bit  [####################] 150.0 KiB
```

パレットや管理領域は含みません。4-bit はピクセルデータを75%削減します。

フレーム間隔の目標は33 ms（約30 FPS）。実測した1フレームではタッチ5 ms、描画83 msで、合計88 ms（他の処理を除く概算上限11.4 FPS）でした。以前の計測では合計約101 msでした。平均 FPS や性能改善を示す値ではありません。

## Step 13. 振り返り

```mermaid
flowchart TD
  subgraph PC[開発 PC]
    A[AtomVM + native + LovyanGFX] -->|ESP-IDF / CMake| B[Custom firmware]
    C[Elixir application] -->|Mix / ExAtomVM| D[AVM]
  end
  subgraph DEVICE[CoreS3]
    E[AtomVM + NIF]
    F[main.avm] --> E
    E --> G[LCD]
    H[Touch] --> E
  end
  B -->|初回 / native 変更時| E
  D -->|通常のアプリ開発| F
```

| 操作 | 実測時間 |
|---|---:|
| カスタム firmware 構築・書き込み | 321.486秒 |
| Hello World 改造 | 3.859秒 |
| 温度表示 | 3.961秒 |
| Face 改造 | 5.637秒 |
| API demo | 5.389秒 |

```text
Firmware  [##############################] 321 s
Hello     [#                             ]   4 s
Temp      [#                             ]   4 s
Face      [#                             ]   6 s
API demo  [#                             ]   5 s
```

短いバーは視認性のため最小1文字。既存環境での計測であり、新規環境の所要時間を保証しません。

通常のアプリ開発では native firmware を再構築せず、AVM の書き換えを繰り返せます。これが今回体験した開発サイクルです。

### 自分で説明してみる

1. なぜ標準 AtomVM ではなくカスタム firmware が必要なのか。
2. Elixir の `.ex`、`.beam`、`.avm` は何が違うか。
3. NIF と LovyanGFX はどのような役割を持つか。
4. タッチ入力はどのように描画へ反映されるか。
5. native の変更と Elixir の変更では何を再構築する必要があるか。

### 作業後の整理

```bash
git status --short
git diff HEAD -- examples/hello_world/lib/sample_app.ex examples/elixir/lib/sample_app/face.ex
```

実験の変更は必要に応じて保存・コミットします。標準サンプルに戻す場合は、必要な変更を退避したうえで対象ファイルだけを復元してください。ステージ済みの変更も含めて破棄する操作は意図を確認してから行います。

---

# トラブルシューティング

| 症状 | 確認事項 |
|---|---|
| USB ポートが見つからない | データ対応ケーブル、実際のデバイス名、権限 |
| flash が接続できない | モニターを終了、USB 接続、必要なら CoreS3 の公式ダウンロードモード手順 |
| IDF が見つからない | `eim list`、`just setup-idf`、`just info` |
| NIF not loaded | 通常の BEAM で実行していないか、カスタム firmware を導入したか |
| LCD が表示されない | CoreS3 専用 firmware、board preset、回転、初期化ログ |
| タッチが反応しない | FT6336U attached ログ、Face の touched 統計、実機操作 |
| monitor に何も出ない | ポート、115200 baud、接続後のリセット |

## 既知の警告

- `esptool.py`、`write_flash`、`--flash_mode` 等の deprecated 警告：検証した ExAtomVM の外部 CLI 経路が旧表記を使っています。esptool v5.7.0 で書き込みは成功。上流対応は保留。
- `i2c: This driver is an old driver`：AtomVM と基板制御の legacy I2C に合わせ、LovyanGFX も CMake overlay で legacy に統一しています。submodule を直接変更しません。新旧 API の混在を避ける意図があり、今回移行しません。
- `No avm_deps directory found`：今回のサンプルでは正常実行できました。メッセージだけからライブラリの配置を断定しません。
- EIM の `compote cooking`：EIM 0.23.4 / Component Manager 2.5.3 の環境で該当 subcommand が存在しないことを確認。pip check は正常、IDF と toolchain は動作。上流の修正状況は未確認です。

警告とエラーは区別します。書き込みの hash verification、アプリの正常起動、実機表示を確認してください。

# 検証範囲と残課題

| 項目 | 状態 |
|---|---|
| 既存 LMDE 環境の setup | 確認済み |
| 新規 Linux / macOS 環境 | 未検証 |
| Custom firmware / Hello World / 図形 | 実機確認済み |
| Face / API demo | 起動・描画ログ確認済み |
| 温度画面 | 正常終了確認済み、目視結果未記録 |
| Face 改造 | 起動・描画確認済み、タッチ比較未記録 |
| setup 改善 PR #49 | マージ済み、CI / firmware build 成功、ローカル132 tests 0 failures |

90分の配分は提案値であり、参加者による通しの所要時間は未計測です。Mermaid 図は対応する Markdown ビューアで表示できます。図は概念図で、実機写真ではありません。

# 参考資料

- [AtomLGFX repository / README](https://github.com/piyopiyoex/atomlgfx)
- [AtomLGFX docs](https://github.com/piyopiyoex/atomlgfx/tree/main/docs)
- [Hello World example](https://github.com/piyopiyoex/atomlgfx/tree/main/examples/hello_world)
- [Elixir examples](https://github.com/piyopiyoex/atomlgfx/tree/main/examples/elixir)
- [ESP-IDF setup 改善 PR #49](https://github.com/piyopiyoex/atomlgfx/pull/49)
- [AtomVM documentation](https://doc.atomvm.org/)
- [AtomVM source](https://github.com/atomvm/AtomVM)
- [ExAtomVM](https://github.com/atomvm/ExAtomVM)
- [ESP-IDF documentation](https://docs.espressif.com/projects/esp-idf/en/v5.5.4/esp32s3/)
- [ESP-IDF Installation Manager](https://github.com/espressif/idf-im-ui)
- [LovyanGFX](https://github.com/lovyan03/LovyanGFX)
- [M5Stack CoreS3](https://docs.m5stack.com/en/core/CoreS3)
- [just manual](https://just.systems/man/en/)
- [esptool](https://docs.espressif.com/projects/esptool/en/latest/esp32s3/)
- [tio](https://github.com/tio/tio)