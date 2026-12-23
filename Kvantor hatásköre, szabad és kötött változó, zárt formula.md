Date: 2026-12-23
Tags: #definíció, #logika

## Definíció

A formulák felépítése során fellépő $(\forall x)F$ és $(\exists x)F$ alakú részformuláknál $F$-et a **kvantor hatáskörének** hívjuk. Ekkor az $x$ individuumváltozó $F$-beli előfordulásait **kötöttnek** nevezzük, minden nem kötött előfordulást **szabadnak** nevezünk. Egy **formula szabad változói** alatt a szabadon előforduló változók halmazát értjük. Egy formula **zárt**, ha nincs szabad változója.

## Példa

A $(\forall x)((\exists y)(x \cdot y = z) \rightarrow (x = y))$ formulában a $z$ változó szabadon fordul elő, az $y$ változó kétszer fordul elő, először kötötten majd szabadon, az $x$ változó szintén kétszer fordul elő, mindkétszer kötötten. Tehát a formula szabad változói $y$ és $z$. Az $y$ változó kötött előfordulására úgy gondolunk, mint ha az teljesen különböző lenne a szabad előfordulástól, és a változó átnevezésével ez egyértelművé is tehető:

$$(\forall x)((\exists t)(x \cdot t = z) \rightarrow (x = y)).$$



Related concepts:
[[Index - Diszkrét matematika]]

Source:
