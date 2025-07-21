- 主に、表記法の設定。とはいえ、CSVかJSONでもよい。むしろそのほうが書きやすい。
- これまでの表記を踏襲するなら以下のようなイメージ。
```
#schema s

#elem e1 e2 e3 e4 e5 e6 e7: Emp
#elem d1 d2 d3: Dept

#data e1.last = "Gauss"
#data e2.last = "Noether"
#data e3.last = "Einstein"
#data e4.last = "Turing"
#data e5.last = "Newton"
#data e6.last = "Euclid"
#data e7.last = "Hypatia"

#data e1.wrk = d3
#data e2.wrk = d2
#data e3.wrk = d1
#data e4.wrk = d2
#data e5.wrk = d3
#data e6.wrk = d2
#data e7.wrk = d2

#data e1.mgr = e1
#data e2.mgr = e4
#data e3.mgr = e3
#data e4.mgr = e4
#data e5.mgr = e1
#data e6.mgr = e7
#data e7.mgr = e7

#data e1.sal = 250
#data e2.sal = 200
#data e3.sal = 300
#data e4.sal = 400
#data e5.sal = 100
#data e6.sal = 150
#data e7.sal = x

#data d1.name = HR
#data d2.name = Admin
#data d3.name = IT

#data d1.sec = e3
#data d2.sec = e6
#data d3.sec = e5
```

でもあまりにもあまりにもなので。
```yaml
Emp:
  - id: e1 
    last: Gauss
    wrk: d3
    mgr: e1
    sal: 250
  - id: e2
    last: Noether
    wrk: d2
    mgr: e3
    sal: 300
  - id: e3
    last: EinStein
    wrk: d1
    mgr: e3
    sal: 200
  - id: e4
    last: Turing
    wrk: d2
    mgr: e4
    sal: 400
  - id: e5
    last: Newton
    wrk: d3
    mgr: e1
    sal: 100
  - id: e6
    last: Euclid
    wrk: d2
    mgr: e7
    sal: 150
  - id: e7
    last: Hypatia
    wrk: d2
    mgr: e7
    sal: x
Dept:
  - id: d1
    name: HR
    sec: e3
  - id: d2
    name: Admin
    sec: e6
  - id: d3
    name: IT
    sec: e5
```

そもそもが表にした表がいいですね…
```
Emp
id last wrk mgr sal
e1 Gauss d3 e1 250
e2 Noether d2 e4 200
e3 Einstein d1 e3 300
e4 Turing d2 e4 400
e5 Newton d3 e1 100
e6 Euclid d2 e7 150 
e7 Hypatia d2 e7 x

Dept
id name sec
d1 HR e3
d2 Admin e6
d3 IT e5
```