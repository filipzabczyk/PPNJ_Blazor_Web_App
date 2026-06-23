# Projekt – Aplikacja webowa Blazor z analizą nastroju ML.NET

Projekt realizowany w ramach laboratorium z przedmiotu **Platformy Programistyczne .NET i Java**.

Projekt przedstawia aplikację webową napisaną w technologii **Blazor Web App** z wykorzystaniem platformy **ASP.NET Core**. Aplikacja została rozszerzona o dodatkowe funkcjonalności związane z obsługą danych w komponencie Blazor oraz o prostą analizę nastroju tekstu przy użyciu biblioteki **ML.NET**.

# Opis działania

Aplikacja została utworzona jako projekt typu **Blazor Web App** w środowisku Visual Studio 2022. Projekt wykorzystuje domyślny szablon aplikacji Blazor, który został następnie zmodyfikowany i rozszerzony.

W aplikacji dostępna jest strona z prognozą pogody oraz strona służąca do analizy nastroju tekstu. Strona pogodowa prezentuje dane w tabeli i umożliwia ich filtrowanie. Strona analizy nastroju korzysta z wytrenowanego modelu ML.NET, który klasyfikuje wpisany tekst jako pozytywny, negatywny lub neutralny.

# Zrealizowane funkcjonalności

Program umożliwia:

- uruchomienie aplikacji webowej Blazor,
- przechodzenie między podstronami za pomocą menu nawigacyjnego,
- wyświetlanie prognozy pogody na 10 dni,
- obliczanie liczby ciepłych dni,
- filtrowanie dni z temperaturą powyżej 15°C,
- przywracanie pełnej tabeli prognozy,
- filtrowanie danych po opisie pogody,
- wpisanie tekstu do analizy nastroju,
- wykorzystanie modelu ML.NET do klasyfikacji tekstu,
- wyświetlenie wyniku klasyfikacji nastroju.

# Główne pliki projektu

## Weather.razor

Plik odpowiada za stronę z prognozą pogody.

Zawiera logikę:

- generowania danych poodowych,
- wyświetlania tabeli z prognozą,
- obliczania liczby ciepłych dni,
- filtrowania dni z temperaturą powyżej 15°C,
- filtrowania danych po nazwie pogody,
- przywracania pełnej listy danych,
- przypisywania opisu pogody na podstawie temperatury.

Strona znajduje się w lokalizacji:

```text
Components/Pages/Weather.razor
```

## Sentiment.razor

Plik odpowiada za stronę analizy nastroju tekstu.

Zawiera:

- pole tekstowe dla użytkownika,
- przycisk uruchamiający analizę,
- wywołanie modelu ML.NET,
- wyświetlenie wyniku klasyfikacji.

Strona znajduje się w lokalizacji:

```text
Components/Pages/Sentiment.razor
```

## NavMenu.razor

Plik zawiera menu nawigacyjne aplikacji.

Do menu dodano odnośnik do strony:

```text
Analiza nastroju
```

## MLModel.consumption.cs

Plik wygenerowany przez **ML.NET Model Builder**.

Zawiera klasy oraz metody potrzebne do użycia wytrenowanego modelu w aplikacji.

# Jak działa aplikacja

Po uruchomieniu aplikacji użytkownik może przechodzić między dostępnymi podstronami za pomocą menu bocznego.

Na stronie **Weather** generowana jest przykładowa prognoza pogody dla 10 dni. Dane prezentowane są w tabeli. Użytkownik może odfiltrować tylko ciepłe dni, przywrócić pełną tabelę lub wyszukać dane po opisie pogody, na przykład `Warm`, `Hot` albo `Freezing`.

Opis pogody jest przypisywany na podstawie temperatury, dzięki czemu wartości w tabeli są logicznie powiązane z temperaturą.

Na stronie **Analiza nastroju** użytkownik wpisuje tekst w języku angielskim. Po kliknięciu przycisku aplikacja przekazuje tekst do modelu ML.NET, a następnie wyświetla przewidywany nastrój tekstu.

Przykładowe wyniki klasyfikacji:

```text
positive
negative
neutral
```

# Przykład działania analizy nastroju

Dla tekstu:

```text
I am very happy today
```

model może zwrócić wynik:

```text
positive
```

Dla tekstu:

```text
This is terrible
```

model może zwrócić wynik:

```text
negative
```

# Dane treningowe

Model ML.NET został wytrenowany na zbiorze danych dotyczącym analizy sentymentu tekstu.

Jako kolumnę wejściową wykorzystano:

```text
text
```

Jako kolumnę przewidywaną wykorzystano:

```text
sentiment
```

Model przewiduje jedną z etykiet:

- `positive`,
- `negative`,
- `neutral`.

# Technologie

Projekt wykorzystuje:

- C#,
- .NET 8,
- ASP.NET Core,
- Blazor Web App,
- Razor Components,
- ML.NET,
- ML.NET Model Builder,
- Visual Studio 2022,
- Bootstrap.

# Wnioski

Blazor pozwala tworzyć aplikacje webowe z wykorzystaniem języka C# oraz komponentów Razor. Dzięki temu możliwe jest połączenie kodu odpowiedzialnego za wygląd strony z logiką aplikacji.

Modyfikacja strony pogodowej pokazała sposób obsługi danych, filtrowania kolekcji oraz reagowania na zdarzenia użytkownika.

Wykorzystanie ML.NET umożliwiło dodanie prostego modelu uczenia maszynowego bez ręcznej implementacji algorytmów klasyfikacji. Narzędzie Model Builder pozwala szybko wytrenować model i wygenerować kod potrzebny do jego użycia w aplikacji.

Projekt pokazuje podstawowe połączenie aplikacji webowej Blazor z modelem uczenia maszynowego ML.NET.
