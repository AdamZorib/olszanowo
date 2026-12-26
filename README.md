# Olszanowo · Elsenau

Kronika wsi w gminie Rzeczenica, powiat człuchowski. Wydanie drugie z 23 grudnia 2026 r., połączone z dwóch niezależnie przygotowanych wersji.

## Czytanie

Otwórz `index.html`. Kronika zawiera reprodukcje dokumentów, mapę z punktami, spacer po wsi, indeks osób i niemieckie streszczenie. Wybierz przypis, żeby przejść do opisu źródła. Krótszą wersję, opowiedzianą po kolei, otwiera plik `opowiesc.html`.

Opowieść można też odsłuchać na stronie. Nagrania z katalogu `audio` czyta głos syntetyczny Google Chirp 3 HD (Algieba).

Obie strony, ilustracje i kroje pisma działają lokalnie. Odsyłacze do bibliotek, archiwów i sąsiednich kronik wymagają internetu.

Strona jest częścią serii [Ziemia Czarne](https://adamzorib.github.io/czarne/).

## Późniejsze poprawki

Edytuj teksty w `index.html` i `opowiesc.html`. Po zmianie faktów sprawdź oba. Kopie redakcyjne `Kronika.md` oraz `Zrodla.csv` powstają z głównej kroniki:

```sh
python3 narzedzia/eksport.py
python3 narzedzia/sprawdz.py
```

Skrypty korzystają ze standardowej biblioteki Pythona 3.

## Źródła i prawa do materiałów

- Okładka: współczesna ilustracja, wykonana z pomocą sztucznej inteligencji i inspirowana kościołem w Olszanowie. Postać, droga i układ zabudowy są wyobrażone.
- Dwa zdjęcia kościoła (1986 i 1987): slajdy Elżbiety Szalewskiej, Bałtycka Biblioteka Cyfrowa, licencja [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.pl).
- Kościół w 1927 roku: Werner Köhler, Foto Marburg, licencja [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.pl).
- Ambona, ołtarz, folwark i szkoła: użytkownik VManteuffel, Wikimedia Commons, licencja [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.pl).
- Pochodzenie pozostałych materiałów podano w podpisach i wykazie źródeł. Przy dalszym wykorzystaniu zachowaj podpisy i sprawdź warunki właściwe dla danego materiału. Licencje krojów pisma znajdują się w katalogu `assets`.
