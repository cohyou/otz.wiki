混乱してきたので書いて整理
-
まず、Ctxtを扱う構造体の定義。

```rust
pub struct CtxtTable {
    pub vars: RefCell<HashMap<CtxtId, SymbolTable<VarId>>>,
    pub generator: AsyncIncrement<CtxtId>,
}
```
例として、以下のコンテキストをパースしていく。
```rust
"x: Int p q: Bool"
```

- 最初はvarsは空っぽ、CtxtId.current()=1で初期化される。
- 変数`x`を読む前に、新しいコンテキストを準備する。
  - 正しくパースできたのを確認してからコンテキストを用意する方法もあるが、いったんは先に準備する方法を取る。
- 準備のため、具体的には以下のようにして、新しいSymbolTableを「振り出す」。
  - CtxtId.pull()してCtxtIdを取得する
  - vars.insertする。Keyは上記のCtxtId、Valueは新しいSymbolTable.
  - とやりたいのだが、実際にやってみると、最初にSymbolTableを作っても外に渡せない。
  - どうやら、あくまでCtxtTableごと引き回さないといけないようだ。 