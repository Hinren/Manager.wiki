Apka ma służyć optymalizacji pracy. Rzeczy do zrobienia:
1. Testowanie zapytań LINQ wraz z optymalizacją (testy wydajnościowe)
2. Testowanie regex-ów coś na zasadzie jak 101regex. Czytelnie, szybko i sprawnie wraz z podpowiedziami. 
3. Robienie backup bazy bądź podgrywanie jej pod nową nazwą. Hurtowe edytowanie ustawień apki.
4. Odpalanie skryptów do optymalizacji pracy np z git-em
5. Sprawne zarządzanie ustawieniami VS. Szybkie podgrywanie i tworzenie snippetów. 
6. Wykrywanie fragmentów do optymalizację. Zbyt dużo referencji do tego samego kodu. Zbyt dużo parametrów w metodach etc. 
7. Pingowanie stron czy działają
8. Automatyczne opisywanie property, ale tylko niektórych rzeczy, które by szło z automatu wygenerować: 
np 
<summary>
Id of <see creg="Master.DB..."/>
<seelaso cref = "Entities.Contract" />

dorobić automatyczne generowanie takich opisów 

dać też możliwość opisywania enumów 
np 
enumName etc
0 - opcja 1
1 - opcja 2
2 - opcja 3 etc

drugą kwestią jest dodawanie informacji do summary kiedy są użyte atrybuty. Np jeśli jest użyty atrybut Required to powinno automatycznie wygenerować opis że jest to pole wymagane. Tak samo tworzymy obiekty na podstawie danych bazodanowych mapowania etc i jeśli np uzupełnimy nasze podstawowe encje bazodanowe to opis summary powinień się przenieść na inne modele z których te wartości są mapowane. 
Jeśli klasa coś implementuje dziedziczy powinno dodawać informacje coś w stylu Implements the < see cref="namespace" />

9. Mechanizm szybkie nauki. Integracja funkcjonalności z ANKI. Założenie jest następujące. Stosując zasadę pareto chcesz szybko uzupełnić słownictwo techniczne w obcym języku by móc szybko je przyswoić. Funkcjonalność działała by następująco, że puszczam jakis dokument do apki, a on wyłuskuje Ci informacje o każdym słowie (bez powtarzania tych samych) na tej podstawie możesz szybko uzupełnić sobie słówka do nauki. Być może jakaś walidacja takiego słownictwa z istniejącymi w aplikacji? Wpięty tranlator, który pokazywałby nowe słówko i jego tłumaczenia? 

10. Generowanie dokumentacji kodu. Robienie wykresów, odnośników etc najlepiej w html Temat bardzo szeroki i do obgadania np Doxygen jest takim ciekawym narzędziem. 

11. Szybkie szukanie logów kiedy jest Nlog użyty etc