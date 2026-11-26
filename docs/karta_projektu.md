# Karta projektu

Wersja: [1 po P1 / 2 po P2] · Data: [rrrr-mm-dd]

| Pole | Wasza odpowiedź |
| --- | --- |
| Zespół (imiona, loginy GitHub) | Aleksandra i Karolina, AleksandraJedryka, karolinagudyka |
| Temat (numer z listy albo własy) |Temat 9 z listy: Ruch rowerowy z liczników i pogoda|
| Pytanie i odbiorca |Ile rowerów przejedzie jutro przez dany punkt pomiarowy i jak zmienia to pogoda (opady, temperatura, wiatr) w dzień roboczy i w weekend? Odbiorca: ZTP Kraków (planowanie utrzymania tras rowerowych, ocena obciążenia punktów, komunikacja z mieszkańcami)|
| Obszar i jednostka analizy |Kraków; jedna obserwacja to jeden licznik w jednej dobie (19 liczników × liczba dni w serii)|
| Zmienna celu i źródło etykiet |Liczba rowerów w dobie t+1 na liczniku (suma obu kierunków), po transformacji log(1+y) przy uczeniu. Etykiety: dane z liczników ZTP w serwisie Fundacji Otwarty Plan. Jeśli dane są godzinowe, sumujemy je do doby|
| Dane: źródła, okres, format, licencja, dostęp |1) Liczniki rowerowe ZTP (19 punktów) i dane dzienne Fundacji Otwarty Plan: okres, format (plik, tabela na stronie, API) i rozdzielczość do sprawdzenia na P1; zasady: z podaniem źródła, licencja do potwierdzenia. 2) Pogoda: IMGW, dane publiczne (danepubliczne.imgw.pl), stacja synoptyczna w Krakowie (np. Kraków-Balice, do potwierdzenia), dane dobowe i godzinowe z archiwum, CSV/ZIP. 3) Kalendarz: dni robocze, święta państwowe, ferie i wakacje, długie weekendy|
| Cechy (wstępna lista) |Opóźnienia (1–7, 14, 28 dni) i ta sama doba tygodnia sprzed 1, 2 i 4 tygodni; średnie kroczące 7 i 28 dni. Pogoda: temperatura średnia, minimalna i maksymalna, suma opadów, pokrywa śnieżna, wiatr, wilgotność, ciśnienie, usłonecznienie lub zachmurzenie. Kalendarz: dzień tygodnia, miesiąc, święto, ferie, rok akademicki. Licznik (do walidacji przestrzennej): odległość do Rynku, klasa i rodzaj trasy rowerowej z OSM, bliskość Wisły|
| Model bazowy i model AI |Baza 1: wartość z tego samego dnia tygodnia sprzed tygodnia. Baza 2: średnia z tego dnia tygodnia z 4 ostatnich tygodni. Model AI: boosting gradientowy (LightGBM lub XGBoost), jeden model globalny dla wszystkich liczników, z pogodą, kalendarzem i opóźnieniami. Dodatkowo regresja kwantylowa dla przedziału niepewności (opcjonalnie)|
| Miara sukcesu |MAE i RMSE w liczbie rowerów oraz błąd względny wobec bazy (MAE modelu / MAE bazy), per licznik i per sezon, z rozrzutem. Sukces: model AI daje niższy MAE niż baza dla większości liczników i sezonów. Osobno błąd w dni z opadem, w święta i w weekendy|
| Walidacja: jak dzielicie dane i dlaczego |Czasowa (walidacja w przód, rosnące okno): uczymy na wcześniejszych latach, testujemy na ostatnim pełnym roku (lub ostatnich miesiącach, jeśli seria jest krótka), bo prognoza dotyczy przyszłości. Dodatkowo przestrzenna: licznik pominięty w uczeniu (leave-one-counter-out), bo chcemy wiedzieć, czy model działa na nowym punkcie. Opóźnienia liczymy tylko z przeszłości, bez wycieku z dnia prognozy|
| Produkt GIS: warstwa i mapa |GeoPackage z punktami liczników (EPSG:2180): prognoza na jutro, rzeczywisty ruch, MAE i RMSE w teście, odsetek braków, średni ruch dobowy. Mapa w QGIS: wielkość znaku to prognoza, kolor to błąd modelu|
| Ryzyka i plan B |1) Dane niedostępne jako plik lub tylko dobowe: plan B to prośba do ZTP o eksport lub prosty skrypt do zapisywania danych z tabeli na stronie (zgodnie z regulaminem serwisu); model zostaje dobowy. 2) Braki, awarie i różne daty uruchomienia liczników: flagujemy braki, nie uzupełniamy etykiet, odrzucamy liczniki z zbyt krótką serią.|

## Szybki test danych (P1)

Wklejcie metryczkę z notatnika `00_start.ipynb`. Mapę `00_start_mapa.png` z folderu `GeoAI_projekt` na Dysku wgrajcie do folderu `wyniki` i wstawcie tu kod `![Mapa z testu danych](../wyniki/00_start_mapa.png)`.

[metryczka]

## Wskazówki

Przykład z W1, bezpieczeństwo pieszych:

- **Pytanie i odbiorca:** które przejścia dla pieszych zmodernizować najpierw; zarządca dróg w mieście.
- **Jednostka:** jedno przejście dla pieszych w Krakowie.
- **Zmienna celu:** liczba wypadków z udziałem pieszych w ciągu 5 lat, SEWIK.
- **Model bazowy i model AI:** liczba wypadków z poprzednich lat; boosting gradientowy.
- **Miara sukcesu:** ile przejść z rzeczywistej pierwszej dwudziestki model stawia w swojej pierwszej dwudziestce.
- **Walidacja:** po dzielnicach i na późniejszym okresie.
- **Ryzyko i plan B:** część zdarzeń bez współrzędnych; plan B: analiza na odcinkach ulic.

Pytanie zaczyna się od decyzji, nie od metody: „które przejścia zmodernizować najpierw”, a nie „zbudujmy sieć neuronową”.
