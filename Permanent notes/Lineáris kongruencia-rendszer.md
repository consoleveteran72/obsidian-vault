Date: 2026-12-22
Tags: #definíció
## Definíció

Adott $a_i, b_i, n_i$ ($1 \leqslant i \leqslant k$) egész számok esetén az

$$\begin{aligned}
a_1 x &\equiv b_1 \pmod{n_1} \\
a_2 x &\equiv b_2 \pmod{n_2} \\
&\ \ \vdots \\
a_k x &\equiv b_k \pmod{n_k}
\end{aligned}$$

„egyenletrendszert” **lineáris kongruencia-rendszernek** nevezzük, ahol az $x$ ismeretlen értékét az egész számok között keressük.

## Megjegyzés

Ha az előző lineáris kongruencia-rendszernek van megoldása, akkor az egyes lineáris kongruenciák külön-külön is megoldhatók, azaz $\operatorname{lnko}(a_i, n_i) \mid b_i$ teljesül minden $i$-re ($1 \leqslant i \leqslant k$), és ekkor a kongruencia-rendszer a következő alakra hozható:

$$\begin{aligned}
x &\equiv c_1 \pmod{m_1} \\
x &\equiv c_2 \pmod{m_2} \\
&\ \ \vdots \\
x &\equiv c_k \pmod{m_k}.
\end{aligned}$$

## Lemma

Az

$$\begin{aligned}
x &\equiv c_1 \pmod{m_1} \\
x &\equiv c_2 \pmod{m_2}
\end{aligned}$$

lineáris kongruencia-rendszer akkor és csak akkor oldható meg, ha $\operatorname{lnko}(m_1, m_2) \mid c_1 - c_2$. Ha a kongruencia-rendszernek van megoldása, akkor a megoldás modulo $\operatorname{lkkt}(m_1, m_2)$ egyértelműen meghatározott.


Related concepts:
[[Index - Diszkrét matematika]]
[[Lineáris kongruencia]]

Source:
