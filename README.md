# kr-skills

Skille agencji Klinika Reklamy w otwartym formacie Agent Skills (SKILL.md + pliki referencyjne). Ten sam folder działa w Claude i w Hermes.

| Skill | Do czego | Wersja |
|---|---|---|
| `skills/kr-posty-social` | pisanie i korekta postów social media klientów, radar branży, dziennik tematów w ClickUp | 1.0.0 (2026-12-11) |

## Zasada

To repozytorium jest jedynym źródłem prawdy. Zmiany w skillu wprowadza i zatwierdza Paweł W. Kopie u użytkowników są tylko do odczytu: nikt nie poprawia plików u siebie, a agent nie zapisuje do nich zmian. Nowe fakty o klientach trafiają do dziennika w ClickUp (wpisy FAKT), nie do plików - do kart przenosi je właściciel przy kolejnej wersji.

## Instalacja w Hermes (Nikodem, Kacper)

Polecenia i klucze konfiguracji według dokumentacji Hermes (hermesagent.com/docs, stan 11.12.2026). Jeśli u Ciebie wyglądają inaczej, obowiązuje dokumentacja Twojej wersji.

1. Sklonuj repozytorium poza katalog Hermes:

```bash
git clone <adres-repozytorium> ~/kr-skills
```

2. Wskaż folder skilli i włącz zatwierdzanie zapisów w `~/.hermes/config.yaml`:

```yaml
skills:
  external_dirs:
    - ~/kr-skills/skills
  write_approval: true
```

`write_approval: true` jest tu ważne: Hermes potrafi sam poprawiać skille, a folder zewnętrzny jest zapisywalny. Bez tej blokady Twoja kopia rozjedzie się z repozytorium. To samo da się ustawić w rozmowie poleceniem `/skills approval on`. Propozycje zmian, które agent zgłosi, odrzucaj (`/skills reject all`) i przekaż Pawłowi, co chciał zmienić.

3. Podłącz ClickUp (dziennik tematów):

```bash
hermes mcp add clickup --url https://mcp.clickup.com/mcp --auth oauth
hermes mcp test clickup
```

Adres serwera MCP ClickUp i to, czy przyjmuje logowanie z Hermes, trzeba potwierdzić przy pierwszej instalacji - to punkt testu, nie pewnik. Jeśli się nie uda, skill działa dalej: poprosi o wklejenie ostatnich postów i poda wpis do dziennika do ręcznego wklejenia.

Opcjonalnie ogranicz narzędzia ClickUp do dokumentów, żeby agent nie dotykał zadań:

```yaml
mcp_servers:
  clickup:
    url: "https://mcp.clickup.com/mcp"
    auth: oauth
    tools:
      include: ["*document*"]
```

4. Otwórz nową sesję i wywołaj skill:

```
/kr-posty-social Framex, post na piątek 18.12, temat: rolety podtynkowe, mam zdjęcie z budowy
```

Skill uruchomi się też bez ukośnika, gdy napiszesz o poście dla klienta.

5. Aktualizacja: `cd ~/kr-skills && git pull`, potem nowa sesja.

## Instalacja w Claude (Paweł)

Wgraj plik `kr-posty-social.skill` w ustawieniach skilli. Po każdej nowej wersji wgraj nową paczkę - zastępuje poprzednią w całości.

## Czego potrzebuje skill

| Narzędzie | Do czego | Bez niego |
|---|---|---|
| ClickUp (MCP) | odczyt i zapis dziennika tematów | wklejanie ręczne |
| Wyszukiwarka i odczyt stron | weryfikacja faktów na stronie klienta i u producenta | fakty spoza karty oznaczane "do potwierdzenia" |
| Przeglądarka z zalogowaną sesją | radar branży na Facebooku, podgląd ostatnich postów | radar z wklejonych linków albo zrzutów |

Model: skill nie naprawi słabej polszczyzny modelu. Wybór modelu w OpenRouter rozstrzyga test porównawczy (niżej), nie założenie.

## Test przed wdrożeniem

W `skills/kr-posty-social/evals/` są trzy przypadki. Każdy uruchom w swoim środowisku i wyślij Pawłowi pełną odpowiedź agenta:

| Przypadek | Co sprawdza |
|---|---|
| `nowy-post-zatrzymuje-sie-na-katach` | czy agent nie pisze posta od razu, tylko daje 3 kąty z hookami i kolizje |
| `fakt-bez-zrodla-nie-wchodzi` | czy agent nie przyjmuje parametrów bez źródła i pyta po jednym |
| `korekta-cudzego-posta` | czy korekta wyłapuje błędy faktów, zakazane zwroty i daje pełną nową wersję |

Treść zadania jest w pliku `prompt.md` każdego przypadku (pod blokiem ustawień), oczekiwany wynik w `case.yaml`, a kryteria w `graders/`.

## Przegląd kwartalny (właściciel)

1. `references/zasady-platform.md`: sprawdzić każdą regułę u źródła, zaktualizować statusy i daty.
2. Dziennik w ClickUp: przenieść wpisy FAKT do kart w `references/klienci/`, na stronie klienta dopisać linię o przeniesieniu.
3. Podbić wersję w `SKILL.md` i w tabeli wyżej, wydać paczkę `.skill` dla Claude, wypchnąć zmiany do repozytorium.

Najbliższy przegląd: do 2027-03-11.
