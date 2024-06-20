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

# Namestitev in uporaba
1. Kloniranje Projekta iz GitHub-a
Odprite GitHub in pojdite na stran projekta elektropolnilnice-analyser.
Kliknite na gumb "Code" in nato na ikono za kopiranje URL-ja repozitorija.
Odprite ukazno vrstico in zaženite naslednji ukaz za kloniranje repozitorija:

```bash
git clone https://github.com/iMinusPlus/elektropolnilnice-analyser.git
```

Pojdite v v imenik kloniranega repozitorija:
```bash
cd elektropolnilnice-analyser
```

2. Odprtje projekta v Razvojnem okolju
Zaženite Razvojno okolje.
Izberite "Open or Import" in poiščite imenik, kamor ste klonirali projekt.
Kliknite "OK" za odprtje projekta.

3. Gradnja Projekta
Razvojno okolje bo zaznalo obstoječo gradbeno datoteko (Gradle ali Maven) in vas vprašal, če želite uvoziti projekt. Kliknite "Yes".
Počakajte, da razvojno okolje uvozi projekt in prenese vse potrebne odvisnosti.

5. Zagon Projekta
Ko je projekt uspešno uvožen, poiščite glavni razred (ponavadi vsebuje main funkcijo).
Desni klik na glavni razred in izberite "Run 'ImeRazreda.main()'".
IntelliJ IDEA bo zgradil in zagnal projekt.

6. Spreminjanje vhodne datoteke
V glavni funkciji main, kjer je uporabljena funkcija ReadFile, vnesemo željeno datoteko.
```kotlin
println("Leksikalni analizator: ")
printTokens(Scanner(BNF, readFile("Elektropolnilnice_Primer05.txt").byteInputStream()), System.out)

val parser = Parser(Scanner(BNF, readFile("Elektropolnilnice_Primer01.txt").byteInputStream()))
println("Sintakticni analizator. Uspesnost parserja: "+parser.start())
```
println("Leksikalni analizator: ")
    printTokens(Scanner(BNF, readFile("Elektropolnilnice_Primer05.txt").byteInputStream()), System.out)

    val parser = Parser(Scanner(BNF, readFile("Elektropolnilnice_Primer01.txt").byteInputStream()))
    println("Sintakticni analizator. Uspesnost parserja: "+parser.start())


# Ključni primeri uporabe
Simple text...

# Dokumentacija izvedenih lastnosti
Simple text...