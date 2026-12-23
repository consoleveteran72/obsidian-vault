Date: 2026-12-22
Tags: #definíció, #ítéletkalkulus

## Definíció

Tetszőleges $A$ és $B$ ítéletre definiáljuk az alábbi **összetett ítéleteket**:

* (a) $A$ **negációja** a „nem $A$” ítélet (jel.: $\neg A$),
* (b) $A, B$ **konjunkciója** az „$A$ és $B$” ítélet (jel.: $A \land B$),
* (c) $A, B$ **diszjunkciója** az „$A$ vagy $B$” ítélet (jel.: $A \lor B$),
* (d) $A, B$ **implikációja** a „ha $A$, akkor $B$” ítélet (jel.: $A \to B$),
* (e) $A, B$ **ekvivalenciája** az „akkor és csak akkor $A$, ha $B$” ítélet (jel.: $A \leftrightarrow B$).

Ha egy ítélet nem összetett ítélet, akkor **prímítéletnek** nevezzük.


Az előző definícióban bevezetett öt logikai művelet művelettáblázatai a következők, amely segítségével összetett ítéletek logikai értéke is kiszámítható:

| $A$ | $\neg A$ |
| :---: | :---: |
| $h$ | $i$ |
| $i$ | $h$ |

| $A$ | $B$ | $A \land B$ | $A \lor B$ | $A \to B$ | $A \leftrightarrow B$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $h$ | $h$ | $h$ | $h$ | $i$ | $i$ |
| $h$ | $i$ | $h$ | $i$ | $i$ | $h$ |
| $i$ | $h$ | $h$ | $i$ | $h$ | $h$ |
| $i$ | $i$ | $i$ | $i$ | $i$ | $i$ |[cite: 20]

## Példa

1. 
A mindennapi életben a „vagy” kötőszót kétféle értelemben is szokás használni:

* $L$: Kávét hoz, vagy álmos. (**Megengedő vagy**: akár mind a kettő megtörténhet.)
* $M$: Gyalog megy, vagy biciklizik. (**Kizáró vagy**: csak az egyik történhet meg.)

Az „$A$ kizáró vagy $B$” ítélet alatt az $(A \lor B) \land (\neg(A \land B))$ ítéletet értjük.

2. 

A „csak akkor $A$, ha $B$”, „$B$ szükséges feltétele $A$-nak”, „$A$ elegendő feltétele $B$-nek” és „ha $A$, akkor $B$” ítéletek mind ugyanazt jelentik, ahogy ezt a következő ítéletek mutatják:

* $N$: Csak akkor megyek az uszodába, ha süt a nap.
* $O$: A napsütés szükséges feltétele az uszodába menésnek.
* $P$: Az uszodába menés elegendő feltétele a napsütésnek.
* $Q$: Ha megyek az uszodába, akkor süt a nap.


Related concepts:
[[Index - Diszkrét matematika]]
[[Ítélet fogalma]]

Source:
