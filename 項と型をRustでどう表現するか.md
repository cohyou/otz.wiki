# 項

N分木。
結局、ASTをつくるときに、Nなどと曖昧にせずに、他の実装では種類ごとにいくつ分かれているのかをEnumで表現している。
たしかに、ほとんど2つか3つしか引数がないので、それなら別にいい気がしてきた。
最大で8個ぐらい？

Termと同様、型(Sort)も同じかも。そんなに汎用的にしても、効率が悪いか。うーん。
どうせならcons復活させる？いや、無駄に複雑にするだけだな。

あと、変数はde bruijn indexにするのでusizeだが、関数名はどうするのか。
Stringはなるべく持ちたくないが、そうするとデバッグしづらく、また、名前はASTといかTermの中でなければどこにあるというのか。それを決める必要がある。
これも結局、元となるschemaにちゃんと依存しているので、そこはちゃんとする必要がある。難しい。

…というわけでしばらく考えたが、早すぎる最適化を防ぐため、これまでと大差ない方法のほうがよいのではという結論。
他は軒並み、演算の種類が決まってしまっていて、参考にならない。

```Rust
type VarId = usize;
type FuncId = usize;
type Link = Rc;

pub enum Term {
    Var(VariId),
    Fun(FuncId, Vec<Link<Term>>),
}
```

確実に共有すると思ってRcにしていたが、変更可能なようにLinkにしてみた。
VariIdは、context内で付けられたindex。
FuncIdは、theory内、またはSchema内。ひとつのカテゴリ内で一意になるように。

ちなみに、context内で使える型は、カテゴリ内から選んでくる。


# 型
次に気になるのは、型をどう表現するか。

Category全体がSort、ObjectがType、EdgeがOperation。略してOperかな。不自然かな。Function Symbolよりは遥かにマシであるが。
TypeはSortの階層番号を持っている。Type0ならSort1。
Operationはdomとcodを持っている。両方ともType。
あとは、2項演算をどうするか。つまり、型は積を作れる必要がある。
これ、困る。思いつく道は2つ。

1. enumとして、二つの型を組み合わせたものも型とみなす。型そのものがASTっぽくなる。まあ、型も項なのでよい。
2. enumにするが、2つ以上もいけるようにList<Link<Type>>にする。
3. そもそも宇宙から作らせる。その場合は、type AA から type Aへの射影が2つできる。でもこの場合は、UU->Uを作る必要があり、循環している気もする。。

なるほど、3の道を採用すると、そもそもTermしかなくなる。それであればなんとかなるか。

- 各々の型は、それぞれ階層番号を持っている。
- そして、それぞれの項は、自分の番号よりひとつ多い階層番号の項に属する。

うーん、いやなんか、まずい気がする。そんなふうに定義を折りたためるのか？
ここでの「型」は、type0, type1…であり、圏の上では対象で表されるもの。項は、コンテキストからの自由pathで表されるもの。
そしてここでRustでTypeとして定義しようとしているものも、「型」である。なので、必要。

あとは実装として、1or2のどちらにするか。
うーん。Termに合わせた方がいい気がする。そうすると、関数型も（まだ必要性がないが）作るとしたらそういうふうになる？
しかしその場合は、宇宙側から定義できないことを覚悟しないといけない。そうかあ。
あくまでも、Termと同じノリにしておかないと、自由に作れない。そうかあ。

結局Termやん感もあるが、合わせるのがよい。ひとまずは、それでいこう。
しかし、考えるべき観点がいくつかあるように思える。

- PrimitiveとEntityの違いをどこに入れ込むのか。
- 型のcontextみたいものは気にしなくていい？いいような気はするが。

```Rust
type TypeId = usize;
type OperId = usize;
// 案1
enum Type {
    Single(TypeId),
    Multi(OperId, List<Link<Type>>)
}
// 案2
enum Type {
    Prim(TypeId),
    Enti(TypeId),
    Multi(OperId, List<Link<Type>>),
}
// 案3
enum Type {
    Prim(TypeId),
    Enti(TypeId),
    Binary(OperId, TypeId, TypeId),
    Triple(OperId, TypeId, TypeId, TypeId),
}
```
うーん、でもなんだか微妙。入れ子になることがあるのか？今のところ、候補は積しかない。
汎用化しすぎている気がする。というわけで案3を作ってみる。
```Rust
// 案4
enum Type {
    Unary(TypeId),
    Binary(OperId, Link<Type>, Link<Type>),
}
```
というわけで上記かな？

名前とコンテキストはどうする？
名前は本当にどうするのか。
VecでStringを持てばいい。ただし、その所有権が誰にあるか、だ。
まず、全く勝手に作ってくれ派閥。
そして次が、enumにないなら、それを包むStructの中に作る案。
残りはその中間。
気にしてるのは、各種処理は名前を、無視してやりたいんですよ。
だから、人間が表示名として、覚えておく、それだけ。どうすりゃいいんだ？
マクロで組む？うーん。

型は決めた。
名前はdebug時にその都度、環境を指定することにする。

というわけで、次はcontext。
単純には、`HashMap<Var, Type>`だが、Varを何にするか、だ。
de brujin indexにしたいので、実態はusize。名前は型と同様、外付け。
まあ、usizeであればぶっちゃけList<Type>でいいけど。
いったんシンプルにいきますか。

```Rust
struct Ctxt(List<Type>);
```

型とコンテキストを決めたら、次は関数。これをなんと呼ぶか。
あくまでスキーマ上はfunction symbolと呼んでいるが、長い。やはりoperationでOpeかな。
ここで言っているのは射のことなので、なんらか必要。

これでいいか。

```Rust
type OpeId = usize;
struct Ope {
    id: OpeId,
    dom: Link<Type>,
    cod: Link<Type>,
}
```

そこから項が作れる。Varはポインタにはしない。
変数の型が知りたい場合は、リストを取る。

```Rust
type VarId = usize;
type OpeId = usize;
type Link = Rc;
enum TermInner {
    Var(VarId),
    Fun(OpeId, Vec<Link<TermInner>>),
}
struct Term {
    context: Ctxt,
    inner: TermInner,
}
```