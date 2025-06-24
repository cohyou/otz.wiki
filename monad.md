## monad
モナドも取り入れたい。随伴でも良い。
クライスリDBはSpivakが書く通り、インスタンスからモナドを指定してモナドインスタンスを作る形。
これだと、スキーマの一部のエンティティや一部の列だけにモナドをしかけることができない。
Haskellとかも参考にしたほうがいいのかな。

### リストを作るのに二つの方法がある
- モナドを介して。
- nilとconsで。

algebraic databaseの観点で作りやすいのは、後者。
でも、それでは汎用性がない。

### ではどうするか
pureとbindを決めればいい？確かにそうなんだが。

### 求める条件
シンプルな法則から、そのまま新しい型が導出されてほしいのだ。

実際、Stringの実装は、`1 -> Str`という型でアルファベットが定義されている。

文字列結合は`Str * Str -> Str`であり、独自に定義されてしまっている。うーん。

## Cleisli Database
- これではだめなのか。構成の方法は、Set -> Cls(T)とのこと。モナドを決めれば、決まる。
- ただしこのままだと使い勝手が悪い。なぜなら、インスタンスの一部だけをCls(T)にすることができないように見えるからだ。
- この場合、射=`attr`がモナド値になる。
- もしインスタンスの一部だけをモナド列にできるとしたら、その場合は射がそうなっている。しかし、その場合、射の合成ができなくなり、圏ではなくなってしまう。

### そもそも別DBとして扱えばいいのでは？
- 関係性が成り立たないのであれば、その部分だけを別DBとして扱えばいいのでは？

### 原点を読んだら同じ問題意識が書いてあった
[Kleisli Database Instances](https://arxiv.org/abs/1209.1011)

モナドそのものが圏になるということで。そうなると、モナド変換をどうするのか、というのが焦点になりますかね。

### 結論
よくよく元論文を読んでみて、結局設計としては、以下にした方がいいという結論。
- モナドはインスタンスごとに属する
- モナド間の関数は関手（スキーマ射）として扱う

### 定義の変更
普通の関手を入れられるように、Unaryを変更。でもこれでいいのかな。
型も項っぽくなりますね。しかたないですが。

```Rust
// 案5
enum Type {
    // Unary(TypeId),
    Atom(TypeId),
    Unary(OperId, Link<Type>),
    Binary(OperId, Link<Type>, Link<Type>),
}
```

いやー、ここまでくると項に合わせた方がいい気もしてきた。
```Rust
// 案5
enum Type {
    // Unary(TypeId),
    // Binary(OperId, Link<Type>, Link<Type>),
    Atom(TypeId),
    Mole(OperId, Vec<Link<Type>>),
}
```

そして追加で、Opeもモナドを考慮した内容に変更する。
圏論的には、スキーマは圏ではなく（正確にはSchとCatの圏同値）、
ここではインデックス圏からの関手とみなすイメージになる。

```Rust
type OpeId = usize;
struct Ope {
    id: OpeId,
    dom: Link<Type>,
    cod: Link<Type>,
}
```

単純にはモナドIDを追加する。さらに、関手としてのモナドは上記の項として表せる。
```Rust
type MonadId = usize;
struct Ope {
    id: OpeId,
    monad: MonadId,
    dom: Link<Type>,
    cod: Link<Type>,
}
```

関手はまだ考えていないが、Enumのほうがいいのかも、と思い始めてきた。

```Rust
enum Functor {
    Monad(MonadId),
    // SIGMA
    // PI
    // DELTA
    // PUSHOUT
    // PULLBACK?
}
```