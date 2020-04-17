M5Stack で Pomodoro Technique のタイマーを作りたい。できればサーバーに記録したい。

M5Stack は M5Core が Basic、Gray、Go、Fire、Go Lite がある模様。M5Stick もまたある。

MEMS は最低限欲しい。できれば LED と Speaker も欲しい。

Core は、
Basic は Speaker しかない。要 MEMS 。
Gray は LED がないだけだからまだいける。
Fire と Go と Go Lite はいける。

Stick は、
White はブザーしかない。要 MEMS 。
Gray は LED がない。
StickC は逆にブザーがない。
StickV はいける。

Atom は、
Lite は LED しかない。要 MEMS 。
Matrix は MEMS しかない。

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
