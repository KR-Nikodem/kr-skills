# Dziennik tematów w ClickUp

Dziennik to pamięć wspólna dla wszystkich, którzy piszą posty. Karty klientów w skillu są statyczne (zmieniają się tylko z nową wersją skilla), a dziennik żyje: trafia do niego każdy oddany post i każdy nowo potwierdzony fakt. Bez niego reguła "nie powtarzaj się" zależy od tego, czy ktoś pamięta wkleić ostatnie posty.

## Gdzie

- Dokument ClickUp: **Social - dziennik tematów**
- ID dokumentu: `22tve-3792`
- Adres: https://app.clickup.com/2189166/docs/22tve-3792
- Położenie: przestrzeń Klinika Reklamy, lista Social Media
- Jedna strona na klienta. Nazwa strony = nazwa klienta jak w tabeli niżej.

| Klient | Nazwa strony | ID strony |
|---|---|---|
| Framex | Framex | `22tve-832` |
| Scanbet | Scanbet | `22tve-852` |
| Thomas Beton | Thomas Beton | `22tve-872` |
| Branddex | Branddex | `22tve-892` |
| InA Studio | InA Studio | `22tve-912` |
| Agrofirma Witkowo | Agrofirma Witkowo | `22tve-932` |
| Little Bangkok | Little Bangkok | `22tve-952` |
| Gursped | Gursped | `22tve-972` |
| Skup Aut | Skup Aut | `22tve-992` |
| BP Matuszewscy | BP Matuszewscy | `22tve-1012` |
| JOAN | JOAN | `22tve-1032` |
| Hampol Lift | Hampol Lift | `22tve-1052` |

Jeśli ID strony nie działa (strona usunięta i założona od nowa), wylistuj strony dokumentu i znajdź stronę po nazwie.

## Jak zbudowana jest strona

Strona to dziennik dopisywany na końcu. Każdy wpis to osobny blok zaczynający się od nagłówka z typem i datą. Są trzy typy:

- `### POST` - oddany post,
- `### FAKT` - fakt potwierdzony po ostatniej aktualizacji karty klienta,
- `### RADAR` - zatwierdzona lista profili do obserwacji albo wynik radaru.

Nowe wpisy zawsze dopisuj na końcu strony. Nie nadpisuj strony i nie edytuj cudzych wpisów - narzędzie ClickUp ma tryb dopisywania (append), który zachowuje dotychczasową treść. Jeśli Twoje narzędzie umie tylko zastąpić całą treść strony, nie zapisuj: podaj blok do wklejenia ręcznie.

## Odczyt (krok 2 przebiegu)

1. Pobierz treść strony klienta.
2. Weź 8-10 ostatnich wpisów POST: temat, kąt, pierwsze zdanie, budowę i CTA - z nich sprawdzasz kolizje.
3. Weź wszystkie wpisy FAKT - traktuj je na równi z kartą klienta (status "z karty"). Jeśli wpis FAKT jest sprzeczny z kartą, obowiązuje nowszy, czyli wpis.
4. Wpisy RADAR czytaj tylko w trybie radaru.

Na górze każdej strony jest sekcja "Tematy sprzed dziennika" - lista tematów z okresu, zanim dziennik powstał. Licz je do kolizji tak jak wpisy POST, choć nie mają szczegółów.

## Wpis POST

Dopisuj po potwierdzeniu, że post jest przyjęty. Jeden wpis na post, niezależnie od liczby kanałów. Poniżej przykład formatu (treść wymyślona na potrzeby wzoru).

```
### POST 2026-12-18 - Rolety podtynkowe a nadproże
- publikacja: 2026-12-18
- kanały: FB, IG, GMF
- temat: rolety podtynkowe w nowym domu
- kąt: o roletach trzeba zdecydować przed murowaniem nadproży
- pierwsze zdanie: Rolety podtynkowe planuje się razem z nadprożem, nie po tynkach.
- budowa: mechanizm
- CTA: Zadzwoń, zanim ekipa zacznie nadproża
- link: nie
- autor: Nikodem
- zadanie: Framex - social 3 posty 14-20
```

Pola:
- **data w nagłówku i publikacja** - planowana data publikacji, format RRRR-MM-DD,
- **pierwsze zdanie** - dosłownie, bo po nim wykrywa się powtarzające się otwarcia,
- **budowa** - jedno z: porada, historia, mechanizm, liczba, kulisy, pytania, okolicznościowy, promocja,
- **CTA** - dosłownie ostatnie wezwanie do działania,
- **link** - "tak", jeśli wersja na Facebooka zawiera link zewnętrzny w treści albo ma go dostać w komentarzu; inaczej "nie". Z tego pola liczy się miesięczny limit linków,
- **autor** - osoba, która prowadziła rozmowę,
- **zadanie** - nazwa zadania tygodniowego z listy Social Media, jeśli rozmówca ją poda; inaczej pomiń.

## Wpis FAKT

Dopisuj każdy fakt, który padł w rozmowie ze statusem "od rozmówcy" albo "zweryfikowany", a nie ma go w karcie ani we wcześniejszych wpisach. Także korekty ("tego produktu już nie ma") i decyzje ("nie promujemy serwisu").

```
### FAKT 2026-12-18
- fakt: przy roletach podtynkowych w nowym budynku nadproże cofa się o kilka cm i dokłada styrodur
- źródło: Paweł W., rozmowa 2026-12-18
- dotyczy: rolety
```

Fakt zapisuj tak mocno, jak brzmiał w źródle. Nie zapisuj tu danych poufnych: cen zakupu, marż, sporów, danych osób prywatnych.

## Wpis RADAR

```
### RADAR 2026-12-18 - profile
- profile: [nazwa - adres], [nazwa - adres]
- zatwierdził: Paweł W.
```

Wynik radaru zapisuj skrótem (wzory i propozycje), bez tabeli wszystkich postów.

## Gdy ClickUp jest niedostępny

Nie blokuj pracy. Do odczytu: poproś o wklejenie 8-10 ostatnich postów klienta. Do zapisu: pokaż gotowy blok wpisu w ramce kodu i napisz jednym zdaniem, żeby wkleić go na końcu strony klienta w dokumencie "Social - dziennik tematów".

## Aktualizacja kart klientów

Wpisy FAKT są kolejką do kart. Przy przeglądzie kwartalnym właściciel skilla przenosi je do kart w `references/klienci/`, wydaje nową wersję skilla i dopisuje na stronie klienta linię `--- fakty powyżej przeniesione do karty, wersja skilla X ---`. Wpisy FAKT powyżej tej linii są już w karcie.
