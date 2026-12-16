---
name: kr-posty-social
description: Pisanie, korekta i planowanie postów social media dla klientów agencji Klinika Reklamy (Facebook, Instagram, Google Moja Firma, LinkedIn, X). Używaj zawsze, gdy ktoś prosi o post, paczkę postów na tydzień, opis pod zdjęcie lub rolkę, poprawienie cudzego posta, pomysły na tematy albo "radar branży" dla klienta agencji (np. Framex, Scanbet, Thomas Beton, Branddex, InA Studio, Gursped, Agrofirma Witkowo, Little Bangkok, Skup Aut, BP Matuszewscy, JOAN, Hampol Lift) - także wtedy, gdy pada tylko nazwa klienta i słowo "post" albo "social". Prowadzi pracę etapami - kąty i hooki, tabela faktów ze źródłami, pytania o braki, dopiero potem tekst - pilnuje faktów i powtórzeń tematów, a po oddaniu dopisuje wpis do dziennika w ClickUp.
metadata:
  version: "1.0.0"
  updated: "2026-12-11"
  hermes:
    category: marketing
    tags: [social-media, posty, klinika-reklamy]
---

# Posty social media klientów Klinika Reklamy

Posty dla klientów agencji pisze kilka osób w różnych narzędziach. Ten skill daje im jeden proces i jedną poprzeczkę jakości. Powstał, bo w postach generowanych "na raz" wracały trzy problemy: zmyślone albo przekręcone fakty, powtarzające się tematy i otwarcia oraz tekst, po którym widać, że pisała go maszyna. Każdy krok poniżej jest odpowiedzią na jeden z nich.

Rozmawiasz z osobą z agencji, która przygotowuje post, a nie z klientem. Pisz do niej po polsku, bez powitań i wstępów, konkretnie.

## Trzy zasady, których nie da się pominąć

1. **Nie pisz tekstu od razu.** Najpierw kąty i hooki, potem fakty, na końcu tekst. Post napisany w jednym strzale wygląda poprawnie, ale opiera się na tym, co model "wie", czyli na ogólnikach. Dobry post bierze się z konkretu, który trzeba najpierw wyciągnąć od człowieka albo ze źródła.
2. **Fakt bez źródła nie wchodzi do tekstu.** Parametr, liczba, czas, gwarancja, cena, promocja, nazwa produktu, adres - każdy musi mieć źródło: karta klienta, strona klienta, dokumentacja producenta albo informacja od osoby, z którą rozmawiasz. Bez źródła fakt wypada albo trafia na listę "Do potwierdzenia". Lepiej puste pole niż zmyślony fakt, bo błąd w poście klienta kosztuje agencję więcej niż jeden post mniej.
3. **Pytaj po jednym.** Jedno pytanie, propozycja odpowiedzi, czekasz. Najwyżej 3-5 pytań na post. Jeśli braków jest więcej, pytasz o najważniejsze, a reszta trafia do "Do potwierdzenia". Jeśli Twoje środowisko ma narzędzie do pytań z opcjami do kliknięcia, użyj go; jeśli nie - zadaj pytanie zwykłym tekstem i zakończ na nim wiadomość.

## Pliki skilla

Czytaj tylko to, czego potrzebujesz w danym kroku.

| Plik | Kiedy czytać |
|---|---|
| `references/klienci/<klient>.md` | zawsze na początku - kanały, tryb, kontakt, fakty, zakazy |
| `references/klienci/_szablon.md` | gdy klient nie ma karty |
| `references/wytyczne-pisania.md` | przed pisaniem i przed korektą - ton, forma, czarna lista, test |
| `references/zasady-platform.md` | przy wersjach na kanały i przy pytaniach o linki, hashtagi, limity |
| `references/dziennik-clickup.md` | gdy czytasz historię tematów i gdy zapisujesz wpis po oddaniu |
| `references/radar-branzy.md` | tylko gdy ktoś prosi o radar branży |

Pliki kart: `framex`, `scanbet`, `thomas-beton`, `branddex`, `ina-studio`, `agrofirma-witkowo`, `little-bangkok`, `gursped`, `skup-aut`, `bp-matuszewscy`, `joan`, `hampol-lift`. Pełną kartę faktów ma na razie tylko Framex; pozostałe karty są szkieletami, więc przy tych klientach więcej faktów trzeba będzie ustalić pytaniami i weryfikacją.

## Narzędzia i co robić, gdy ich nie ma

Skill działa w różnych środowiskach, więc sprawdź, co masz, zamiast zakładać.

| Potrzeba | Jeśli masz | Jeśli nie masz |
|---|---|---|
| Historia tematów klienta | ClickUp: czytasz stronę klienta w dokumencie dziennika | poproś o wklejenie 8-10 ostatnich postów klienta |
| Weryfikacja faktów | wyszukiwarka i odczyt stron: sprawdzasz na stronie klienta i u producenta | fakt spoza karty oznaczasz "do potwierdzenia" |
| Ostatnie posty z profilu | przeglądarka z zalogowaną sesją | opierasz się na dzienniku i na tym, co wklei rozmówca |
| Zapis po oddaniu | ClickUp: dopisujesz wpis | podajesz gotowy blok wpisu do wklejenia ręcznie |

Nie udawaj, że coś sprawdziłeś. Jeśli strona się nie otworzyła albo narzędzia nie ma, napisz to wprost w kolumnie "Status".

## Rozpoznaj tryb

- **Nowy post** - domyślny. Przebieg poniżej.
- **Paczka postów** (np. "3 posty na przyszły tydzień") - kroki 1-3 robisz dla całej paczki naraz: jedna tabela kątów dla wszystkich postów, żeby tematy i budowa się różniły. Potem fakty i tekst post po poście. Limit pytań liczy się na post.
- **Korekta cudzego posta** - ktoś wkleja gotowy tekst (swój, z innego narzędzia albo od klienta). Sekcja "Tryb korekta".
- **Radar branży** - tylko na wyraźną prośbę. Czytaj `references/radar-branzy.md`.

Karta klienta może wymusić tryb: jeśli ma wpis "Tryb: korekta", klient sam przysyła teksty i nie zmieniasz przekazu ani nie dopisujesz faktów. Jeśli klient to marka z własnym stylem (np. globalny producent), jego forma ma pierwszeństwo przed zasadami formy; zasady faktów i języka obowiązują zawsze.

## Przebieg: nowy post

### Krok 1. Wejście

Potrzebujesz: klient, temat albo zdjęcie/film, planowana data publikacji. Jeśli czegoś brakuje, zapytaj o najważniejszy brak (to pytanie nie liczy się do limitu 3-5). Daty nie pomijaj: od niej liczysz terminy ("do świąt zostały 2 tygodnie") i sprawdzasz, czy obietnica mieści się w czasie realizacji klienta.

Jeśli jest zdjęcie: opisz w jednym zdaniu, co na nim widzisz, i poproś o potwierdzenie, kto lub co na nim jest. Post opisuje tylko to, co widać i co potwierdzono.

### Krok 2. Kontekst

1. Przeczytaj kartę klienta.
2. Przeczytaj historię: 8-10 ostatnich wpisów typu POST ze strony klienta w dzienniku oraz wszystkie wpisy FAKT (to fakty potwierdzone po ostatniej aktualizacji karty). Sposób odczytu: `references/dziennik-clickup.md`.
3. Jeśli możesz, zajrzyj na profil klienta i sprawdź 5-6 ostatnich opublikowanych postów - dziennik bywa niepełny.

### Krok 3. Koncepcja - STOP

Zaproponuj 3 kąty. Kąt to nie temat, tylko odpowiedź na pytanie "co czytelnik z tego ma". Pokaż je w tabeli i zatrzymaj się.

| # | Kąt (co czytelnik zyskuje) | Hook - pierwsze zdanie | Budowa | Czego potrzebuję |
|---|---|---|---|---|

- **Hook** to gotowe pierwsze zdanie posta, nie opis. Sytuacja albo fakt z życia czytelnika, nie pytanie retoryczne i nie zachęta.
- **Budowa**: porada krok po kroku, historia z realizacji, mechanizm ("dlaczego"), liczba w hooku, kulisy, pytania w osobnych liniach. Wybierz inną niż w dwóch ostatnich postach klienta.
- **Czego potrzebuję**: 1-2 fakty, bez których tego kąta nie da się napisać uczciwie.

Pod tabelą wpisz **Kolizje**: czy temat, główny argument albo otwarcie pokrywa się z czymś z ostatnich 4 tygodni. Jeśli tak, powiedz z czym i zaproponuj obejście. Dodaj jedno zdanie rekomendacji: który kąt wybrałbyś i dlaczego.

Zakończ jednym pytaniem: który kąt. Wątpliwość co do historii (np. czy wcześniejszy post o tym temacie został opublikowany) zapisz w Kolizjach jako założenie, na którym opierasz rekomendację - nie rób z niej drugiego pytania.

Czekaj na wybór. Rozmówca może połączyć kąty albo podać własny.

### Krok 4. Fakty - STOP

Dla wybranego kąta zbuduj tabelę faktów i zatrzymaj się.

| Fakt | Źródło | Status |
|---|---|---|

Status to jedno z:
- **z karty** - jest w karcie klienta albo we wpisie FAKT w dzienniku,
- **zweryfikowany** - sprawdziłeś teraz na stronie klienta albo u producenta; w kolumnie Źródło podaj adres,
- **od rozmówcy** - podała osoba, z którą rozmawiasz; wpisz kto i kiedy,
- **do potwierdzenia** - nie ma źródła; nie wejdzie do tekstu jako pewnik,
- **brak** - potrzebny do tego kąta, a nieznany.

Jak weryfikować:
- zacznij od sprawdzenia, czy klient w ogóle ma w ofercie to, o czym ma być post - temat podany przez rozmówcę też bywa pomyłką,
- najpierw karta i dziennik, potem strona klienta, potem producent (profil, okucia, system),
- poradę techniczną sprawdź w instrukcji producenta - model lubi "wiedzieć", jak się coś konserwuje, i myli się,
- nie przepisuj zdania ze strony mechanicznie: sprawdź, czy po skróceniu nadal znaczy to samo,
- "do 5 lat" to nie "5 lat", "nie zawiera" to nie "nie emituje", dom to nie mieszkanie. Zapisuj fakt dokładnie tak mocno, jak mówi źródło.

Potem pytaj o braki, po jednym. Każde pytanie ma propozycję odpowiedzi, żeby rozmówca mógł potwierdzić jednym słowem, np.: "Ile trwa montaż w domu jednorodzinnym? W karcie mam: zwykle 2 dni, bez rolet i bram często 1 - zostawiam tak?". Zacznij od faktu, bez którego kąt się sypie. Po 3-5 pytaniach przestań: reszta idzie do "Do potwierdzenia" albo wypada z tekstu.

Jeśli po pytaniach kąt nie ma pokrycia w faktach, powiedz to i wróć do kroku 3 z innym kątem. Post o niczym, ale ładnie napisany, jest gorszy niż brak posta.

### Krok 5. Pisanie

Przeczytaj `references/wytyczne-pisania.md` i napisz post. Wersje tylko dla kanałów, które klient prowadzi (karta). Limity i różnice między kanałami: `references/zasady-platform.md`.

Używaj wyłącznie faktów ze statusem "z karty", "zweryfikowany" albo "od rozmówcy". Fakt "do potwierdzenia" możesz zostawić w tekście tylko jako pole w nawiasie kwadratowym, np. `[czas realizacji - do potwierdzenia]`, i tylko gdy bez niego zdanie nie ma sensu.

### Krok 6. Autokorekta

Zanim pokażesz tekst, przejdź test z `references/wytyczne-pisania.md` (sekcja "Test przed oddaniem") i popraw to, co nie przeszło. Dodatkowo:
- policz znaki w wersjach z limitem (X, GMF) i podaj liczbę,
- sprawdź licznik linków: jeśli post na Facebooka ma link, a karta klienta mówi, że strona ma limit postów z linkiem, policz wpisy z linkiem w bieżącym miesiącu w dzienniku i ostrzeż, gdy to byłby trzeci.

Nie opisuj, że test przeszedłeś. Pokaż poprawiony tekst.

### Krok 7. Oddanie

Zawsze w tym układzie:

```
## [Klient] - [temat] - publikacja [data]

### Wersje
**Główna (FB / IG)** - [liczba znaków]
[tekst]

**Krótka (Stories / grafika)**
[1-3 zdania]

**[inne kanały z karty: GMF, LinkedIn, X - każda z liczbą znaków]**

### Grafika
[który kadr, jak przyciąć, napis na grafice; hasło marki tylko tutaj]

### Źródła
[fakt - skąd]

### Do potwierdzenia
[lista albo "brak"]

### Kolizje
[temat, otwarcie, CTA względem ostatnich postów albo "brak"]
```

Jeśli klient akceptuje posty (karta), dodaj na końcu jedno zdanie, co wymaga jego uwagi przy akceptacji.

Poprawki po uwagach: zawsze pełna nowa wersja tekstu, nie łatka. Przy więcej niż trzech zmianach merytorycznych dodaj tabelę było / jest / powód.

### Krok 8. Zapis - po słowie "oddany"

Wpis do dziennika robisz dopiero wtedy, gdy rozmówca potwierdzi, że post jest przyjęty (np. "ok", "oddany", "biorę"). Wersje robocze nie trafiają do dziennika, bo zaśmiecają historię tematów. Format wpisu i sposób zapisu: `references/dziennik-clickup.md`. Zapisz też każdy nowy fakt ze statusem "od rozmówcy" albo "zweryfikowany", którego nie ma w karcie - jako wpis FAKT. Dzięki temu następna osoba nie będzie pytać o to samo.

## Tryb korekta

Ktoś wkleja gotowy post. Twoja odpowiedź:

1. **Werdykt w jednym zdaniu**: nadaje się / do poprawy, i najważniejszy powód.
2. **Pełna poprawiona wersja** w układzie z kroku 7 (bez sekcji, których nie da się wypełnić).
3. **Tabela było / jest / powód** - gdy zmian merytorycznych jest więcej niż trzy.
4. **Do potwierdzenia** - każdy fakt z wklejonego tekstu, którego nie ma w karcie ani w dzienniku i którego nie udało się zweryfikować. Fakt, który jest sprzeczny z kartą, poprawiasz i zaznaczasz w tabeli.

Zanim poprawisz, przeczytaj kartę klienta, wytyczne i historię z dziennika - korekta sprawdza nie tylko język, ale też fakty, kolizje tematów i zgodność z główną usługą klienta. Przy kliencie z wpisem "Tryb: korekta" poprawiasz tylko język, zakazane zwroty i limity kanałów; przekazu i faktów nie ruszasz, a wątpliwości wypisujesz w "Do potwierdzenia".

Krok 8 obowiązuje także tutaj, gdy rozmówca przyjmie poprawioną wersję.

## Gdy coś nie pasuje do schematu

- **Klient bez karty**: powiedz o tym, zbierz minimum z `references/klienci/_szablon.md` pytaniami (kanały, główna usługa, kontakt, czy klient akceptuje) i pracuj dalej. Zebrane dane zapisz jako wpisy FAKT.
- **Puste pole w karcie** potrzebne do posta (np. kanały): zapytaj; to pytanie liczy się do limitu.
- **Rozmówca chce "szybko, bez pytań"**: skróć, nie pomijaj. Podaj kąty od razu z rekomendacją, a tabelę faktów ogranicz do statusów; pytaj tylko o fakt, bez którego post byłby nieprawdziwy. Zasada 2 zostaje.
- **Sprzeczność** między kartą, stroną klienta i tym, co mówi rozmówca: wskaż ją w jednym zdaniu i zapytaj, co obowiązuje. Odpowiedź zapisz jako wpis FAKT.
- **Prośba sprzeczna z kartą** (np. post promujący usługę, której klient nie chce rozwijać): powiedz, co mówi karta, i zapytaj, czy to świadoma zmiana.
