Date: 2026-12-24
Tags: #tétel, #halmaz

## Tétel

Tetszőleges $A, B$ halmazokra $|A \times B| = |B \times A|$. Ha $|A| = m$ és $|B| = n$, akkor $|A \times B| = mn$.

## Bizonyítás

$$\psi : \begin{array}{ccc}
(0, 0) & \cdots & (m - 1, 0) \\
(0, 1) & \cdots & (m - 1, 1) \\
\vdots & \cdots & \vdots \\
(0, n - 1) & \cdots & (m - 1, n - 1)
\end{array} \longrightarrow \begin{array}{ccc}
(0, 0)_0 & \cdots & (m - 1, 0)_{m - 1} \\
(0, 1)_m & \cdots & (m - 1, 1)_{2m - 1} \\
\vdots & \cdots & \vdots \\
(0, n - 1)_{(n - 1)m} & \cdots & (m - 1, n - 1)_{nm - 1}
\end{array}$$

$\phi_1 : A \to \mathbf{m}$ és $\phi_2 : B \to \mathbf{n}$ legyenek bijekciók. Ekkor az

$$A \times B \to \mathbf{mn},\quad (a, b) \mapsto (a\phi_1, b\phi_2)\psi$$

leképezés bijekció.


Related concepts:
[[Index - Diszkrét matematika]]

Source:
