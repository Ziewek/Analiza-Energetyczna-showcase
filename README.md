<div align="center">

# Energy Tariff Analysis Engine

**Silnik analityczny do audytu kosztów energii elektrycznej dla firm — automatyczna diagnoza przepłat na podstawie 15-minutowych profili zużycia.**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Vectorized-150458?logo=pandas&logoColor=white)
![Tests](https://img.shields.io/badge/Tests-pytest-0A9EDC?logo=pytest&logoColor=white)

</div>

> [!IMPORTANT]
> **To jest projekt DEMONSTRACYJNY (portfolio).**
> Stawki taryfowe użyte w silniku są **przykładowe (mockowe)** i **nie pochodzą
> z aktualnej taryfy URE ani z taryf konkretnych OSD**. Dane wejściowe na zrzutach
> ekranu są **syntetyczne**. **Kod źródłowy nie jest publikowany** — repozytorium
> prezentuje wyłącznie kompetencje, architekturę wysokopoziomową i efekt końcowy.

---

## Dlaczego ten projekt

Firmy w Polsce regularnie przepłacają za energię elektryczną — przez źle dobraną
moc umowną, nieoptymalną grupę taryfową lub kary za pobór mocy biernej. Ręczna
diagnoza wymaga przejrzenia kilkudziesięciu tysięcy pomiarów rocznie (profil
15-minutowy daje ok. 35 040 rekordów w roku), co w praktyce eliminuje analizę
opartą o intuicję. Silnik automatyzuje całą diagnozę: przyjmuje surowy odczyt
z licznika, odtwarza obecny roczny koszt i wycenia kwotowo zidentyfikowane
obszary oszczędności.

## Najważniejsze decyzje techniczne

- **W pełni zwektoryzowane przetwarzanie szeregów czasowych** (pandas / numpy)
  — bez pętli po rekordach, analiza dziesiątek tysięcy pomiarów w ułamku sekundy.
- **Architektura bezstanowa** — dane wejściowe przychodzą z żądaniem,
  silnik niczego trwale nie zapisuje. Łatwy do skalowania horyzontalnego.
- **Konfiguracja rynkowa oddzielona od logiki biznesowej** — stawki, opłaty
  i parametry taryf żyją jako dane, nie kod. Aktualizacja cennika nie wymaga
  zmian w silniku.
- **Deklaratywne, łatwo rozszerzalne modelowanie złożonej domeny** —
  obsługa wielu grup taryfowych niskiego i średniego napięcia, w tym taryf
  ze **strefami czasowymi zmiennymi sezonowo** (inne godziny szczytu latem
  i zimą), z uwzględnieniem **kalendarza polskich świąt**.
- **Solidny zestaw testów jednostkowych i integracyjnych**, pokrywający
  również przypadki skrajne (zerowe zużycie, znaczące przekroczenia mocy
  umownej, przejścia między sezonami taryfowymi).

## Możliwości analityczne

| Obszar | Co robi silnik |
| --- | --- |
| **Optymalizacja mocy umownej** | Dobiera moc umowną minimalizującą łączny koszt roczny — uwzględniając zarówno koszt rezerwacji mocy, jak i opłaty za jej przekroczenia. |
| **Analiza mocy biernej** | Wycenia kary za pobór mocy biernej w obecnym profilu i wskazuje, czy inwestycja w kompensację jest opłacalna (wraz z prostym horyzontem zwrotu). |
| **Porównanie grup taryfowych** | Przelicza pełny koszt roczny dla wszystkich dostępnych grup taryfowych przy tym samym profilu zużycia i rekomenduje grupę najtańszą. |

## Stos technologiczny

| Warstwa | Technologie |
| --- | --- |
| **Backend / API** | Python 3.10+, FastAPI, Uvicorn, Pydantic |
| **Silnik analityczny** | pandas, numpy |
| **Raporty PDF** | ReportLab, matplotlib |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript (ES6+), Plotly.js |
| **Testy** | pytest |

## Zrzuty ekranu

<table>
  <tr>
    <td align="center"><strong>Panel analityczny — podsumowanie audytu</strong></td>
    <td align="center"><strong>Panel diagnostyczny — wejście</strong></td>
    <td align="center"><strong>Wizualizacje — porównanie taryf, mapa cieplna, profil mocy</strong></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/dashboard.png" alt="Panel analityczny — zidentyfikowany wyciek kapitału, baseline i potencjały oszczędności"/></td>
    <td><img src="docs/screenshots/report-overview.png" alt="Panel diagnostyczny v2.0 — formularz wgrania profilu energetycznego klienta"/></td>
    <td><img src="docs/screenshots/report-charts.png" alt="Wizualizacje raportu — porównanie kosztów taryf, mapa cieplna zużycia i profil mocy w skali roku"/></td>
  </tr>
</table>

## Architektura w skrócie

System składa się z czterech wyraźnie wydzielonych warstw, komunikujących się
przez jasne kontrakty danych:

- **Warstwa API** — lekki serwis HTTP zbudowany na FastAPI. Odpowiada wyłącznie
  za walidację żądania (Pydantic), wstępne parsowanie pliku wejściowego CSV
  oraz orkiestrację: wywołanie silnika, generatora raportu i zwrócenie wyniku.
  Brak stanu po stronie serwera.
- **Silnik analityczny** — czyste, deterministyczne obliczenia oparte
  na pandas/numpy. Operuje na znormalizowanym profilu 15-minutowym i konfiguracji
  rynkowej. Każdy moduł analityczny (moc umowna, moc bierna, porównanie taryf)
  jest niezależny i testowalny w izolacji.
- **Generator raportów** — komponent budujący raport PDF (ReportLab) wraz
  z wykresami statycznymi (matplotlib) oraz raport interaktywny renderowany
  po stronie przeglądarki (Plotly.js).
- **Frontend** — lekki interfejs bez frameworka (Vanilla JS + Plotly).
  Odpowiada za wgranie pliku, prezentację wyników i drill-down do wykresów.

Cały przepływ danych jest jednokierunkowy: *plik CSV → znormalizowany profil →
wyniki analiz → raport*. Brak ukrytych zależności między modułami analitycznymi
— każdy z nich może być rozwijany niezależnie.

## Testy

Pakiet testów obejmuje:

- **Optymalizację mocy umownej w obu kierunkach** — zarówno scenariusze, w których
  optymalna moc jest niższa od obecnej (przewymiarowanie), jak i wyższa
  (chroniczne przekroczenia generujące kary).
- **Przypadki skrajne** — m.in. profile z zerowym zużyciem, profile z bardzo
  dużymi, krótkotrwałymi przekroczeniami mocy umownej oraz dane niekompletne.
- **Sezonowość stref taryfowych** — poprawność klasyfikacji godzin szczytu
  i pozaszczytu na przejściu zima/lato, z uwzględnieniem kalendarza polskich
  świąt państwowych.
- **Porównanie taryf** — spójność wyceny tego samego profilu w różnych grupach
  taryfowych oraz poprawność wskazania taryfy optymalnej.
- **Testy integracyjne API** — pełna ścieżka od żądania HTTP do wygenerowanego
  raportu, na danych syntetycznych o znanym oczekiwanym wyniku.

## Czego nauczył mnie ten projekt

- **Wydajność przez wektoryzację, nie przez optymalizację mikro.** Przepisanie
  pętli po rekordach na operacje wektorowe pandas/numpy daje rzędy wielkości
  większy zysk niż jakiekolwiek lokalne mikro-optymalizacje. Przy 35 tys.
  rekordów rocznie różnica między „działa" a „działa interaktywnie" to właśnie
  ta decyzja.
- **Testy są nieodzowne przy obliczeniach finansowych.** Wynik silnika trafia
  bezpośrednio do oferty handlowej — błąd o 1% to realne pieniądze klienta
  i wiarygodność dostawcy. Testy z ręcznie wyliczonymi oczekiwanymi kwotami
  okazały się najtańszym sposobem na spokojny sen.
- **Złożoność domeny należy modelować deklaratywnie, nie kodem.** Taryfy
  energetyczne to dziesiątki parametrów, sezonowych wyjątków i reguł. Trzymanie
  ich jako danych (a nie jako gałęzi `if`) sprawiło, że dodanie nowej grupy
  taryfowej jest zmianą konfiguracji, a nie refaktorem silnika.

---

<sub>Autor: **Rafał Ziewiecki** &nbsp;·&nbsp; Repozytorium: `Analiza Energetyczna - showcase`</sub>
