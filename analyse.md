- 等式を向き付けて書き換え規則に変換する。
- 以前の実装があるのでそれを貼り付けておく（正直よく覚えていない）。
```rust
fn analyse2(t1: Rc<Term>, t2: Rc<Term>) -> bool {
    lpo_gr(t1, t2)
}

fn lpo_gr(t1: Rc<Term>, t2: Rc<Term>) -> bool {
    lpo_gr_eq(t1.clone(), t2.clone()) && !lpo_gr_eq(t2, t1)
}

fn lpo_gr_eq(t1: Rc<Term>, t2: Rc<Term>) -> bool {
    match (t1.as_ref(), t2.as_ref()) {
        (t, Term::Var(xi)) => occur(xi, t),
        (Term::Var(_), _) => false,
        (Term::Fun(f1, args1), Term::Fun(f2, args2)) => {
            (
                f1 == f2 && 
                lex_gr_eq(lpo_gr_eq, args1.clone(), args2.clone()) && 
                args2.iter().all(|arg2| lpo_gr_eq(t1.clone(), arg2.clone()) ) 
            ) ||
            (
                f1 > f2 &&
                args2.iter().all(|arg2| lpo_gr(t1.clone(), arg2.clone()))
            ) ||
            args1.iter().any(|arg1| lpo_gr_eq(arg1.clone(), t2.clone()))
        }
    }
}

fn lex_gr_eq(gr_eq: fn(Rc<Term>, Rc<Term>) -> bool, ts1: Vec<Rc<Term>>, ts2: Vec<Rc<Term>>) -> bool {
    match ts1.cmp(&ts2) {
        Ordering::Greater => true,
        Ordering::Less => false,
        Ordering::Equal => {
            for (x, y) in ts1.iter().zip(&ts2) {
                if gr_eq(x.clone(), y.clone()) && !gr_eq(y.clone(), x.clone()) {
                    return true;
                } else if !(gr_eq(x.clone(), y.clone()) && gr_eq(y.clone(), x.clone())) {
                    return false;
                }
            }
            true
        }
    }
}
```