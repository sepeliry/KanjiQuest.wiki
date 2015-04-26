## Linkit ja vinkit
* http://www.gamasutra.com/view/news/123031/Analysis_The_Eight_Rules_Of_Roguelike_Design.php
* http://kivy.org/#home - cross platform Pyhton kirjasto, joka voisi soveltua tähän
* https://github.com/RedMike/pYendor - pure python roguelike kirjasto. Esim. edellisen kaveriksi.
* https://code.google.com/p/python-tdl/ - vastaava kuin edellinen. Paremmalla lisenssillä!
* http://roguesharp.wordpress.com/ - C# roguelike kirjasto. Monotuki, eli mille vaan alustalle.

## Vaiheet
**HUOM! Siirretty KanjiQuest repositoryn issueträkkeriin**
https://github.com/sepeliry/KanjiQuest/issues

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
* 47 roninin kuvaukset, tausta, persoona, erottava tekijä / erikoispiirre. Vaikka 10 ensin. -> [Roninit](Roninit), [Aseet](Lista-roninien-aseista)
* vihollistyypit (kuvaukset, ym.) -> [Viholliset](Lista-vihollisista)
* päävihollisen tarina, tausta, eritysipiirteet, vaikuttimet ym. -> [Pelikäsikirjoitus](Pelikäsikirjoitus)
* hakemisto merkeille ja niiden merkityksille. -> [Lista merkeistä](Lista-kirjoitusmerkeista)
 * mielellään 1001 yleisimmän joukosta
 * lista asioista, joille tarvitaan nimi
 * voidaan generoida kartoista, hahmo ja esinelistoista
* valmiskartat -> [Kartat](Lista-kartoista)
 * kartta kartanon ensimmäisestä kerroksesta (josta käynti alas)
 * valmiskarttoja / karttaesimerkkejä muutamasta ensimmäisestä kellarikerroksesta
* esinelista (aseet, panssarit, sakepullot, kirjat (esim. Sun Tzu) ym. mitä voidaan keksiä japanikulttuurista. -> [Esineet](Lista-esineista)

## Assetit
* Äänitehosteet
* Musikki
* Hyvä fontti

## Jatkokehitysideat:
- Monen pelaajan mahdollisuus