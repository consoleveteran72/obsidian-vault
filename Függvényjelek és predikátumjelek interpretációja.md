Date: 2026-12-23
Tags: #definíció, #logika, #prédikátumkalkulus

## Definíció

Rögzítsük a függvényjelek $\mathcal{F}$ és a predikátumjelek $\mathcal{P}$ halmazát, az $U$ individuumtartományt, és rajta a függvényjelek és predikátumjelek egy **interpretációját**, azaz minden $n$-változós $f \in \mathcal{F}$ függvényjelre egy $f \colon U^n \to U$ függvényt, és minden $n$-változós $P \in \mathcal{P}$ predikátumjelre egy $P \colon U^n \to \{i, h\}$ predikátumot. Ha $t$ olyan kifejezés, melynek változói szerepelnek az $x_1, \dots, x_n$ változók között, akkor az individuumtartományon értelemszerűen definiáljuk az $n$-változós $t(x_1, \dots, x_n)$ függvényt a kifejezés felépítése szerint, melyet a $t$ kifejezés interpretációjának nevezünk. Ha $F$ olyan formula, melynek szabad változói szerepelnek az $x_1, \dots, x_n$ változók között, akkor az individuumtartományon értelemszerűen definiáljuk az $n$-változós $F(x_1, \dots, x_n)$ predikátumot a formula felépítése szerint, melyet az $F$ formula interpretációjának nevezünk.


## Példa

Tekintsük az $F = (\exists z)(x \cdot z = y) \land (\exists z)(y \cdot z = x)$ formulát. Ennek a formulának $x$ és $y$ a szabad változója, tehát minden individuumtartományon (amelyen van szorzás és egyenlőség értelmezve) meghatároz egy kétváltozós $F(x, y)$ predikátumot. Az egész számok halmazán ez a predikátum ekvivalens az $x = y \lor x = -y$ predikátummal. Fontos, hogy a formula interpretációja függ az individuumtartománytól, a függvényjelek és predikátumjelek rajta való interpretációjától. Ha például a $\cdot$ függvényjel alatt az összeadást értenénk az egész számok halmazán, akkor $F(x, y)$ az azonosan igaz predikátum lenne.



Related concepts:
[[Index - Diszkrét matematika]]


Source:
