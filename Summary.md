1. Hardware információk: Kiolvassa és kiírja a hasznos infókat: CPU modell, hőmérséklet, GPU hőmérséklet, ventilátor rpm, jelenlegi profil, töltöttségi szint, állapot és töltési szint limit.

2. Irányítható dolgok: Be lehet állítani a töltési szint limitet, a jelenlegi profilt(quiet/balanced/performance), billenytűzet világítás erősségét, GPU módot (Pl. csak iGPU-t használjon, vagy csak dGPU-t vagy mindkettőt, csak újraindítás szükséges), manuális ventilátor beállítás a profilokra asusd-n keresztül (miután beállítottuk újra kell indítani az asusd service-t)

3. Profilok: Alapértelmezetten már volt quiet/balanced/performance profil, azokat nem kellett létrehozni. Manuális ventilátor beállítást egyelőre a meglévő profilokra lehet adni.

4. Készült egy egyszerű GUI hozzá, amiben lehet látni az információkat és lehet beállítani a dolgokat.

5. Más Asus laptopokon is állítólag működik, mivel ha létezik olyan fájl a sys directory-ban, amiket a program olvas és átír, akkor meg kéne találja.