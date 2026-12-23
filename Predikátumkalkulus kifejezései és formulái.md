Date: 2026-12-23
Tags: #definíció, #logika

## Definíció

Rögzítsük a függvényjelek $\mathcal{F}$ és a predikátumjelek $\mathcal{P}$ halmazát, illetve ezen jelek változóinak számát (aritását). Ekkor a predikátumkalkulus (elsőrendű nyelv) **kifejezései** a következők:

* (k₁) az individuumváltozók, valamint a $0$-változós függvényjelek mindegyike kifejezés,
* (k₂) ha $t_1, \dots, t_n$ kifejezések és $f \in \mathcal{F}$ $n$-változós függvényjel, akkor $f(t_1, \dots, t_n)$ is kifejezés, és
* (k₃) minden kifejezés (k₁) és (k₂) véges számú alkalmazásával kapható meg.


A predikátumkalkulus (első rendű nyelv) **formulái** a következők:

* (p₁) ha $t_1, \dots, t_n$ kifejezések és $P \in \mathcal{P}$ $n$-változós predikátumjel, akkor $P(t_1, \dots, t_n)$ **prímformula**,
* (p₂) ha $F$ és $G$ formulák, valamint $x$ individuumváltozó, akkor $(\neg F)$, $(F \land G)$, $(F \lor G)$, $(F \rightarrow G)$, $(F \leftrightarrow G)$, $((\forall x)F)$, $((\exists x)F)$ mindegyike **összetett formula**, és
* (p₃) minden formula (p₁) és (p₂) véges számú alkalmazásával kapható meg.


## Példa

Tartalmazza $\mathcal{F} = \{\cdot\}$ a szokásos 2-változós szorzás függvényjelet és $\mathcal{R} = \{=\}$ a szokásos 2-változós egyenlőség predikátumjelet. Ekkor az számelméletnél bevezetett oszthatóságra vonatkozó definíciókat és állításokat mind formalizálhatjuk. Például a „Tetszőleges $a$, $b$, $c$ egészekre, ha $a$ osztja $b$-t és $b$ osztja $c$-t, akkor $a$ osztja $c$-t.” ítélet egy lehetséges formalizálása a következő:

$$(\forall a, b, c)(((\exists x)(a \cdot x = b) \land (\exists x)(b \cdot x = c)) \rightarrow (\exists x)(a \cdot x = c)).$$

Related concepts:
[[Index - Diszkrét matematika]]
[[Függvény]]
[[Prédikátum, individuumváltozó, individuumtartomány]]

Source:
