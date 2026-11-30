# 05. Architektura systemu

## 5.1. Styl architektoniczny i uzasadnienie

<!-- np. monolit modularny / trójwarstwowa aplikacja web / SPA + REST API. Szczegółowe uzasadnienia w ADR. -->

## 5.2. Diagram kontekstu (C4, poziom 1)

```mermaid

C4Context
    title Diagram kontekstu - System rezerwacji wizyt

    Person(klient, "Klient", "Rezerwuje wizyty bez konta i anuluje je linkiem z wiadomości")
    Person(pracownik, "Pracownik", "Loguje się i przegląda swój dzień")
    Person(admin, "Administrator", "Właścicielka lub recepcja; zarządza usługami, pracownikami, grafikami, kartoteką i konfiguracją")

    System(sys, "System rezerwacji wizyt", "Obsługuje rezerwacje wizyt w salonie")

    System_Ext(mail, "Serwer poczty elektronicznej", "Wysyła potwierdzenia, przypomnienia i informacje o anulowaniu")
    System_Ext(sms, "Bramka SMS", "Wysyła powiadomienia SMS przez API operatora")

    Rel(klient, sys, "Rezerwuje wizyty i anuluje je linkiem z wiadomości", "HTTPS")
    Rel(pracownik, sys, "Loguje się i przegląda swój dzień", "HTTPS")
    Rel(admin, sys, "Zarządza usługami, pracownikami, grafikami, kartoteką i konfiguracją", "HTTPS")

    Rel(sys, mail, "Wysyła potwierdzenia, przypomnienia i informacje o anulowaniu", "SMTP")
    Rel(sys, sms, "Wysyła powiadomienia SMS", "API operatora")

```

<!-- Jeśli C4Context nie renderuje się poprawnie, użyjcie flowchart z opisanymi węzłami. -->


### Tabela systemów zewnętrznych

| System | Co przekazujemy | Kierunek | Zachowanie przy awarii |
|---|---|---|---|
| Serwer poczty elektronicznej | Adres e-mail klienta, imię klienta (jeśli jest wykorzystywane w treści wiadomości), datę i godzinę wizyty, nazwę usługi, imię pracownika (jeśli jest potrzebne) oraz informację o statusie rezerwacji. | System rezerwacji → serwer poczty elektronicznej (SMTP) | Niedostępność serwera poczty nie blokuje utworzenia rezerwacji. Rezerwacja zostaje zapisana w systemie, a nieudana wiadomość otrzymuje status i trafia do ponownej wysyłki. Administrator widzi informację o błędzie przy rezerwacji. Po przywróceniu dostępności system ponawia próbę wysłania wiadomości. |
| Bramka SMS | Numer telefonu klienta oraz treść wiadomości zawierającą datę i godzinę wizyty, nazwę usługi oraz imię pracownika, jeśli jest potrzebne. | System rezerwacji → bramka SMS (API operatora) | Niedostępność bramki SMS nie blokuje utworzenia rezerwacji. Rezerwacja zostaje zapisana, a nieudana wiadomość zostaje oznaczona do ponownej wysyłki i jest widoczna administratorowi przy rezerwacji. Klient z adresem e-mail może otrzymać powiadomienie drugim kanałem. Klient bez adresu e-mail nie otrzyma powiadomienia, dlatego administrator musi zobaczyć taką rezerwację i zadzwonić do klienta. |



## 5.3. Diagram kontenerów (C4, poziom 2)

```mermaid
flowchart LR
    U((Użytkownik)) -->|HTTPS| FE[Aplikacja SPA<br/>React]
    FE -->|REST/JSON| BE[Backend API<br/>np. Spring Boot / ASP.NET / Django]
    BE -->|SQL| DB[(Baza danych<br/>PostgreSQL)]
    BE -->|SMTP| MAIL[Serwer e-mail]
```

| Kontener | Technologia | Odpowiedzialność |
| -------- | ----------- | ---------------- |
|          |             |                  |

## 5.4. Komponenty (C4, poziom 3) – dla backendu

<!-- Moduły/komponenty i ich zależności. -->

## 5.5. Projekt API

<!-- Lista endpointów (lub odnośnik do pliku OpenAPI w docs/api/openapi.yaml). -->

| Metoda | Ścieżka           | Opis                  | Uprawnienia | UC/US |
| ------ | ----------------- | --------------------- | ----------- | ----- |
| POST   | /api/reservations | Utworzenie rezerwacji | Klient      | UC-01 |

## 5.6. Stos technologiczny (propozycja dla cz. 2)

| Warstwa     | Technologia | Uzasadnienie (ADR) |
| ----------- | ----------- | ------------------ |
| Frontend    |             |                    |
| Backend     |             |                    |
| Baza danych |             |                    |
| Testy       |             |                    |

## 5.7. Decyzje architektoniczne

Lista ADR w katalogu [adr/](adr/):

| ADR                              | Tytuł                       | Status |
| -------------------------------- | --------------------------- | ------ |
| [ADR-0000](adr/0000-wzor-adr.md) | Wzór (nie usuwać, kopiować) | wzór   |
| ADR-0001                         | [pierwsza decyzja zespołu]  |        |
