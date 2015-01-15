## Linkit ja vinkit
* http://www.gamasutra.com/view/news/123031/Analysis_The_Eight_Rules_Of_Roguelike_Design.php
* http://kivy.org/#home - cross platform Pyhton kirjasto, joka voisi soveltua tähän
* https://github.com/RedMike/pYendor - pure python roguelike kirjasto. Esim. edellisen kaveriksi.
* https://code.google.com/p/python-tdl/ - vastaava kuin edellinen. Paremmalla lisenssillä!
* http://roguesharp.wordpress.com/ - C# roguelike kirjasto. Monotuki, eli mille vaan alustalle.

## Roolitus

Toimenkuva | Henkilö | Kuvaus
--- | --- | ---
**Project manager (PM)** | N.N. | Pitää pelin tekemisen oikeilla raiteillaan. Ei puutu yksityiskohtiin vaan auttaa ja mahdollistaa. Kohdentaa resursseja ym.
**Ohjelmistoarkkitehti (SWA)**  | N.N. | Pelin rakenne ja koodin korkean tason suunnittelu
**Koodari 1 (senior) (C1)** | N.N. | Pelimoottorin käyttö ja laajentaminen, tekoäly, lyhimmät polut
**Koodari 2 (junior) (C2)** | N.N. | Käyttöliittymä ja toimintojen toteutus
**Koorari 3 (junior) (C3)** | N.N. | Sisältöjen lataus, sisältögeneraattorit ja -editorit
**Tekninen kirjoittaja/Viestijä (PR)** | N.N. | Käyttöohjeet, mainosmateriaalit, pelinteon dokumentointi, viestintä kerhon sisällä (viikkokatsaukset) ja ulkopuolelle (some). 
**Sisällöntuottaja 1 (W1)** | N.N. | Vastuu pelihahmoista ja dialogista. Myös viholliset ja pääpahikset. Paljon luovaa kirjoittamista.
**Sisällöntuottaja 2 (W2)** | N.N. | Vastuu käsin tehdyistä kartoista, niiden välisistä siirtymistä, tilojen kuvauksista, esineistä ja tarinasta. Paljon pikkutarkkaa nysväystä ja luovaa kirjoittamista.
**Äänisuunnittelija (SD)** | N.N. | Äänitehosteet ja taustamusiikki.

## Vaiheet
**HUOM! Siirretty KanjiQuest repositoryn issueträkkeriin**
https://github.com/sepeliry/KanjiQuest/issues

1. ~~Pelimoottorin ja toteutustekniikan valinta (kaikki)~~
1. ~~Lyhyt työkalukoulutus (kaikki)~~
1. ~~Tallennuspaikoista, tiedostorakenteesta ym. sopiminen (kaikki)~~
1. ~~Peruselementtien kanji-merkit ja niiden värit (portaat, ronin, polku, puu ym. -> kaikki)~~
1. ~~Kentän lataus tiedostosta (SWA+C1 & C3+W2)~~
1. ~~Numeronäppäimiöstöllä/hiirellä liikuteltava pelaaja (C1)~~
1. ~~Merkkien selitykset kun osoittimen vie päälle (Look-toiminto, C2).~~
1. ~~Roninin perustoiminnot = hyökkääminen, poimiminen, portaiden laskeutuminen ym. (C1+C2+W1)~~
1. ~~Näyttö Roninin ominaisuuksille (SWA+C2+W1)~~
1. ~~Viholliset, jotka hortoilevat, hyökkäävät jne. eli yksinkertainen tekoäly (SWA+C1 & C3+W1)~~
1. ~~Keskustelusysteemi vihollisten kanssa (SWA+C1+C2+C3+W1)~~
1. ~~Roninin vaihtomekanismi (tässä vaiheessa melkein valmiina vähintään 10 roninia, C1+C2+W1)~~
1. ~~Inventaario ja sen käsittely (SWA+C1+C2)~~
1. ~~Roninien erikoistoiminnot, jousella ampuminen, juo, syö, lue, lepää ym. (SWA+C1+C2+W1)~~
1. ~~Satunnaiskenttägenerattori (simppeli riittää alkuun, C1+C3+W2)~~
1. ~~Kentistä (kerroksesta) toiseen siirtyminen tarinan mukaisesti (C1+C3+W2)~~
1. ~~Pelitestaus, tasapainotus, pelitilanteen tallennus/lataus, alkuvalikot (kaikki)~~
1. ~~Julkaisu, ansaintamallit ym. (kaikki, erit. PR)~~

Sitten lisätehtävät:

1. Kehittyneempi tavoitteellinen tekoäly taitavammille ja vaarallisemmille vihollisille (C1+W1+W2)
1. Näppäinkomentojen konfigurointi ja kosketusnäyttöystävällisyys (SWA+C2+C3)
1. Moninpelimahdollisuus
1. Tuki muille puhutuille kielille, kirjoitustavoille ja kulttuurisidonnaisille tarinoille (esim. kalevala)

## Pelin käyttöliittymä

### Avoimet: 
* Onko näkymässä 1 kerros/ruutu, 1 huone vai koko kartta kerrallaan (eli kamera liikkuu pelaajan mukana).

## Koodi

### Tekniikka: C#, Javascript, Python? Engine?
Enginen valinnassa huomioitava:
* Tuki UTF-8 (TODO: tarkista, että merkistö tukee Kanji merkkejä)=
* Monen alustan tuki. Myös mobiili.
* Voi zoomata, jolloin kamera seuraa pelaajaa.
* Mielellään lyhimmän polun haku, näkökenttä (line-of-sight) ym.
(Python saanut kannatusta. Valittaneen?)

### Työkalut
* Karttaeditori ja tiedostomuoto kartoille
* Hahmoeditori ja tiedostomuoto ihmisille/olennoille
* Esine-editori ja tiedostomuoto

## Sisällö
* 47 roninin kuvaukset, tausta, persoona, erottava tekijä / erikoispiirre. Vaikka 10 ensin.
* vihollistyypit (kuvaukset, ym.)
* päävihollisen tarina, tausta, eritysipiirteet, vaikuttimet ym.
* hakemisto merkeille ja niiden merkityksille.
 * mielellään 1001 yleisimmän joukosta
 * lista asioista, joille tarvitaan nimi
 * voidaan generoida kartoista, hahmo ja esinelistoista
* kartta kartanon ensimmäisestä kerroksesta (josta käynti alas)
* valmiskarttoja / karttaesimerkkejä muutamasta ensimmäisestä kellarikerroksesta
* esinelista (aseet, panssarit, sakepullot, kirjat (esim. Sun Tzu) ym. mitä voidaan keksiä japanikulttuurista.

## Assetit
* Äänitehosteet
* Musikki
* Hyvä fontti

## Jatkokehitysideat:
- Monen pelaajan mahdollisuus