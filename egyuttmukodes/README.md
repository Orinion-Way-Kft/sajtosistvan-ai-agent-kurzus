# Együttműködés Claude-dal

Cél: Claude ismerje meg a felhasználót és a vállalkozását, és erre építve dolgozzon. Alapja Ferenczi Márton [„Hogyan hagyd le az emberek 99%-át a Claude-dal"](https://www.youtube.com/watch?v=GgLGAV8MYuI) című videója.

> **Ez a repó nyilvános.** A válaszok csak a gitignore-olt `egyuttmukodes/privat/` könyvtárba kerülhetnek.

## Az öt szint

| Szint                 | Mit jelent                                         | Hol van                                    | Ki csinálja |
| --------------------- | -------------------------------------------------- | ------------------------------------------ | ----------- |
| 1. Alapok             | jó prompt, rövid válaszok, bekapcsolt memória      | lent                                       | te          |
| 2. Betanítás          | szabályzat + négy dokumentum egy Claude-projektben | `viselkedesi-szabalyzat.md`, `/ismerkedes` | közösen     |
| 3. Összekötések       | e-mail, naptár, Drive és a napi programok          | Claude beállítások                         | te          |
| 4. Helyetted dolgozik | kutatás és elemzés megadott forrásokból            | a négy dokumentumra épül                   | Claude      |
| 5. Nélküled dolgozik  | egy ismétlődő feladatból skill, majd időzítés      | a 3. interjú választja ki az elsőt         | közösen     |

## Használat

- `/ismerkedes` — a következő interjú indítása vagy folytatása
- `/ismerkedes 3` — egy adott interjú (1–4)
- `/ismerkedes vakfoltok` — őszinte visszajelzés a kész dokumentumok alapján

## A Claude-projekt beállítása (claude.ai)

1. Hozz létre egy projektet. Csak az életed fő területeihez kell külön projekt, mert a projektek nem látják egymás memóriáját.
2. Másold be a `viselkedesi-szabalyzat.md` szövegét a projekt utasításai közé.
3. Töltsd fel az interjúkból készült dokumentumokat a projekt tudásbázisába.
4. A beállításokban kapcsold be a memóriát.

## Jó prompt: négy elem

1. **Helyzet** — kinek szól, mi történt eddig?
2. **Cél** — mit szeretnél elérni vele?
3. **Feladat** — mi készüljön el, milyen hosszan és hangnemben?
4. **Példa** — mutass egyet, ami tetszik.

Véleményt ne kérj, hanem hibákat: „Mik ennek az ötletnek a vakfoltjai? Mitől nem sikerülne?"
