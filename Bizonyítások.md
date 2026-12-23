Date: 2026-12-23
Tags: #definíció, #logika, #prédikátumkalkulus
## Definíció

* **Feltételes bizonyításról** beszélünk akkor, amikor az $\mathcal{A} \models B \rightarrow C$ következtetés helyett az $\mathcal{A} \cup \{B\} \models C$ következtetést bizonyítjuk.
* **Indirekt bizonyításról** beszélünk akkor, amikor az $\mathcal{A} \models B$ következtetés helyett az $\mathcal{A} \cup \{\neg B\} \models h$ következtetést bizonyítjuk.
* **Kontrapozícióval való bizonyításról** beszélünk akkor, amikor az $\mathcal{A} \cup \{B\} \models C$ következtetés helyett az $\mathcal{A} \cup \{\neg C\} \models \neg B$ következtetést bizonyítjuk.

## Példa (Feltételes bizonyítás)

**Áll.** Legyen $p$ prímszám. Ha $p \equiv 1 \pmod 4$, akkor vannak olyan $a$ és $b$ egész számok, hogy $p = a^2 + b^2$.

**Biz.** Tegyük fel, hogy $p \equiv 1 \pmod 4$. … **Q.E.D.**

$$P(p) \models M(p) \rightarrow (\exists a)(\exists b)(p = f(a, b))$$
$$\Updownarrow$$
$$P(p), M(p) \models (\exists a)(\exists b)(p = f(a, b))$$

## Példa (Indirekt bizonyítás)

**Áll.** Végtelen sok prímszám van.

**Biz.** Tegyük fel, hogy a prímszámok száma véges. … **Q.E.D.**

$$\emptyset \models |\mathbb{P}| = \infty$$
$$\Updownarrow$$
$$\underbrace{\neg(|\mathbb{P}| = \infty)}_{|\mathbb{P}| < \infty} \models h$$

## Példa (Kontrapozíció)

1. **Áll.** Tetszőleges $a, b, c$ természetes számokra, ha $a \nmid bc$, akkor $a \nmid b$.
   **Biz.** Legyenek $a, b, c$ természetes számok, amelyekre nem teljesül, hogy $a \nmid b$. … **Q.E.D.**


2. **Áll.** Tetszőleges $n$ egész számra, ha $2^n - 1$ prímszám, akkor $n$ prímszám.
   **Biz.** Legyen $n$ természetes szám. Tegyük fel, hogy $n$ nem prím-szám. … **Q.E.D.**



Related concepts:
[[Index - Diszkrét matematika]]

Source:
