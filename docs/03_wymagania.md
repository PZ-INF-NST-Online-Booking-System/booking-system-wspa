# 03. Wymagania

## 3.1. Wymagania funkcjonalne

<!-- Priorytet MoSCoW: M (Must), S (Should), C (Could), W (Won't - tym razem nie). Źródło: kto/co zgłosiło wymaganie (INT-xx, wywiad z dnia 2026-11-21: U-xx ustalenie, S-xx kwestia otwarta, karta Z-01). -->

| ID    | Wymaganie (System musi/powinien…)                                                                                                                                                                                                                                            | Aktor                    | Priorytet | Źródło                              | Historyjki |
| ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------ | --------- | ----------------------------------- | ---------- |
| WF-01 | System musi umożliwiać Klientowi rezerwację wybranej Usługi u wybranego Pracownika w Wolnym terminie, bez zakładania konta. Rezerwacja ma od razu status POTWIERDZONA, bez akceptacji przez Usługodawcę.                                                                     | Klient                   | M         | INT-03, wywiad U-07, U-28           | US-01      |
| WF-02 | System powinien pozwalać Klientowi wybrać opcję „dowolny Pracownik” i przydzielać Rezerwację wolnemu Pracownikowi, przy czym właścicielka jest wybierana jako ostatnia w kolejności.                                                                                         | Klient                   | S         | wywiad U-12                         | US-02      |
| WF-03 | System musi wyznaczać Wolne terminy na podstawie Grafiku dostępności Pracownika, czasu trwania Usługi, Czasu buforowego danej Usługi, istniejących Rezerwacji, Horyzontu rezerwacji i Minimalnego wyprzedzenia oraz pokazywać na stronie wyłącznie terminy faktycznie wolne. | System                   | M         | wywiad U-09, U-10, U-11, U-28       | US-03      |
| WF-04 | System musi uniemożliwiać utworzenie dwóch Rezerwacji tego samego Pracownika na zachodzące na siebie Terminy.                                                                                                                                                                | System                   | M         | INT-01, wywiad U-05                 | US-04      |
| WF-05 | System musi wymagać przy Rezerwacji imienia, nazwiska, numeru telefonu i adresu e-mail oraz zgody na przetwarzanie danych, a nie zbierać adresu zamieszkania ani daty urodzenia. Przy Rezerwacji założonej przez Administratora adres e-mail jest opcjonalny (WF-06).        | Klient                   | M         | wywiad U-14                         | US-01      |
| WF-06 | System musi umożliwiać Administratorowi założenie Rezerwacji w imieniu Klienta, który zadzwonił, także gdy Klient nie ma adresu e-mail. Taki Klient dostaje Powiadomienia SMS-em.                                                                                            | Administrator            | M         | wywiad U-22, U-23, S-08             | US-05      |
| WF-07 | System musi umożliwiać Klientowi anulowanie Rezerwacji Linkiem do anulowania najpóźniej 24 godziny przed Terminem (Reguła anulowania).                                                                                                                                       | Klient                   | M         | INT-03, wywiad U-15                 | US-06      |
| WF-08 | System musi umożliwiać Administratorowi anulowanie Rezerwacji po upływie Reguły anulowania, gdy Klient odwoła ją telefonicznie. Taka Rezerwacja dostaje status ANULOWANA, a nie NIEOBECNA.                                                                                   | Administrator            | M         | wywiad U-15, U-16                   | US-07      |
| WF-09 | System powinien umożliwiać Administratorowi oznaczenie Nieobecności Klienta po upływie Terminu (status NIEOBECNA) i zapisywać liczbę Nieobecności przy danych Klienta, bez konieczności prowadzenia notatek o Kliencie (WF-16).                                              | Administrator            | S         | wywiad U-16, U-17, S-01             | US-08      |
| WF-10 | System powinien blokować samodzielną rezerwację na stronie dla Klienta, który ma dwie Nieobecności. Taki Klient może się umówić tylko przez Administratora.                                                                                                                  | System                   | S         | wywiad U-17, S-01                   | US-08      |
| WF-11 | System musi nie pozwalać zapisać Klienta na Usługę wymagającą Konsultacji, dopóki Klient nie odbył Konsultacji. Konsultacja jest Usługą o czasie 15 minut i cenie 0 zł.                                                                                                      | Klient                   | M         | wywiad U-08, S-07                   | US-09      |
| WF-12 | System musi umożliwiać Administratorowi prowadzenie katalogu Usług: nazwa, opis, czas trwania, cena, Czas buforowy, oznaczenie wymaganej Konsultacji i lista Pracowników wykonujących Usługę.                                                                                | Administrator            | M         | INT-01, wywiad U-08, U-11, U-29     | US-10      |
| WF-13 | System musi umożliwiać Administratorowi ustalanie Grafiku dostępności Pracownika (stała podstawa tygodniowa), dodawanie Wyjątków w grafiku i Dni wolnych oraz odwołanie całego dnia Pracownika także w trakcie dnia. Wolne terminy tego dnia od razu znikają ze strony.      | Administrator            | M         | wywiad U-13                         | US-10      |
| WF-14 | System musi pokazywać Administratorowi jeden kalendarz Rezerwacji całego Usługodawcy, ze wszystkimi Pracownikami.                                                                                                                                                            | Administrator            | M         | INT-01, wywiad U-01                 | US-11      |
| WF-15 | System powinien pokazywać zalogowanemu Pracownikowi jego własny dzień z Rezerwacjami i numerem telefonu Klienta. Pracownik nie widzi cennika i nie edytuje Grafików dostępności.                                                                                             | Pracownik                | S         | INT-02, wywiad U-21                 | US-12      |
| WF-16 | System mógłby prowadzić Kartotekę klientów z notatkami o Kliencie (numer farby, utleniacz, czas), widocznymi dla Administratora i Pracownika. Klient wskazał tę funkcję jako możliwą do pominięcia w pierwszej wersji.                                                       | Administrator, Pracownik | C         | wywiad U-18, S-01                   | -          |
| WF-17 | Jeśli Kartoteka klientów wejdzie do zakresu (WF-16), system musi wyróżniać w niej uczulenia i choroby skóry Klienta tak, by Pracownik zauważył je przed rozpoczęciem Usługi. Sposób wyróżnienia projektujemy w dokumencie 07 w M4.                                           | Pracownik                | C         | wywiad U-20, S-01                   | -          |
| WF-18 | System musi wysyłać Klientowi e-mailem Powiadomienia: potwierdzenie Rezerwacji, Przypomnienie przed Terminem i informację o Anulowaniu rezerwacji.                                                                                                                           | System                   | M         | INT-03, wywiad U-24, U-25           | US-13      |
| WF-19 | System powinien wysyłać Powiadomienia także SMS-em i pozwalać wybrać Kanał powiadomienia dla każdego typu Powiadomienia. Klient bez adresu e-mail dostaje potwierdzenie i Przypomnienie SMS-em.                                                                              | System                   | S         | wywiad U-24, U-25, S-08, karta Z-01 | US-13      |
| WF-20 | System powinien pokazywać Administratorowi przy Rezerwacji, że wysyłka Powiadomienia się nie udała, żeby mógł zadzwonić do Klienta.                                                                                                                                          | Administrator            | S         | wywiad U-26                         | US-13      |
| WF-21 | System powinien pozwalać Administratorowi oznaczyć przy Rezerwacji, że zadatek został przyjęty poza systemem.                                                                                                                                                                | Administrator            | S         | wywiad S-09                         | -          |
| WF-22 | System musi umożliwiać Administratorowi i Pracownikowi logowanie, zmianę i reset hasła. Klient rezerwuje bez konta.                                                                                                                                                          | Administrator, Pracownik | M         | INT-01, INT-02, 1.5                 | US-14      |
| WF-23 | System w tej wersji nie będzie przyjmował płatności ani zadatków online przy Rezerwacji.                                                                                                                                                                                     | Klient                   | W         | karta Z-01, wywiad S-06             | -          |
| WF-24 | System w tej wersji nie będzie obsługiwał wielu lokalizacji jednego Usługodawcy.                                                                                                                                                                                             | Administrator            | W         | wywiad U-06                         | -          |
| WF-25 | System musi umożliwiać Administratorowi ustawienie parametrów rezerwowania: strefy czasowej, Kroku terminu, Horyzontu rezerwacji, Minimalnego wyprzedzenia i Reguły anulowania.                                                                                              | Administrator            | M         | 1.5, wywiad U-09, U-10, U-15        | US-10      |

Aktor „System” oznacza zachowanie automatyczne, bez działania któregokolwiek z aktorów z sekcji 1.4. Wymagania o priorytecie Could nie mają historyjek, bo historyjki piszemy dla zakresu Must i Should.

Rozkład priorytetów: 14 Must, 7 Should, 2 Could, 2 Won't. Udział Must to 56% liczby wymagań, zgodnie z zasadą, że Must nie przekracza około 60% pracy.

## 3.2. Wymagania niefunkcjonalne

<!-- Każde wymaganie MUSI być mierzalne/weryfikowalne. Kategorie jakości wg ISO/IEC 25010 (wyd. 2023; w nawiasie nazwy z wyd. 2011). Wymagania prawne to ograniczenia spoza modelu jakości – zapisujemy je w tej samej tabeli z kategorią „Ograniczenie prawne”. -->


| ID | Kategoria | Wymaganie | Miara / sposób weryfikacji | Priorytet | Źródło |
|---|---|---|---|---|---|
| WNF-01 | Efektywność wydajnościowa | System wyznacza i wyświetla listę faktycznie wolnych Terminów w czasie nieprzekraczającym 2 sekund dla 95% żądań. Obliczanie dostępności uwzględnia Grafik dostępności, Wyjątki w grafiku, czas trwania Usługi, Czas buforowy oraz istniejące Rezerwacje. Test obejmuje dane odpowiadające obciążeniu około 100 wizyt tygodniowo, ze szczególnym uwzględnieniem piątkowego szczytu i Horyzontu rezerwacji wynoszącego 60 dni. | 95. percentyl czasu odpowiedzi ≤ 2 s; test obciążeniowy na reprezentatywnym zbiorze danych; pomiar czasu od wysłania żądania do wyświetlenia listy Wolnych terminów. | M | U-03, U-09 |
| WNF-02 | Bezpieczeństwo | Dostęp do danych klientów, w szczególności notatek zawierających informacje o alergiach i chorobach skóry, jest ograniczony do Administratora oraz Pracownika w zakresie jego własnego grafiku. Klient nie ma dostępu do wewnętrznych notatek. Konta Administratora i Pracownika wymagają uwierzytelnienia, a dostęp do chronionych operacji jest sprawdzany po stronie serwera. Hasła nie są przechowywane w postaci jawnej. | 100% chronionych operacji sprawdzanych pod kątem uprawnień; 0 przypadków nieuprawnionego dostępu w testach ról. Testy dostępu dla Klienta, Pracownika i Administratora; kontrola sposobu przechowywania haseł i obsługi sesji. | S | U-20, U-21 |
| WNF-03 | Zdolność interakcji (użyteczność) | Mediana czasu dokonania samodzielnej Rezerwacji przez Klienta na publicznej stronie rezerwacji, od otwarcia strony do otrzymania potwierdzenia, nie przekracza 2 minut. | Mediana czasu ≤ 2 minuty. Test użyteczności z udziałem 5 osób, które wcześniej nie korzystały ze strony. Pomiar czasu wykonania pełnego procesu Rezerwacji. | M | CEL-02 |
| WNF-04 | Zdolność interakcji: inkluzywność (dostępność cyfrowa) | Publiczna strona rezerwacji, w pierwszej kolejności formularz wyboru Usługi, Pracownika i Wolnego terminu oraz proces potwierdzania Rezerwacji, spełnia wymagania WCAG 2.2 na poziomie AA. | Audyt zgodności z WCAG 2.2 AA: testy automatyczne i manualne, obsługa klawiaturą, kontrola etykiet formularzy, kontrastu oraz komunikatów o błędach. | S | CEL-02 |
| WNF-05 | Niezawodność | System obsługuje wysyłanie powiadomień e-mail i SMS. W przypadku nieudanej wysyłki system ponawia próbę maksymalnie 2 razy po pierwszej próbie, w odstępach 5 minut. Nieudana wysyłka jest zapisywana i widoczna Administratorowi w panelu przy Rezerwacji. Docelowo co najmniej 98% poprawnych zleceń wysyłki powinno zostać przyjętych przez zewnętrznego dostawcę w ciągu 15 minut od pierwszej próby. | Maksymalnie 3 próby wysyłki; odstęp między próbami 5 minut; co najmniej 98% poprawnych zleceń przyjętych przez dostawcę w ciągu 15 minut; 100% nieudanych wysyłek widocznych w panelu. Test integracyjny z symulacją awarii dostawcy i kontrolą statusów wysyłki. | M | U-23, U-25, U-26 |
| WNF-06 | Łatwość utrzymania (utrzymywalność) | | | | |
| WNF-07 | Ograniczenie prawne (poza ISO 25010) | System przetwarza dane osobowe zgodnie z RODO. Dane klientów są przechowywane przez określony okres, po którego upływie są usuwane lub anonimizowane zgodnie z przyjętymi zasadami retencji. Konkretny okres przechowywania danych pozostaje do ustalenia po rozstrzygnięciu kwestii S-02. | Weryfikacja zakresu przetwarzanych danych, zasad retencji i mechanizmu usuwania lub anonimizacji danych po upływie ustalonego okresu. Kontrola dokumentacji i test działania mechanizmu retencji po podjęciu decyzji S-02. | M | U-19, U-20 (S-02 – do rozstrzygnięcia) |


## 3.3. Historyjki użytkownika

<!--
Format: Jako <aktor> chcę <cel>, aby <korzyść>.
Kryteria akceptacji w formacie Given/When/Then (Zakładając/Gdy/Wtedy). Min. 2 kryteria na historyjkę, w tym 1 scenariusz błędny.
Historyjka spełnia INVEST.
-->

### US-01: Rezerwacja wolnego zasobu

**Jako** Klient **chcę** zarezerwować wolną salę w wybranym terminie, **aby** mieć pewność, że będzie dostępna na moje zajęcia.

- Wymaganie: WF-01 · Priorytet: M · Szacunek: [punkty / S-M-L]

**Kryteria akceptacji:**

```gherkin
Scenariusz: Udana rezerwacja
  Zakładając że jestem zalogowanym Klientem
  I sala 2.14 jest wolna 12.11 w godz. 10:00–12:00
  Gdy wybiorę tę salę i ten termin i potwierdzę rezerwację
  Wtedy rezerwacja otrzyma status POTWIERDZONA
  I otrzymam e-mail z potwierdzeniem

Scenariusz: Termin zajęty
  Zakładając że sala 2.14 jest zajęta 12.11 w godz. 11:00–13:00
  Gdy spróbuję zarezerwować ją na 10:00–12:00
  Wtedy zobaczę komunikat o kolizji terminów
  I rezerwacja nie zostanie utworzona
```

### US-02: …

## 3.4. Reguły biznesowe

<!-- Reguła opisuje, jak działa dziedzina, niezależnie od ekranu i technologii. Scenariusze w historyjkach przywołują regułę przez identyfikator, zamiast powtarzać jej treść. Źródło: ustalenia z wywiadu (U-xx) w protokole z 2026-11-21. -->

| ID    | Reguła                                                                                                                                                                                                                                                                                | Źródło     | Dotyczy                           |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------------------------- |
| RB-01 | Rezerwacja złożona na Wolny termin otrzymuje status POTWIERDZONA w chwili zapisania. Usługodawca nie zatwierdza jej osobno i nie ma stanu oczekiwania na potwierdzenie.                                                                                                               | U-07       | WF-01, US-01                      |
| RB-02 | Na Usługę oznaczoną jako wymagającą Konsultacji Klient może zarezerwować Termin tylko wtedy, gdy ma Rezerwację Konsultacji w statusie ZREALIZOWANA. Konsultacja jest Usługą o czasie trwania 15 minut i cenie 0 zł.                                                                   | U-08       | WF-11, WF-12, US-09               |
| RB-03 | Klient może rezerwować Terminy wyłącznie w Horyzoncie rezerwacji, domyślnie 60 dni od dnia złożenia Rezerwacji. Terminów późniejszych system nie pokazuje.                                                                                                                            | U-09       | WF-03, WF-25, US-03               |
| RB-04 | Między złożeniem Rezerwacji a jej Terminem musi minąć co najmniej Minimalne wyprzedzenie, domyślnie 2 godziny. Terminów bliższych system nie pokazuje.                                                                                                                                | U-10       | WF-03, WF-25, US-03               |
| RB-05 | Po każdej Rezerwacji system blokuje u tego samego Pracownika Czas buforowy przypisany do Usługi: domyślnie 5 minut po manicure, 15 minut po strzyżeniu, 30 minut po koloryzacji. Czas buforowy liczy się do kolizji Terminów tak samo jak czas trwania Usługi.                        | U-11       | WF-03, WF-12, US-03               |
| RB-06 | Klient może anulować Rezerwację Linkiem do anulowania najpóźniej 24 godziny przed Terminem (Reguła anulowania). Po upływie tego czasu link przestaje działać i Rezerwację może anulować wyłącznie Administrator; taka Rezerwacja otrzymuje status ANULOWANA, a nie NIEOBECNA.         | U-15, U-16 | WF-07, WF-08, US-06, US-07        |
| RB-07 | Klient, który ma dwie Nieobecności, traci możliwość samodzielnej rezerwacji na publicznej stronie rezerwacji. Rezerwację dla takiego Klienta może założyć wyłącznie Administrator, który decyduje o tym indywidualnie. Blokadę zdejmuje Administrator.                                | U-17       | WF-09, WF-10, US-08               |
| RB-08 | Każda Rezerwacja wymaga numeru telefonu Klienta. Adres e-mail jest wymagany przy Rezerwacji złożonej samodzielnie przez Klienta, a opcjonalny przy Rezerwacji założonej przez Administratora. Klient bez adresu e-mail dostaje Powiadomienia wyłącznie kanałem SMS.                   | U-14, U-23 | WF-05, WF-06, WF-19, US-01, US-05 |
| RB-09 | Potwierdzenie Rezerwacji wysyłane jest niezwłocznie po jej złożeniu, informacja o Anulowaniu rezerwacji niezwłocznie po anulowaniu, a Przypomnienie dzień przed Terminem o godzinie 18.00. Rezerwacja złożona po tej godzinie w dniu poprzedzającym Termin nie dostaje Przypomnienia. | U-25       | WF-18, WF-19, US-13               |

Dwie rzeczy, których klient nie rozstrzygnął i które domykamy w M3, przy modelu dziedziny:

- **Okres ważności Konsultacji (RB-02).** Nie ustalono, czy Konsultacja odbyta pół roku wcześniej nadal uprawnia do rezerwacji rozjaśniania. Do czasu rozstrzygnięcia przyjmujemy, że uprawnia bez ograniczenia czasowego.
- **Zerowanie licznika Nieobecności (RB-07).** Nie ustalono, czy licznik zeruje się po jakimś czasie albo po zrealizowanej wizycie. Do czasu rozstrzygnięcia licznik nie zeruje się samoczynnie.

Drugie Przypomnienie, wysyłane rano w dniu wizyty, o które pytał klient (U-25), nie wchodzi do zakresu MVP. Służy głównie usługodawcy, który chce zdążyć obsadzić zwolniony Termin, a nie Klientowi, i wraca jako kandydat na rozszerzenie po MVP.
