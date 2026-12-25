# Frozen Lake userscript

[English](README.md) | **Magyar**

Tampermonkey-szkript, amely befagyasztja a ChatGPT, a Claude, a Gemini és a Muse beviteli mezőjét, ha egy ideig nem nyúlsz hozzá. A jégen apró téli jelenetek játszódnak: horgászat, hógolyózás, jégkorong és korcsolyázás.

![A Claude befagyott beviteli mezője jégkoronggal, korcsolyázással, horgászattal és hógolyózással, majd a felolvadás](docs/demo.gif)

[A teljes videó (2:37, hang nélkül)](docs/demo.mp4)

A felvétel a claude.ai oldalon készült. A mező tetején lévő hó és hóemberek, a köszöntés és a hóesés nem ennek a szkriptnek a részei.

## Telepítés

1. Telepítsd a [Tampermonkey](https://www.tampermonkey.net/) böngészőbővítményt.
2. Nyisd meg a [`frozen-lake.user.js`](frozen-lake.user.js) fájlt, másold ki a kódot, és mentsd el új Tampermonkey-szkriptként.
3. Frissítsd az oldalt, vidd ki az egeret a mezőből, és várj pár másodpercet.

## Működés

- **Befagy** 3,5 másodperc tétlenség után, ha a mező üres.
- **Szünetel** és kienged, amíg az egér a mező fölött van, utána ugyanazt a jelenetet folytatja.
- **Teljesen kiolvad**, amikor gépelni kezdesz.
- Nem indul el, ha a rendszerben be van állítva a csökkentett mozgás.

## Beállítások

A Tampermonkey menüjében találod őket bármelyik oldalon. Mind a négy oldalon közösek.

| Menüpont | Mit állít |
| --- | --- |
| Bekapcsolva / Kikapcsolva | Be- és kikapcsolás |
| Jelenet | Mind váltakozva, vagy csak egy |
| Befagyás ennyi tétlenség után | Várakozás: 2–20 másodperc |
| Jég erőssége | 40–100% |

## Eredet és licenc

A [chupeng-aw/dsh-frozen-lake](https://github.com/chupeng-aw/dsh-frozen-lake) módosított változata; az eredeti bővítményt a Google AI Studio téli beviteli mezője ihlette. A jég, a figurák és a jelenetek az eredeti szerző változatlan kódjai. Az oldalfelismerés, a legkisebb mezőmagasság, a beállítások tárolása és a menü módosult.

Kizárólag személyes, nem kereskedelmi használatra: lásd [LICENSE](LICENSE). Nem áll kapcsolatban a Google-lal, az OpenAI-jal, az Anthropickal vagy a Metával.
