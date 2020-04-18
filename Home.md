M5Stack で Pomodoro Technique のタイマーを作りたい。できればサーバーに記録したい。

M5Stack は M5Core が Basic、Gray、Go、Fire、Go Lite がある模様。M5Stick もまたある。

* [操作] 仕事始め = 休憩時間終了
* [通知] 仕事時間終了
* [操作] 仕事時間終了 = 休憩始め(短長2パターン)
* [通知] 休憩時間終了

なので、操作としては、仕事始め、休憩始めx2 の3種類。
通知は仕事時間終了と休憩時間終了の2種類。まあ終了だから1種類でも良い。

なので、3ボタンまたはMEMSで3方向の指示と、後はブザー or LED が最低限あれば良い。

| Type | Button | MEMS | LED | Speaker | Comment |
|------|--------|------|-----|---------|---------|
| Core Basic | 3 | - | - | x | - |
| Core Gray | 3 | x | - | x | - |
| Core Fire | 3 | x | x | x | - |
| Core Go/Go Lite | 3 | x | x | x | - |
| Stick White | 1 | - | - | B | 何か用意しないと無理 |
| Stick Gray | 1 | x | - | B | - |
| StickC | 2 | x | x | - | - |
| StickV | 2 | x | x | x | - |
| Atom Lite | 2 | - | x | - | 何か用意しないと無理 |
| Atom Matrix | 2 | x | - | - | 何か用意しないと無理 |

IMU デモだと、寝かせると3個目が1、立てると2個目が1、右に倒すと1個目が-1、左に倒すと1個目が1。

バッテリー残量はここである程度とれる

https://github.com/m5stack/M5Stack/issues/74

define は

* 仕事の時間
* 休憩時間1
* 休憩時間2
* コントロールソース（ボタン、IMU）
* 表示シンク（ディスプレイは常に。スピーカー or ブザー、LED）
* 時間表示(up/down)
* スピーカー鳴らす時間

コントロールソース → 制御 → 表示シンク、の構成か。

コントロールソースは、どれが選ばれているか。
ボタンならどれが押されたか。

表示シンクは、まずは基本のディスプレイ。

バッテリー残量、状態(work, rest1, rest2)、時間（経過 or 残り)

ボタン操作なら、ボタンの上に表示(rest2 work rest1)。IMU なら左右に rest2 と rest1 を表示。

