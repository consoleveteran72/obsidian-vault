Date: 2026-12-22
Tags: #tétel, #logika

## Tétel 

Minden formulához létezik vele logikailag ekvivalens **teljes diszjunktív normálforma**, amely a tagok sorrendjétől eltekintve egyértelműen meghatározott.

## Példa

Legyen $F = \neg\Big(((A \leftrightarrow C) \to (B \to (A \land D))) \lor C\Big)$. Ekkor $F$ igazságtáblázata:

| $A$ | $B$ | $C$ | $D$ | $F$ |
| :-: | :-: | :-: | :-: | :-: |
| $h$ | $h$ | $h$ | $h$ | $h$ |
| $h$ | $h$ | $h$ | $i$ | $h$ |
| $h$ | $h$ | $i$ | $h$ | $h$ |
| $h$ | $h$ | $i$ | $i$ | $h$ |
| $h$ | $i$ | $h$ | $h$ | $i$ |
| $h$ | $i$ | $h$ | $i$ | $i$ |
| $h$ | $i$ | $i$ | $h$ | $h$ |
| $h$ | $i$ | $i$ | $i$ | $h$ |
| $i$ | $h$ | $h$ | $h$ | $h$ |
| $i$ | $h$ | $h$ | $i$ | $h$ |
| $i$ | $h$ | $i$ | $h$ | $h$ |
| $i$ | $h$ | $i$ | $i$ | $h$ |
| $i$ | $i$ | $h$ | $h$ | $h$ |
| $i$ | $i$ | $h$ | $i$ | $h$ |
| $i$ | $i$ | $i$ | $h$ | $h$ |
| $i$ | $i$ | $i$ | $i$ | $h$ |


Így $F$ igazságértéke pontosan akkor igaz, ha $A, C, D$ hamis és $B$ igaz, vagy $A, C$ hamis és $B, D$ igaz. Ezért $F$ teljes diszjunktív normálformája:

$$((\neg A) \land B \land (\neg C) \land (\neg D)) \lor ((\neg A) \land B \land (\neg C) \land D).$$

Megjegyezzük, hogy $F \equiv (\neg A) \lor B \lor (\neg C)$, azaz $F$ igazságértéke nem függ a $D$ ítéletváltozótól.



Related concepts:
[[Index - Diszkrét matematika]]

Source:
