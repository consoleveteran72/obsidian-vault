Date: 2026-12-23
Tags: #definíció, #logika

## Definíció

Tetszőleges $F$ ítéletre és $x$ individuumváltozóra definiáljuk az alábbi ítéleteket:

* (a) „minden $x$-re $F$”, melynek neve **univerzális kvantifikáció** és jele $(\forall x)F$,
* (b) „létezik $x$, hogy $F$”, melynek neve **egzisztenciális kvantifikáció** és jele $(\exists x)F$.

## Példa

Minden ítélet, amely egy adott individuumtartomány elemeiről állít valamit, formalizálható. (Az előző példa predikátumait használjuk, individuumtartomány $\mathbb{Z}$. [[Prédikátum, individuumváltozó, individuumtartomány]])

* (a) „Tetszőleges $a$, $b$ és $c$ egész számokra, ha $a \mid b$ és $b \mid c$, akkor $a \mid c$.”

  $$(\forall a)(\forall b)(\forall c)((O(a, b) \land O(b, c)) \rightarrow O(a, c)).$$

  ($(\forall a, b, c)$-t írhatunk/szokás írni $(\forall a)(\forall b)(\forall c)$ helyett)
* (b) „Az $a$ egész szám akkor és csak akkor osztója a $b$ egész számnak, ha létezik olyan $c$ egész szám, hogy $a \cdot c = b$.”

  $$(\forall a, b)(O(a, b) \leftrightarrow (\exists c)M(a, c, b)).$$

* (c) „Minden prímszám felbonthatatlan.” $(\forall a)(P(a) \rightarrow F(a))$.

Related concepts:
[[Index - Diszkrét matematika]]

Source:
