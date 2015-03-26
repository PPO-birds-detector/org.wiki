#Forma:
Aplikacja .apk na Androida

#Temat pracy
- Aplikacja na Androida implementująca algorytmy wykrywania ruchu w czasie rzeczywistym z obrazu kamery wideo urządzenia
- wizualizacja ruchu obiektów (przebyta/przewidywana ścieżka)
- wykrywanie i zliczanie poruszających się obiektów

#Zagadnienia badawcze
- możliwość implementacji algorytmu wykrywania ruchu w czasie rzeczywistym na urządzeniu mobilnym
- porównanie jakości i szybkości różnych algorytmów
- próba poprawy jakości algorytmów wykrywania tła korzystając z informacji sensorów/akcelerometrów

#Badane Algorytmy (m.in.)
- Blob Counting
- Edge-Detection based approach
- Feature Tracking (podążanie za obiektem)

#Testy 
- przygotowanie danych testowych (nagrań wideo wraz z danymi akcelerometra/sensorów)
- symulacja transmisji danych z kamery urządzenia (ilość klatek/sekundę)

#Ścieżki projektu
### W przypadku optymalnego działania 'in real time' kontynuujemy prace w tym kierunku.
- testy dla danych z różnych warunków (atmosferycznych; pora dnia; podążanie kamerą za obiektem)

### W przeciwnym przypadku próba optymalizacji, lub analiza uprzednio nagranych materiałów.

#Podział prac
- implementacja algorytmów : Maciek Bednarz
- optymalizacja algorytmów : Maciek Nowakiewicz
- przygotowanie środowiska (i danych) testowego : Alexander Rakowski
- testy i analiza wydajności/jakości/itp programu : Alexander Rakowski
- interfejs aplikacji : Maciek Bednarz
- wizualizacje analiz : Maciek Nowakiewicz