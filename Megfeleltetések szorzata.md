Date: 2026-12-24
Tags: #definíció, #megfeleltetés

## Definíció

Ha a $\rho \subseteq A \times B$ megfeleltetés érkezési halmaza megegyezik a $\sigma \subseteq B \times C$ megfeleltetés indulási halmazával, akkor definiáljuk a $\rho \circ \sigma \subseteq A \times C$ **szorzatukat** a

$$\rho \circ \sigma = \{(a, c) \in A \times C \mid (\exists b \in B)((a, b) \in \rho \land (b, c) \in \sigma)\}$$

összefüggéssel.

## Példa

Legyen $A = [-1; 1]$ és

$$\sigma = \{(x, y) \in A \times A \mid x^2 + 2y^2 = 1\} \subseteq A \times A$$

megfeleltetést $A$-ból $A$-ba.


Ekkor $\sigma \circ \sigma \subseteq A \times A$ és

$$\begin{aligned}
\sigma \circ \sigma &= \{(x, y) \mid (\exists z \in A)((x, z) \in \sigma \land (z, y) \in \sigma)\} \\
&= \{(x, y) \mid (\exists z \in A)(x^2 + 2z^2 = 1 \text{ és } z^2 + 2y^2 = 1)\}.
\end{aligned}$$

Célunk az, hogy „megszabaduljunk” $z$-től. Tfh. $(x, y) \in \sigma \circ \sigma$. Ekkor a fentiek szerint van olyan $z \in A$, hogy $x^2 + 2z^2 = 1$ és $z^2 + 2y^2 = 1$, azaz $4y^2 - x^2 = 1$.



Legyen

$$H = \{(x, y) \in A \times A \mid 4y^2 - x^2 = 1\}$$

Ekkor $\sigma \circ \sigma \subseteq H$.

Tfh. $(x, y) \in H$, azaz $x, y \in A$ és $4y^2 - x^2 = 1$. Legyen $z = \sqrt{\frac{1 - x^2}{2}}$. Ekkor $z \in A$ és $(x, z), (z, y) \in \sigma$ következtében $(x, y) \in \sigma \circ \sigma$. Így $H \subseteq \sigma \circ \sigma$.

Ezért $\sigma \circ \sigma = H$.


A $\sigma^{-1} \subseteq A \times A$ megfeleltetés:

$$\sigma^{-1} = \{(y, x) \in A \times A \mid y^2 + 2x^2 = 1\}.$$

Tfh. $(x, y) \in \sigma^{-1}\sigma$. Ekkor van olyan $z \in A$, hogy $(x, z) \in \sigma^{-1}$ és $(z, y) \in \sigma$, azaz $(z, x), (z, y) \in \sigma$. Ami azt jelenti, hogy $z^2 + 2x^2 = 1$ és $z^2 + 2y^2 = 1$. Így $x^2 = y^2 \le \frac{1}{2}$.

Kaptunk a $\sigma^{-1} \circ \sigma$-beli elempárokra valamilyen feltételt. Már csak azt kell ellenőrizni, hogy ha ez a feltétel teljesül egy elempárra, akkor az valóban benne van a szorzatban is.


Tfh. az $(x, y) \in A \times A$ elempárra teljesül, hogy $x^2 = y^2 \le \frac{1}{2}$. Ekkor $z = \sqrt{1 - 2x^2} \in A$ és $(z, x), (z, y) \in \sigma$, aminek következtében $(x, z) \in \sigma^{-1}$ és $(z, y) \in \sigma$, ezért $(x, y) \in \sigma^{-1} \circ \sigma$.

Ezzel igazoltuk, hogy $\sigma^{-1}\sigma = \{(x, y) \mid |x| = |y| \le \sqrt{2}/2\}$.


Related concepts:
[[Index - Diszkrét matematika]]

Source:
