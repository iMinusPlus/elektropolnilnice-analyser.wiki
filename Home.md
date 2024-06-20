# Projektne specifikacije
## Opredelitev namena študentskega projekta
Cilj študentskega projekta je razviti orodje za generiranje GeoJSON-a, ki bo služilo kot platforma za vizualizacijo in analizo podatkov o zasedenosti električnih polnilnic za avtomobile. Ciljne skupine vključujejo:
* **Uporabnike električnih avtomobilov**: Potrebujejo informacije o zasedenosti in razpoložljivosti polnilnic.
* **Upravljavce polnilnic**: Potrebujejo orodje za nadzor in upravljanje polnilnic.
* **Razvijalce aplikacij**: Potrebujejo orodje za integracijo podatkov o polnilnicah v svoje aplikacije.

## Opis rešitve
Projekt razvija leksikalni analizator (scanner), sintaktični analizator (parser), hkrati pa se gradi abstraktno sintaktično drevo za analizo in obdelavo vnosov, ki so vneseni v naprej določeni obliki. Po preverbi, te vnose pretvorimo v GeoJSON format, ki je standard za geografske podatke in omogoča enostavno vizualizacijo na zemljevidih. Projekt naslavlja potrebe uporabnikov z zagotavljanjem:
* Enostavnega vnosa podatkov v predpisanem formatu.
* Samodejne pretvorbe v GeoJSON.
* Možnosti vizualizacije podatkov na zemljevidih.

## Funkcionalne zahteve
### Ključne funkcionalnosti:
* Leksikalni analizator
* Sintaktični analizator
* Abstraktno sintaktično drevo
* Pretvorba v GeoJSON format
### Sistemske zahteve:
* Razvojno okolje, ki podpira Kotlin (IntelliJ IDEA, Android Studio, Eclipse, ...)
* Java Development Kit (JDK)
* Kotlin Compiler
* Gradbena orodja (Gradle, Maven, ...)

# Dokumentacija izvedenih lastnosti
## Leksikalni in sintaktični analizator
Namen implementacije:
Preverjanje leksikalnih simbolov v vhodni datoteki in njihovo sintaktično veljavnost, ter predstavitev podatkov v grafični obliki.

Način implementacije:
Scanner bere posamezne simbole in preverja njihovo veljavnost.
Parser analizira strukturo vnosov in preverja njihovo skladnost s predpisano sintakso.
Sočasno generiranje GeoJSON niza.

