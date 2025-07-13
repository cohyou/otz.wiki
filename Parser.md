# 方針
パーサコンビネーターとしてcombineを使っている。
# TODO
## type
- [x] Unary
- [ ] Binary
## oper
- [x] oper名,cod,dom
- [ ] type parserを使ってcod/domにbinaryも使用可能に
## context
- [x] var1つ
- [ ] var複数、違うtype
- [ ] var複数、同じtype
## term inner
- [ ] var
- [ ] oper（再帰なし
- [ ] oper（再帰あり
- [ ] 後置ドット記法
- [ ] 中置記法（2項のみ）
- [ ] 中置記法（同一演算子間の優先順位あり）
- [ ] 中置記法（複数演算子間の優先順位あり）
## equation
- [ ] equation
## まとめる
- [ ] signature
- [ ] theory（必要か？
- [ ] schema
- [ ] それぞれ記述順を自由に変更可能（sort->oper->ruleの順に読んでいく）
## instance
- [ ] 構文を考える
- [ ] データ構造を考える（monadを考慮する）
- [ ] 永続化を考える（cbor,serde
- [ ] 実装
## 関手
- [ ] スキーマ射
### query
- [ ] eval
- [ ] coeval
- [ ] 値としての(v, t)、値と属する型のタプル
- [ ] pi
- [ ] sigma
- [ ] query
### グロタンティーク構成
- [ ] 要素の圏
- [ ] pivot
- [ ] copivot
- [ ] 依存型
### monad
- [ ] モナドの下準備
- [ ] 全体(maybe
- [ ] 全体(exception
- [ ] 全体(state
- [ ] 一部だけをモナドの型にする
### 発展
- [ ] pushout
- [ ] pullback
## others
- 型名の最初は大文字、の制限をつけるかどうか
# スキーマ定義の例
```
#sort Emp
#sort Dept

#func mgr : Emp -> Emp
#func wrk : Emp -> Dept
#func sec : Dept -> Emp
#func last : Emp -> Str
#func name : Dept -> Str
#func sal : Emp -> Int

#rule e : Emp | e.mgr.mgr = e.mgr
#rule e : Emp | e.mgr.wrk = e.wrk
#rule d : Dept | d.sec.wrk = d
#rule e : Emp | (e.sal <= e.mgr.sal) = true
```
