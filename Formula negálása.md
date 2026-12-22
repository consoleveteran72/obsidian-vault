Date: 2026-12-22
Tags: #tétel, #logika
## Tétel

Legyen $F$ olyan formula, amelyben csak a negáció, konjunkció és diszjunkció logikai műveletek fordulnak elő. Legyen $F^*$ az a formula, amelyet az $F$-ből úgy kapunk, hogy

* minden $\lor$ jelet $\land$-re cserélünk
* minden $\land$ jelet $\lor$-re cserélünk
* minden $A$ negálatlan ítéletváltozót $(\neg A)$-ra cserélünk
* minden $(\neg A)$ negált ítéletváltozót $A$-ra cserélünk

Ekkor $\neg F \equiv F^*$.

## Példa

Legyen $F = A \land (\neg(B \lor (\neg C)))$. Ekkor
$$F^* = (\neg A) \lor (\neg((\neg B) \land C)) \equiv (\neg A) \lor (B \lor (\neg C)) \equiv \neg F.$$



Related concepts:
[[Index - Diszkrét matematika]]

Source:
