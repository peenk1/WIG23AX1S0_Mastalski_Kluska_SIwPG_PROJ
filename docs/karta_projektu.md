# Karta projektu

Wersja: [1 po P1 / 2 po P2] · Data: [rrrr-mm-dd]

| Pole | Wasza odpowiedź |
| --- | --- |
| Zespół (imiona, loginy GitHub) |Mastalski Kacper - peenk1 / Kluska Adrian - Adiaxi |
| Temat (numer z listy albo własny) | 1 |
| Pytanie i odbiorca | Które odcinki i skrzyżowania Krakowa skierować najpierw do audytu bezpieczeństwa? Odbiorca: Zarząd Dróg Miasta Krakowa |
| Obszar i jednostka analizy | Kraków, granice miasta. Jedna obserwacja to odcinek drogi między skrzyżowaniami albo skrzyżowanie (węzeł sieci OSM) |
| Zmienna celu i źródło etykiet | Liczba wypadków (opcjonalnie z ofiarami) na jednostce w roku testowym. Etykiety to zdarzenia SEWIK przypisane do najbliższego odcinka lub węzła w buforze ok. 20–30 m |
| Dane: źródła, okres, format, licencja, dostęp | SEWIK z mapy Obserwatorium BRD, do użytku niekomercyjnego z podpisem „ITS – Polskie Obserwatorium BRD”. Plan B: zrzut z sewik.pl za lata 2018–2024 (XML 458 MB albo SQL 182 MB), bez podanej licencji, tylko do projektu ze źródłem. Sieć drogowa z OSM (ODbL, „© autorzy OpenStreetMap”), pobrana przez OSMnx. Opcjonalnie GPR 2025 i ludność GUS |
| Cechy (wstępna lista) | Klasa drogi, długość odcinka, liczba pasów, ograniczenie prędkości, stopień węzła (liczba wlotów), sygnalizacja, przejścia dla pieszych, tory tramwajowe, odległość do przystanku i szkoły, gęstość zabudowy lub ludności, liczba zdarzeń z lat ubiegłych |
| Model bazowy i model AI | Bazowy: średnia liczba zdarzeń na jednostce z poprzednich lat. AI: boosting gradientowy (LightGBM z funkcją straty Poissona), dla porównania regresja ujemna dwumianowa |
| Miara sukcesu | Precision@k (ile jednostek z rzeczywistej top 50 model stawia w swojej top 50), MAE i deviance Poissona. Porównanie z modelem bazowym, z rozrzutem między foldami |
| Walidacja: jak dzielicie dane i dlaczego | Czasowa: uczenie na latach 2018–2022, test na 2023–2024, bo model ma przewidywać przyszłość. Dodatkowo po dzielnicach (leave-one-district-out), żeby sprawdzić przenoszenie na nowe miejsca. Cechy historyczne liczone tylko z okresu uczenia, żeby uniknąć wycieku |
| Produkt GIS: warstwa i mapa | GeoPackage z odcinkami i skrzyżowaniami: przewidywana liczba zdarzeń, ranking, błąd. Mapa ryzyka z top 50 do audytu |
| Ryzyka i plan B | 	1. Z mapy Obserwatorium nie da się pobrać zdarzeń ze współrzędnymi, wtedy plan B to zrzut sewik.pl. 2. Część zdarzeń bez współrzędnych albo z błędnymi, wtedy geokodowanie po ulicy i skrzyżowaniu, a resztę odrzucamy i raportujemy jako braki. 3. Mało zdarzeń na jednostkę (dużo zer), wtedy agregacja do dłuższych odcinków albo zmienna binarna „czy był wypadek” |

## Szybki test danych (P1)

Wklejcie metryczkę z notatnika `00_start.ipynb`. Mapę `00_start_mapa.png` z folderu `GeoAI_projekt` na Dysku wgrajcie do folderu `wyniki` i wstawcie tu kod `![Mapa z testu danych](../wyniki/00_start_mapa.png)`.


Cecha
Wartość

Źródło
/content/drive/MyDrive/GeoAI_projekt/wypadki_krakow_2018_2024_FINAL_DMS.csv

Liczba rekordów
69 567

Typy geometrii
Point: 69567

Rekordy bez geometrii
0

Układ współrzędnych pliku
EPSG:4326

W obszarze projektu
100%

Liczba kolumn
19

Kolumny z brakami [%]
liczba_pasow: 56, numer_domu: 43, droga_publiczna: 11, ulica: 4, data_zgloszenia: 2

Okres
2018-01-01 – 2024-12-12; bez daty: 61%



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
