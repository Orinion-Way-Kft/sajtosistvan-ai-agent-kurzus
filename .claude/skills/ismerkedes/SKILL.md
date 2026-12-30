---
name: ismerkedes
description: Interjút készít a felhasználóval, hogy Claude megismerje őt és a vállalkozását, majd a válaszokból feltölthető tudásbázis-dokumentumot készít. Akkor használd, amikor a felhasználó azt mondja, hogy ismerkedjünk, folytassuk az interjút, "ki vagyok én", tanuld meg a vállalkozásomat, vagy frissíteni szeretné a róla szóló dokumentumokat.
argument-hint: '[1 = ki vagyok én | 2 = mit és kinek adok el | 3 = napi és heti feladatok | 4 = pénzügyek | vakfoltok]'
---

# Ismerkedés

Négy interjú, négy dokumentum. Argumentum nélkül az első be nem fejezett interjúval folytasd.

| #   | Kérdések                                 | Kimenet (`egyuttmukodes/privat/`) |
| --- | ---------------------------------------- | --------------------------------- |
| 1   | `references/1-ki-vagyok-en.md`           | `1-ki-vagyok-en.md`               |
| 2   | `references/2-mit-es-kinek-adok-el.md`   | `2-mit-es-kinek-adok-el.md`       |
| 3   | `references/3-napi-es-heti-feladatok.md` | `3-napi-es-heti-feladatok.md`     |
| 4   | `references/4-penzugyek.md`              | `4-penzugyek.md`                  |

## Adatvédelem — ez az első szabály

- A repó **nyilvános**. Választ, idézetet vagy abból levont következtetést csak az `egyuttmukodes/privat/` könyvtárba írj (gitignore-olt). Commitba, PR-ba, kódkommentbe soha.
- Az első mentés előtt ellenőrizd: `git check-ignore egyuttmukodes/privat/proba.md`. Ha nem ír ki semmit, állj meg, és szólj.
- Jelszót, bankszámla-, kártya- és okmányszámot ne kérj. Ha a felhasználó mégis megad ilyet, ne mentsd el, és szólj neki.
- Más emberekről csak a szerepüket írd le („üzlettárs"), a nevüket ne.

## Így kérdezz

1. Olvasd be a kérdéssort és a már meglévő kimeneti fájlt, és az első megválaszolatlan kérdéssel folytasd.
2. Egyszerre **egy** kérdést tegyél fel, sorrendben, így kezdve: „3. kérdés a 37-ből:". Sima szövegként kérdezz, ne feleletválasztós ablakban: a saját szavai kellenek.
3. Ne kommentáld a választ, és ne adj tanácsot. Jöjjön rögtön a következő kérdés.
4. Ha a válasz túl rövid vagy általános, kérj **egy** konkrét példát, aztán lépj tovább.
5. A „kihagyom" érvényes válasz: jegyezd fel, és ne firtasd. A „szünet" szóra ments, és mondd meg, hol tartotok.
6. Ha egy üzenetben több kérdésre is válaszolt, azokat ne kérdezd meg újra.

## Mentés

- Minden válasz után írd a kimeneti fájlba a kérdés számát és a választ a felhasználó saját szavaival.
- Felhős munkamenetben a gép törlődik, és a privát fájl nincs a gitben. Ezért 10 kérdésenként, szünetnél és a végén **küldd el a fájlt a felhasználónak**, és mondd meg, hogy mentse el. Új munkamenetben kérd vissza tőle, ha hiányzik.

## Lezárás

1. Az utolsó kérdés után rendezd a válaszokat témák szerint: rövid cím, alatta tömör pontok, a felhasználó szavaival. Ne találj ki semmit; ami hiányzik, azt jelöld „nincs válasz"-ként.
2. Az 1. interjúnál az utolsó pont: hol mondott ellent magának, idézettel.
3. Készíts belőle PDF-et is, és küldd el. Ha PDF nem készíthető, a Markdown is feltölthető.
4. Mondd meg, hogy a Claude-projekt tudásbázisába töltse fel, és ajánld fel a következő interjút.

## `vakfoltok`

Ha legalább az 1. dokumentum kész, olvasd be az összes privát dokumentumot és az `egyuttmukodes/viselkedesi-szabalyzat.md`-t, és válaszolj erre:

> Az alapján, amit tudsz rólam: mik a vakfoltjaim? Hol szabotálom magam? Mit csinálna másképp a helyemben valaki, aki már elérte azt, amit én szeretnék?

Minden állítást támassz alá azzal, amit a felhasználó mondott, különítsd el a tényt a feltételezéstől, és zárd **egy** konkrét következő lépéssel.
