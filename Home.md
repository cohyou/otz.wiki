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

### 像をどのように表現するのか
像は、関数f:A->B
だとしたら、以下で書ける。
`for a:A,b:B where a.f = b.id`

