# Opracowane przez: Uladzislau Trybukhouski, data redakcji: 08.04.2026, wersja 1.0
# Architektura i zasady działania systemu
1. Identyfikacja książek: Każda książka posiada własny, wewnętrzny numer w formacie np. OC_WRO_B_0001.

1. Zasada zapisu: W bazie danych przechowywany jest tylko kod cyfrowy, a parser dodaje nagłówek przy odczycie.

1. Struktura danych: Podział na tabelę opisów (metadane) oraz tabelę instancji (egzemplarze).

1. Kategoryzacja i Tagi: * Tagi może dodawać każdy zalogowany użytkownik.

1. Kontrola duplikacji: Do wprowadzania tagów wykorzystujemy komponent React Select (Async).

1. Działanie: Narzędzie działa w trybie Autocomplete – podczas wpisywania, system przeszukuje bazę i podpowiada istniejące tagi. Jeśli tag istnieje, użytkownik wybiera go z listy; jeśli nie, tworzony jest nowy rekord.

# Następne główne kroki do realizacji
Dokumentacja API (Swagger): * Zaprojektowanie endpointu GET /tags?search=..., który będzie obsługiwał zapytania z React Select.

 Definicja struktury odpowiedzi (np. id, label, value), aby była kompatybilna z frontendem.

 Budowa Frontendu:

Stworzenie dedykowanego komponentu TagInput opartego na React Select.

 Testowanie użyteczności (use cases) – sprawdzenie, czy użytkownicy nie tworzą podobnych tagów przez pomyłki (np. "kryminał" vs "kryminały").Baza Danych:

Rozszerzenie schematu o tabelę Tags oraz tabelę łączącą Book_Tags (relacja wiele-do-wielu).

Implementacja szybkiego wyszukiwania (indeksy tekstowe) dla pola z nazwą taga.
 Zarządzanie projektem: Szczegółowy podział zadań na GitHubie (osobne taski na komponent UI, endpoint API i migrację bazy).