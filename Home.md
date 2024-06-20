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



# Ključni primeri uporabe
Primer vhodne datoteke v program:
```
region Slovenia {
    city Ljubljana {
        charging_station Polnilnica1 {
            operating
            charger Charger1 {
                Type2
                point (15.65159017679855, 46.55177519513231)
            }
            parking_spot Parking1 {
                box ( point ( 15.65159017679855, 46.55177519513231), point ( 15.65259017679855, 46.55277519513231) )
            }
        }
        charging_station Polnilnica2 {
            nonfunctional
            charger FastCharger {
                Type1
                point ( 15.65159017679855, 46.55177519513231)
            }
            parking_spot FreeParking {
                box ( point ( 15.65159017679855, 46.55177519513231), point ( 15.65259017679855, 46.55277519513231) )
            }
        }
    }
}
```
V konzoli se kot izhod izpiše tudi zgrajen GeoJSON format lokacij in geovizualnih oblik v obliki niza. Niz prekopiramo in ga prilepimo na spletno mesto [geojson.io](https://geojson.io/#map=2/0/20), da opazimo grafično uprizoritev podatkov.

# Dokumentacija izvedenih lastnosti
## Leksikalni in sintaktični analizator
Namen implementacije:
Preverjanje leksikalnih simbolov v vhodni datoteki in njihovo sintaktično veljavnost, ter predstavitev podatkov v grafični obliki.

Način implementacije:
Scanner bere posamezne simbole in preverja njihovo veljavnost.
Parser analizira strukturo vnosov in preverja njihovo skladnost s predpisano sintakso.
Sočasno generiranje GeoJSON niza.

