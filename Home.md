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

### 用語
用語：Nodeは、圏のobjectをさす。型のこと。射のこともなにか、適切な呼び方がほしい。Edgeにしよう。

### Theory => Signature/Term/Equation
まあ、signatureまではいける。nodeとedgeがある。そして、複数引数を許す。
これも作れる。次に、等式を作りたいので、termが必要になる。
そして、termにはcontextが必要になる。
context = HashMap(Variable -> Node)
Variableはなんだ？どこから出てくる？Nodeがあれば、そこに変数Variableを産める。
名前で扱いたいが、本当は、de brujin indexにしたい。
つまり、HashMap(Variable -> Node)じゃなくて、List[Node]のほうがいいね。

#### TermをRustでどう表現するか
termはどうなる？contextの変数と、edgeから再帰的に作成可能なもの。
なんか、わけてたね、Programming Rustでは。
今回は2分木ではなく、N分木なので、リストにしたいけど、定数の場合など、空っぽの場合に空リストを作るのは無駄。
でも、空を特別扱いすると碌なことにならないイメージ。

### Schema
Schemaは(Entities -> TheoryへのProfunctor)でよい。
ここらへんはalgebraic databasesにありますから。
attributeが必要ですね。
そして、必要な等式も追加。

### Instance
各Entityごとに、contextを設定する。いや、contextと、等式だ。

### Saturation
Knuth-Bendixを組み込む必要がある。もう一回作り直しかなあ、場合によっては。

### 代入
substitutionも、作った方がいいのか。というか、これはつまり、環境(environment)ですね。
でも、まあ、一つの変数にひとつ項を対応させるだけ。
というか、「代入」というstructは必要ですね。
とは言いつつ、「代入」は、二つの**context**の間に成立するものなので、
(context1, context2, 環境)というタプルになりそうですね。

### query
for, where, keys, return...

### eval & coeval
これも実装が必要

### generate
これも結局スキーママッピング。でも、forall -> existsの構文にはめる必要はある。
引き戻すことによって新しい型を定義できる。

### 依存型を作る
forでcontextを設定している時点で、クエリの結果は実は依存型だとも言える。
正確には、refinementふるい型と言ったほうが正確。ATSも参考にした。
でもよく考えると、依存型は、ずっとcontextを持ち続けることになる。
そもそも、termだけでなく、型もcontextに依存している。
context、なんて大事なやつなんだ。

### contextを型にどうやって備え付けるか
つまりそれは、「クエリを裏側に持つ」ということだ。
実装はどうしたらいい？圏全体に持つというよりは、型ごとに持った方がよさそう。
クエリ結果は、一つずつ組み合わせるしかないので。おお。
X@Aという表記が使われる時が来たか。

### iterator
Rustで実装するので、せっかくならもっとiteratorをちゃんと使いたい。
termを回す時も、できれば作りたいなあ。他でも必要であれば。

### pushout
結局、7年経っても、pushoutには辿り着いていない。作りたい。

### 像をどのように表現するのか
像は、関数f:A->B
だとしたら、以下で書ける。
`for a:A,b:B where a.f = b.id`

### monad
モナドも取り入れたい。随伴でも良い。
クライスリDBはSpivakが書く通り、インスタンスからモナドを指定してモナドインスタンスを作る形。
これだと、スキーマの一部のエンティティや一部の列だけにモナドをしかけることができない。
Haskellとかも参考にしたほうがいいのかな。
