Date: 2026-12-22
Tags: #definíció, #logika

## Definíció

Ha adott az ítéletváltozók igazságértéke, akkor a formula igazságértéke a formula felépítése alapján a logikai műveletek segítségével mindig kiszámítható. Ha az ítéletváltozók minden lehetséges értékére a formula igazságértékét kiszámoljuk, akkor megkapjuk a formula **igazságtáblázatát**.

## Példa

1. 

A $T = \neg(A \land (\neg B))$ formula igazságtáblázata (a táblázat utolsó oszlopa) a formula felépítése alapján kiszámolva:

| $A$ | $B$ | $\neg B$ | $A \land (\neg B)$ | $T = \neg(A \land \neg B)$ |
| :---: | :---: | :---: | :---: | :---: |
| $h$ | $h$ | $i$ | $h$ | $i$ |
| $h$ | $i$ | $h$ | $h$ | $i$ |
| $i$ | $h$ | $i$ | $i$ | $h$ |
| $i$ | $i$ | $h$ | $h$ | $i$ |[cite: 21]


2. 
* Ha nem teljesül az, hogy ha taxival megyek, akkor elérem a vonatot, akkor ha eltéved a taxis, akkor nem érem el a vonatot.
* Ha a taxit akkor és csak akkor állítja le a rendőr, ha eltéved a taxis, akkor ha a taxis nem téved el, akkor a rendőr nem állítja le a taxit.

Prímítéletek:

* $A$: „Taxival megyek.”
* $B$: „Elérem a vonatot.”
* $C$: „Eltéved a taxi.”
* $D$: „A rendőr leállítja a taxit.”

Formalizált formulák:

* $\neg(A \to B) \to (C \to \neg B)$
* $(D \leftrightarrow C) \to (\neg C \to \neg D)$

Related concepts:
[[Index - Diszkrét matematika]]

Source:
