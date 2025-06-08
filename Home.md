Welcome to the otz wiki!


### id列とprimary key
本当は不要なのかもしれないけど、id=UxUだとわかるにはどうすればいいのか。
使える手段は等式のみ。ユニークになるってことだよなあ。
id型は特別なラベルをつけるべき。

### entity->primitiveという方向性をつける（Queryのため）
まず、Uを作るために。スキーマがほしい。
theoryは、Prim(プリミティブが入ったもの。)とEnty（エンティティが入ったもの）
Enty(1) -> Prim(1)の順番があって、そこに両方を足したType0(1)があるのか。
スキーマの足し算と掛け算。

### Saturation
Knuth-Bendixを組み込む必要がある。もう一回作り直しかなあ、場合によっては。

### query
for, where, keys, return...

### eval & coeval
これも実装が必要

### generate
これも結局スキーママッピング。でも、forall -> existsの構文にはめる必要はある。
引き戻すことによって新しい型を定義できる。

### pushout
結局、7年経っても、pushoutには辿り着いていない。作りたい。

### 像をどのように表現するのか
像は、関数f:A->B
だとしたら、以下で書ける。
`for a:A,b:B where a.f = b.id`

