# Használat

## Kvíz létrehozása
1. Lépjünk be a _Kvízek_ almenübe! (`List quizzes`)
2. Görgessünk az oldal aljára és kattintsunk a "+" gombra!
Ekkor a program egy üres kvíz szerkesztőfelületét mutatja.
3. Írjunk be egy címet! Az oldal tetején van egy erre szolgáló beviteli mező
4. Adjunk hozzá új eseményeket a "+" gomb használatával
5. Állítsunk be egy kérdést (azaz esemény nevét) és választ (pl. dátum)
6. A program hozzáadás sorrendjében sorszámozza az eseményeket. Amennyiben pl. két esemény egyszerre történt, állítsunk be megegyező sorszámot, így a program azok sorrendisége közt nem tesz különbséget.
A sorszámozás részletes leírásához lásd a [Kvíz kipróbálása](#kvíz-kipróbálása) szakaszt.
7. Ha további eseményeket szeretnénk felvenni, ugorjunk a 4-es pontra
8. Ha a sorszámozásra nem figyeltünk, kattinthatunk a "sort" gombra. Ekkor a program sorbarendezi az eseményeket a válaszok alapján, betűrendben (a betűrendes rendezés előnye, hogy így pl. a következő lesz a sorrend: _1800_, _19. sz._, _1900_).
9. A kvíz elmentéséhez kattintsunk a "new" gombra! **Figyelem! Ha ezt többször tesszük meg, több kvíz jön létre!**

## Kvíz szerkesztése
1. Lépjünk be a _Kvízek_ almenübe! (`List quizzes`)
2. Kattintsunk a szerkeszteni kívánt kvíz melletti "edit" gombra!
Ekkor a program a kiválasztott kvíz szerkesztőfelületét mutatja.
3. Módosítsuk a kvízt kedvünkre a létrehozáshoz hasonlóan.
4. Elmentéshez kattintsunk az "update" gombra. Ez után (ha hiba nem jelenik meg) az adatbázisban tárolt adatok a képernyőn látható adatokat tükrözik.
5. Amennyiben az események alapértelmezett megjelenítési sorrendjét módosítani kívánjuk, módosítsuk a képernyőn sorrendet, majd kattintsunk a "renumber" gombra. Ekkor a program újraszámozza a mezőket és úgy menti el azokat az adatbázisba. Ez után állítsuk vissza az "Order" mezők kívánt értékét, majd mentsünk ("update"). _Megj.: Az események az alapértelmezett megjelenési sorrendhez képest kissé összekeverve jelennek meg, a szerver konfigurációjának megfelelő mértékben._

## Kvíz kipróbálása
1. Lépjünk be a _Kvízek_ almenübe! (`List quizzes`)
2. Kattintsunk a kipróbálni kívánt kvíz nevére!
Ekkor a program a kiválasztott kvíz kérdőíves felületét mutatja.
3. Az események nevére kattintsunk rá azok sorrendjében! Így a program azokat automatikuasan beszámozza és a lista végére helyezi.
4. Finomhangoljuk a sorrendet húzással, a nyilakkal vagy az "Order" mező kézi szerkesztésével.
Ha két esemény közt nem kívánunk konkrét sorrendet meghatározni, állítsunk be azoknak megegyező sorszámot az "Order" mezőben.
5. Egy teljes ellenőrzés végrehajtásához kattintsunk a "check" gombra!
A program csak a kitöltött mezőket veszi figyelembe.
A megjelölt mezőkre rákattintva / kurzort fölé helyezve a program szövegesen is jelzi, hogy mi a hiba.
6. Ha a sorrend helyes, folytassuk a kitöltést a pontos válaszok megadásával ("Answer" mező), rendszeresen ellenőrizgetve a "check" gombbal.

_Megj.: A programban egyelőre nincs lehetőség részleges állapot elmentésére._