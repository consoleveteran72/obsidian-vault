Date: 2026-12-22
Tags: #definíció, #logika

## Definíció

Az $F$ formulát **diszjunktív normálformának** nevezzük, ha

$$F = K_1 \lor \cdots \lor K_t$$

alakú, ahol a $K_1, \dots, K_t$ formulák mindegyike változóknak vagy változók negáltjainak konjunkciója.

Az $A_1, \dots, A_n$ változókból felépített $K_1 \lor \cdots \lor K_t$ diszjunktív normálforma **teljes**, ha a $K_1, \dots, K_t$ formulák páronként különböző $n$-tagú konjunkciók, amelyekben az $A_1, \dots, A_n$ ítéletváltozók mindegyike szerepel negálva vagy negálatlanul (ún. **elemi konjunkciós tag**).

## Példa

Tekintsük az $A, B, C$ változókból felépített alábbi formulákat:

* $A \land (\neg B)$ (diszjunktív normálforma)
* $A \land (\neg B) \land C$ (teljes diszjunktív normálforma)
* $A \lor B \lor C$ (diszjunktív normálforma)
* $(A \land (\neg B)) \lor (B \land C)$ (diszjunktív normálforma, de nem teljes)
* $(A \land (\neg B) \land C) \lor (A \land B \land C)$ (teljes diszjunktív normálforma)



Related concepts:
[[Index - Diszkrét matematika]]
[[Ítélet fogalma]]

Source:
