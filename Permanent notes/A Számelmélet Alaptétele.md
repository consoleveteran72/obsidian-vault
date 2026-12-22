Date: 2026-12-22
Tags: #tétel, #prímszám

## Tétel 

Bármely $n \geqslant 2$ természetes szám felbontható prímszámok szorzatára, és ez a felbontás a tényezők sorrendjétől eltekintve egyértelmű.

## Következmény

(a) Minden $n \geqslant 2$ természetes szám felírható

$$n = p_1^{\alpha_1} \cdots p_t^{\alpha_t}$$

alakban, ahol $t \in \mathbb{N}$, $p_1, \dots, p_t$ páronként különböző prímszámok és $\alpha_1, \dots, \alpha_t \in \mathbb{N}$. Ez az $n$ természetes szám **prímhatványtényezős felbontása**, amely a prímhatványok sorrendjétől eltekintve egyértelmű.

## Példa

- (a) $2020 = 2 \cdot 2 \cdot 5 \cdot 101$,
- (b) $1048575 = 3 \cdot 5 \cdot 5 \cdot 11 \cdot 31 \cdot 41$,
- (c) $123456789101112131415161718192021222324252627 =$.

$$123456789101112131415161718192021222324252627 = 3^3 \cdot 19^2 \cdot 4547 \cdot 68891 \cdot 40434918154163992944412000742833$$



(b) Legyen az $m, n \geqslant 2$ természetes számok „prímhatványtényezős felbontása”

$$m = p_1^{\alpha_1} \cdots p_t^{\alpha_t} \qquad \text{és} \qquad n = p_1^{\beta_1} \cdots p_t^{\beta_t}$$

(azokat a prímszámokat, amelyek csak az egyik számban fordulnak elő, a másik számban nulla kitevővel tüntetjük fel). Ekkor teljesülnek az alábbiak:

- (b1) $m$ pontosan akkor osztója $n$-nek, ha $\alpha_i \leqslant \beta_i$ teljesül minden $i$-re ($1 \leqslant i \leqslant t$),
- (b2) $\operatorname{lnko}(m, n) = p_1^{\min(\alpha_1, \beta_1)} \cdots p_t^{\min(\alpha_t, \beta_t)}$,
- (b3) $\operatorname{lkkt}(m, n) = p_1^{\max(\alpha_1, \beta_1)} \cdots p_t^{\max(\alpha_t, \beta_t)}$.



Tetszőleges $m$ és $n$ természetes számoknak létezik legkisebb közös többszöröse, továbbá teljesül a

$$\operatorname{lnko}(m, n) \cdot \operatorname{lkkt}(m, n) \sim mn$$

egyenlőség.


Related concepts:
[[Index - Diszkrét matematika]]
[[Legnagyobb közös osztó (LNKO)]]
[[Legkisebb közös többszörös (LKKT)]]

Source:
