Date: 2026-12-22
Tags: #tétel
## Tétel 

Tetszőleges $p$ prímszámra $(p - 1)! \equiv -1 \pmod{p}$.

A Wilson-tétel állítása $p = 2$ esetén nyilvánvalóan igaz, ezért a továbbiakban feltehetjük, hogy $p$ páratlan.

### Bizonyítás

* 1. Tetszőleges $a$ elemnek ($1 \leqslant a \leqslant p - 1$) van inverze modulo $p$.
* 2. Az $a$ elemnek pontosan akkor inverze $a$ (azaz önmaga) modulo $p$, ha $a = 1$ vagy $a = p - 1$.
* 3. A $\{2, 3, \dots, p - 2\}$ halmaz elemeit párokba soroljuk, egy párba tartozik $a$ és $a^{-1}$, ha egymás inverzei modulo $p$.
* 4. Ekkor
  $$(p - 1)! = 1 \cdot (2 \cdot 2^{-1}) \dots ((p - 2)(p - 2)^{-1}) \cdot (p - 1) \equiv -1 \pmod{p}.$$



Related concepts:
[[Index - Diszkrét matematika]]

Source:
