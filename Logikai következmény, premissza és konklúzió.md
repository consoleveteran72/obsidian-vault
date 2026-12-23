Date: 2026-12-23
Tags: #definíció, #logika, #prédikátumkalkulus

## Definíció

Legyen $\mathcal{A}$ formulák véges vagy végtelen halmaza, és $B$ formula. Azt mondjuk, hogy **$B$ logikai következménye** az $\mathcal{A}$ formulahalmaznak, és ezt $\mathcal{A} \models B$-vel jelöljük, ha tetszőleges értéket adva az ítéletváltozóknak (vagy a predikátumkalkulus esetén tetszőleges individuumtartományt és interpretációt véve) minden olyan esetben, amikor az $\mathcal{A}$-beli formulák mindegyike igaz, $B$ is igaz. Az $\mathcal{A}$ formulahalmaz elemeit **premisszáknak**, $B$-et pedig **konklúziónak** nevezzük.

## Példa

Tekintsük az alábbi következtetést az ítéletkalkulusban: „Ha 4 osztható 2-vel, akkor 4 páros. Ha 4 páros, akkor 44 is páros. 44 páros. Tehát 4 páros.” Vajon logikai következménye-e az utolsó állítás az őt megelőzőknek?



Tekintsük az alábbi következtetést a predikátumkalkulusban: „$x$ akkor és csak akkor osztója $y$-nak, ha létezik olyan $z$, hogy $x \cdot z = y$. Tehát, ha $x$ osztója $y$-nak és $y$ osztója $z$-nek, akkor $x$ osztója $z$-nek”.



Legyen $\{0, 1, 2\}$ az individuumtartomány, a szorzásjel ($\cdot$) és az $O$ predikátumjel interpretációi a következők

| $\cdot$ | $0$ | $1$ | $2$ |
| :---: | :---: | :---: | :---: |
| $0$ | $0$ | $1$ | $0$ |
| $1$ | $0$ | $0$ | $2$ |
| $2$ | $0$ | $0$ | $0$ |

| $O$ | $0$ | $1$ | $2$ |
| :---: | :---: | :---: | :---: |
| $0$ | $i$ | $i$ | $h$ |
| $1$ | $i$ | $h$ | $i$ |
| $2$ | $i$ | $h$ | $h$ |



Ekkor a premissza teljesül (függetlenül attól, hogy hogyan adunk értéket a konkúzióban szereplő szabad változóknak, mivel a premissza zárt formula), a konkúzió viszont nem, például az $x = 0$, $y = 1$ és $z = 2$ értékadásnál.

Nyilvánvalóan az a gond, hogy a szorzásjel interpretációja nem asszociatív. Ha felvennénk a premisszák közé a $(\forall x, y, z)(x \cdot (y \cdot z) = (x \cdot y) \cdot z)$ formulát, akkor a következtetés már helyes lenne. (Megjegyezzük, hogy a pozitív egészek halmazán a hatványozás szintén nem asszociatív, de mégis teljesül a konkúzió ott.)


Related concepts:
[[Index - Diszkrét matematika]]

Source:
