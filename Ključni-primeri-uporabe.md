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