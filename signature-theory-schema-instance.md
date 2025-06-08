いったんここまでの定義をまとめる。

```Rust
enum Type {
    Unary(TypeId),
    Binary(OperId, Link<Type>, Link<Type>),
}

struct Ctxt(List<Type>);

type OpeId = usize;
struct Ope {
    id: OpeId,
    dom: Link<Type>,
    cod: Link<Type>,
}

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

次が等式。こうなるとTermInnerこそがTermな気がするが。
そしてシグネチャ。

```Rust
struct Equation {
    context: Ctxt,
    left: TermInner,
    right: TermInner,
}

struct Theory {
    types: List<Type>,
    opes: List<Ope>,
    eqs: List<Equation>,
}
```

では、schema/instanceはどうなる？
schemaは、theoryを拡張したものだが、今度はentityとattributeを区別する必要がある。

```Rust
struct Schema {
    theory: Theory,
    entities: List<Type>,
    fkeys: List<Ope>,
    attrs: List<Ope>,
}

struct Instance {
    schema: Schema,
    elems: Ctxt,
}
```
