# BGP_ProVerif

論文「ProVerifを用いたBGP経路検証機構における防御効果の段階別検証」（SCIS 2027）で用いた ProVerif モデルと実行ログです。

ProVerif models and raw output logs used in the paper "Stage-by-Stage Formal Verification of Defense Effects in BGP Route Validation Mechanisms Using ProVerif" (SCIS 2027, in Japanese).

## 論文から参照する版

論文中の行番号は、タグ `scis2027` の時点のファイルに対応します。引用や参照にはタグ付きの URL を使ってください。

<https://github.com/kami-kai0811/BGP_ProVerif/tree/scis2027>

## ファイル構成

5つのモデルは、トポロジ、攻撃者、経路処理を共通とし、R1 における ROV と ASPA 検証の有無、および ASPA の登録内容だけが異なります。

| モデル | R1 の ROV（131行） | R1 の ASPA 検証（138行） | ASPA 登録（顧客側→プロバイダ） | ログ | RESULT 数 |
|---|---|---|---|---|---|
| `BGP.pv` | 無効 | 無効 | O→AS1 | `bgp.log` | 35 |
| `ROV.pv` | 有効 | 無効 | O→AS1 | `rov.log` | 35 |
| `ASPA.pv` | 無効 | 有効 | O→AS1 | `aspa.log` | 35 |
| `ROV_ASPA.pv` | 有効 | 有効 | O→AS1 | `rov_aspa.log` | 42 |
| `ROV_ASPA_AS1.pv` | 有効 | 有効 | O→AS1，AS1→AS2 | `rov_aspa_as1.log` | 42 |

モデル間の差分は次のとおりです。

- `BGP.pv`・`ROV.pv`・`ASPA.pv`：先頭コメント、131行、138行のみが異なります（他は空白の差のみ）。
- `ROV_ASPA.pv`：131行と138行の設定に加え、イベント `HijackedVia`・`ForgedVia`（およびその発火箇所）と、クエリ X4〜X7、G8（Q33・Q35・Q36）を追加しています。
- `ROV_ASPA_AS1.pv`：`ROV_ASPA.pv` に AS1→AS2 の ASPA 登録を加えたモデルです。登録は述語 `upscan` の節（141〜145行のコメント、232〜260行付近）に組み込んでいます。

## 論文中で参照している行（`ROV_ASPA.pv`）

| 行 | 内容 |
|---|---|
| [131](https://github.com/kami-kai0811/BGP_ProVerif/blob/scis2027/ROV_ASPA.pv#L131), [138](https://github.com/kami-kai0811/BGP_ProVerif/blob/scis2027/ROV_ASPA.pv#L138) | R1 における ROV・ASPA 検証の有効／無効 |
| [149–150](https://github.com/kami-kai0811/BGP_ProVerif/blob/scis2027/ROV_ASPA.pv#L149-L150) | ROV の判定（ROA に相当） |
| [490–498](https://github.com/kami-kai0811/BGP_ProVerif/blob/scis2027/ROV_ASPA.pv#L490-L498) | 受理判定と受理イベント（`AttackAccepted` など） |
| [654–655](https://github.com/kami-kai0811/BGP_ProVerif/blob/scis2027/ROV_ASPA.pv#L654-L655) | 攻撃者 A からの入力（`!in` による複製） |
| [727–733](https://github.com/kami-kai0811/BGP_ProVerif/blob/scis2027/ROV_ASPA.pv#L727-L733) | A への通信到達時のイベント |

## モデル化の主な前提

詳細と限界は論文を参照してください。

- AS は O（正規起点）、A（攻撃者）、AS1・AS2・AS3（中継）、R1（経路検証を行う AS）、R2（通信の送信元）の7つです。
- 経路検証を行うのは R1 のみで、A の広告を受け付けるのも R1 のみです。
- ROA は O が `base` に最小長で登録したものとします。ROA・ASPA の登録は固定で、再評価は行いません。
- プレフィックスは `base` とその内側の詳細プレフィックスの2階層です。
- 同優先度・同要素数の候補は、固定の隣接 AS 走査順で決めます（R1 では A, AS1, AS2, AS3, R2 の順）。
- `AS_PATH` の長さ、広告の送信回数、詳細プレフィックスの個数に上限はありません。

## 実行方法

```sh
proverif ROV_ASPA.pv > rov_aspa.log
```

- 各モデルの先頭で `set ignoreTypes = false.` と `set reconstructTrace = 40.` を指定しています。
- 実行に用いた ProVerif の版はログに記録されていません。判定の意味は ProVerif 2.05 の利用者マニュアルに従っています。

## 実行ログ

ログは ProVerif の出力を加工せずに保存したものです。

| ログ | 文字コード | true | false | cannot be proved | 計 |
|---|---|---|---|---|---|
| `bgp.log` | UTF-16LE（BOM 付き、CRLF） | 17 | 18 | 0 | 35 |
| `rov.log` | UTF-16LE（BOM 付き、CRLF） | 23 | 12 | 0 | 35 |
| `aspa.log` | UTF-16LE（BOM 付き、CRLF） | 22 | 13 | 0 | 35 |
| `rov_aspa.log` | UTF-16LE（BOM 付き、CRLF） | 31 | 11 | 0 | 42 |
| `rov_aspa_as1.log` | UTF-8（CRLF） | 33 | 4 | 5 | 42 |

判定数は各ログの `RESULT` 行から機械的に数えたものです（合計189件）。

## ライセンス

[MIT License](LICENSE)
