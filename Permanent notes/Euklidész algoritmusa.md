Date: 2026-12-21
Tags: #tétel

## Tétel 

Bármely két egész számnak van legnagyobb közös osztója.

Legyenek $a$ és $b \neq 0$ egész számok. Az $r_0 = a$ és $r_1 = b$ egész számokon végrehajtott euklideszi algoritmus maradékos osztások ismételt elvégzését jelenti:

$$\begin{aligned}
r_0 &= q_1 r_1 + r_2 && (0 < |r_2| < |r_1|) \\
r_1 &= q_2 r_2 + r_3 && (0 < |r_3| < |r_2|) \\
&\;\vdots \\
r_k &= q_{k+1} r_{k+1} + r_{k+2} && (0 < |r_{k+2}| < |r_{k+1}|) \\
&\;\vdots \\
r_{n-2} &= q_{n-1} r_{n-1} + r_n && (0 < |r_n| < |r_{n-1}|) \\
r_{n-1} &= q_n r_n + r_{n+1}. && (r_{n+1} = 0)
\end{aligned}$$

Az eljárás véges számú lépés után véget ér, azaz létezik olyan $n$ természetes szám, hogy $r_{n+1} = 0$. Ekkor az utolsó nemnulla maradék ($r_n$) legnagyobb közös osztója az $a$ és $b$ egészeknek.

## Példa

Legyen $a = 12\,345$ és $b = -345$. Ekkor $r_0 = 12\,345$ és $r_1 = -345$.

### Standard maradékos osztással

$$\begin{aligned}
12\,345 &= (-345) \cdot (-35) + 270 \\
-345 &= 270 \cdot (-2) + 195 \\
270 &= 195 \cdot 1 + 75 \\
195 &= 75 \cdot 2 + 45 \\
75 &= 45 \cdot 1 + 30 \\
45 &= 30 \cdot 1 + \mathbf{15} \\
30 &= 15 \cdot 2 + 0
\end{aligned}$$

### Legkisebb abszolút értékű maradékkal

$$\begin{aligned}
12\,345 &= (-345) \cdot (-36) + (-75) \\
-345 &= (-75) \cdot (-5) + 30 \\
-75 &= 30 \cdot (-3) + \mathbf{15} \\
30 &= 15 \cdot 2 + 0
\end{aligned}$$

Ezért $\operatorname{lnko}(12\,345, -345) \sim 15$.

## Példa (Visszafejtés)

$$\begin{aligned}
12\,345 &= (-345) \cdot (-35) + 270 &&\rightarrow\quad \mathbf{15} = 9a + 322b \\
-345 &= 270 \cdot (-2) + 195 &&\rightarrow\quad \mathbf{15} = 7 \cdot (-345) + 9 \cdot 270 \\
270 &= 195 \cdot 1 + 75 &&\rightarrow\quad \mathbf{15} = (-5) \cdot 270 + 7 \cdot 195 \\
195 &= 75 \cdot 2 + 45 &&\rightarrow\quad \mathbf{15} = 2 \cdot 195 - 5 \cdot 75 \\
75 &= 45 \cdot 1 + 30 &&\rightarrow\quad \mathbf{15} = (-1) \cdot 75 + 2 \cdot 45 \\
45 &= 30 \cdot 1 + \mathbf{15} &&\rightarrow\quad \mathbf{15} = 1 \cdot 45 - 1 \cdot 30 \\
30 &= 15 \cdot 2 + 0
\end{aligned}$$

Ezért $\operatorname{lnko}(12\,345, -345) \sim 15 = 9 \cdot 12\,345 + 322 \cdot (-345)$, és $\operatorname{lnko}(12\,345, -345) \sim -15 = (-9) \cdot 12\,345 + (-322) \cdot (-345)$.

## Következmény

Legyen $d$ az $a$ és $b$ egészek legnagyobb közös osztója. Ekkor $d$ kifejezhető a két egész szám „lineáris kombinációjaként”, azaz léteznek olyan $u$ és $v$ egészek, hogy $d = ua + vb$.

## Példa

Az euklideszi algoritmust „visszafejtve”:

$$\operatorname{lnko}(12\,345, -345) \sim 15 = 9 \cdot 12\,345 + 322 \cdot (-345).$$




Related concepts:
[[Index - Diszkrét matematika]]

Source:
