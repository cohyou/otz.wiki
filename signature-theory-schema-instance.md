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
    types: Vec<Type>,
    opes: Vec<Ope>,
    eqs: Vec<Equation>,
}
```

では、schema/instanceはどうなる？
schemaは、theoryを拡張したものだが、今度はentityとattributeを区別する必要がある。

```Rust
struct Schema {
    theory: Theory,
    entities: Vec<Type>,
    fkeys: Vec<Ope>,
    attrs: Vec<Ope>,
    constraints: Vec<Equation>,
}

struct Instance {
    schema: Schema,
    elems: Ctxt,
    eqs: Vec<Equation>,
}
```
