AH Market Tracker (Fabric, MC 1.21 - 1.21.1, tylko klient)

Budowanie:
  1. Skopiuj do projektu startowego Fabric (wrapper Gradle) lub uruchom `gradle wrapper`.
  2. ./gradlew build  -> build/libs/ahmarket-1.0.0.jar do folderu mods/ (+ Fabric API)

Uzycie:
  - Wejdz na serwer, wpisz /ah i przegladaj aukcje - mod sam zapisuje ceny.
  - /ahchart <nazwa przedmiotu>  (Tab podpowiada) - wykres cen.
  - config/ahmarket.json - tytul okna AH + regex ceny dopasuj do swojego serwera.
  - dane: config/ahmarket_prices.json
