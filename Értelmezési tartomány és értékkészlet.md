Date: 2026-12-24
Tags: #definíció, #megfeleltetés

## Definíció

A $\rho \subseteq A \times B$ megfeleltetés **értelmezési tartománya** az $\{a \in A \mid (\exists b \in B)((a, b) \in \rho)\}$ halmaz, **értékkészlete** pedig a $\{b \in B \mid (\exists a \in A)((a, b) \in \rho)\}$ halmaz.

## Példa

*(a)* Vegyük a $\rho = \{(x, y) \in \mathbb{R} \times \mathbb{R} \mid x = y^2\}$ megfeleltetést a valós számok halmazán. Ekkor $\rho$ értelmezési tartománya $\mathbb{R}_0^+$, az értékkészlete pedig $\mathbb{R}$.


*(b)* Legyen $\tau = \{(x, y) \in \mathbb{R} \times \mathbb{R} \mid x^2 + y^2 + xy \le 2\} \subseteq \mathbb{R} \times \mathbb{R}$.

$$D(\tau) = R(\tau) = \left[-2\sqrt{2/3};\, 2\sqrt{2/3}\right]$$



*(c)* Legyen $A = \{5, 6, 7, 17, \text{kék}, \text{kobra}, \text{zsiráf}\}$, $B = \{1, 5, 6, \text{bükk}, \text{sál}, \text{tél}, \text{Vuk}\}$ és

$$\begin{aligned}
\gamma = \{&(1, 7), (5, 5), (5, 7), (5, \text{kék}), (6, 5), (6, 6), \\
&(6, \text{zsiráf}), (\text{bükk}, 17), (\text{sál}, \text{kobra}), (\text{tél}, 5), (\text{tél}, 7), \\
&(\text{Vuk}, \text{kék})\} \subseteq A \times B.
\end{aligned}$$
![[Megfeleltetés kép.png]]

*(d)* Legyen $D = \{-5, -4, -3, -2, -1, 0, 1\}$ és

$$\begin{aligned}
\delta = \{&(-5, -5), (-5, -4), (-5, -3), (-5, -2), (-5, -1), \\
&(-5, 0), (-5, 1), (-4, -5), (-4, -3), (-4, -2), \\
&(-4, -1), (-4, 0), (-4, 1), (-3, -5), (-3, -4), \\
&(-3, -2), (-3, -1), (-3, 0), (-3, 1), (-2, -5), \\
&(-2, -4), (-2, -3), (-2, 1), (-1, -5), (0, -5), \\
&(1, -5)\} \subseteq D \times D.
\end{aligned}$$


Related concepts:
[[Index - Diszkrét matematika]]

Source:
