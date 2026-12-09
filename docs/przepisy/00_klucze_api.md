# Przepis 0. Klucze API i sekrety w Codespaces

**Kiedy:** projekt korzysta z API, które wymaga klucza: YouTube Data API (komentarze) albo model językowy (kodowanie tekstów).
**Wynik:** klucz zapisany jako **sekret** repozytorium; kod w codespace czyta go przez `os.environ`, a klucz nigdy nie trafia do plików.
**Czas:** ok. 10 minut na klucz YouTube (raz na zespół), 2 minuty na każdy sekret.

> [!IMPORTANT]
> **Klucz to hasło.** Wklejacie go tylko w jedno miejsce: do sekretu na GitHubie. Nigdy do notatnika, Czatu Copilota, Issue, README ani maila.

| Sekret | Do czego | Skąd wziąć klucz |
|---|---|---|
| `YOUTUBE_API_KEY` | komentarze z YouTube ([przepis 2](02_youtube.md)) | sami zakładacie w Google Cloud: **część A** |
| `OPENAI_API_KEY` | kodowanie tekstów modelem językowym | od prowadzącego (prywatną wiadomością) albo własny |

Każdy sekret dodajecie tak samo: **część B**.

## Część A. Klucz API w Google Cloud (raz na zespół)

Klucz zakłada jedna osoba z zespołu, na swoim koncie Google.

**Krok 1.** Wejdźcie na [console.cloud.google.com](https://console.cloud.google.com) i zalogujcie się kontem Google. Przy pierwszym wejściu Google może poprosić o wybór kraju i akceptację warunków usługi. Karta płatnicza nie jest potrzebna.

**Krok 2.** U góry kliknijcie listę projektów (1), a w oknie **Wybierz projekt** przycisk **Nowy projekt** (2).

![Konsola Google Cloud: lista projektów i przycisk Nowy projekt](img/p2-1-nowy-projekt.jpg)

**Krok 3.** Wpiszcie nazwę projektu, np. `nh-komentarze` (1), i kliknijcie **Utwórz** (2). Pole **Zasób nadrzędny** zostawcie bez zmian (*Brak organizacji*).

![Formularz nowego projektu: nazwa nh-komentarze i przycisk Utwórz](img/p2-2-nazwa-projektu.jpg)

**Krok 4.** Po kilku sekundach w prawym górnym rogu pojawi się powiadomienie. Kliknijcie **Wybierz projekt** (3). Teraz pracujecie w nowym projekcie.

![Powiadomienie o utworzeniu projektu z przyciskiem Wybierz projekt](img/p2-3-wybierz-projekt.jpg)

**Krok 5.** Otwórzcie menu **☰ → Interfejsy API i usługi → Biblioteka**. Sprawdźcie u góry, czy wybrany jest nowy projekt. W polu wyszukiwania wpiszcie `YouTube Data API v3` i naciśnijcie Enter (1), a potem kliknijcie kafelek **YouTube Data API v3**.

![Biblioteka API: wybrany projekt nh-komentarze i wyszukiwanie YouTube Data API v3](img/p2-4-biblioteka-api.jpg)

**Krok 6.** Kliknijcie **Włącz** (2).

![Strona YouTube Data API v3 z przyciskiem Włącz](img/p2-5-wlacz-api.jpg)

**Krok 7.** Na stronie interfejsu przy **Stan** widać **Włączono**. Po lewej kliknijcie **Dane logowania** (3).

![Szczegóły YouTube Data API v3: stan Włączono i pozycja Dane logowania w menu](img/p2-6-api-wlaczone.jpg)

**Krok 8.** Kliknijcie **+ Utwórz dane logowania** (4) → **Klucz interfejsu API** (5). Żółtą ramkę o ekranie zgody OAuth pomińcie: dotyczy aplikacji, w których logują się użytkownicy.

![Menu Utwórz dane logowania z pozycją Klucz interfejsu API](img/p2-7-utworz-klucz.jpg)

**Krok 9.** Po prawej otworzy się panel. Wpiszcie nazwę klucza, np. `youtube-komentarze` (6). W polu **Wybierz ograniczenia interfejsu API** wpiszcie w filtrze `YouTube`, zaznaczcie **YouTube Data API v3** (7) i kliknijcie **OK** (8). Wtedy klucz działa tylko dla YouTube i nie da się nim użyć innych usług Google.

![Panel tworzenia klucza: nazwa, ograniczenie do YouTube Data API v3 i OK](img/p2-8-ograniczenie-klucza.jpg)

**Krok 10.** Przewińcie panel w dół. Sprawdźcie, że w **Wybrane interfejsy API** jest YouTube Data API v3, a w **Ograniczenia aplikacji** zostało **Brak**. Kliknijcie **Utwórz** (9).

![Dół panelu: wybrane API, ograniczenia aplikacji Brak i przycisk Utwórz](img/p2-9-utworz.jpg)

**Krok 11.** Google pokaże gotowy klucz. Kliknijcie ikonę kopiowania (10). Na zrzucie klucz jest zamazany, u was będzie widoczny.

![Okno Utworzono klucz interfejsu API z ikoną kopiowania](img/p2-10-kopiuj-klucz.jpg)

> [!WARNING]
> **Klucz wklejacie tylko w jedno miejsce: do sekretu na GitHubie (część B poniżej).** Nie do notatnika, czatu, Issue ani maila. Kto ma klucz, może zużyć wasz limit. Jeśli klucz wycieknie, usuńcie go w Google Cloud (**Dane logowania** → kosz przy kluczu) i utwórzcie nowy. Klucz zawsze możecie podejrzeć później: **Dane logowania → Pokaż klucz**. Jeśli Google prosi o kartę płatniczą, przerwijcie i zapytajcie prowadzącego.

## Część B. Sekret w Codespaces (raz na zespół)

**Sekret** to zaszyfrowana wartość zapisana na GitHubie. Codespace dostaje ją jako zmienną środowiskową, więc kod czyta klucz przez `os.environ`, a klucz nigdy nie trafia do plików repozytorium. Sekret dodaje właściciel repozytorium (zwykle osoba A). Działa w codespace obu osób.

**Krok 12.** W repozytorium zespołu otwórzcie **Settings** → po lewej **Secrets and variables** (1) → **Codespaces** (2) i kliknijcie **New repository secret** (3).

![Ustawienia repozytorium: Secrets and variables, Codespaces i New repository secret](img/p2-11-sekrety-codespaces.jpg)

**Krok 13.** W polu **Name** wpiszcie dokładnie `YOUTUBE_API_KEY` (4). W polu **Secret** wklejcie klucz z Google Cloud (5) i kliknijcie **Add secret** (6).

![Formularz New secret: nazwa YOUTUBE_API_KEY, pole na klucz i Add secret](img/p2-12-nowy-sekret.jpg)

**Krok 14.** Sekret jest na liście (7). Jego wartości nie zobaczycie już na GitHubie: można ją tylko zastąpić nową.

![Lista sekretów Codespaces z YOUTUBE_API_KEY](img/p2-13-sekret-zapisany.jpg)

**Krok 15.** Codespace widzi nowy sekret dopiero po ponownym uruchomieniu. Jeśli był włączony: zróbcie **Commit** i **Sync**, zatrzymajcie go (**⋯ → Stop codespace**, [ćwiczenie 3](../podrecznik/03_codespaces.md)) i otwórzcie ponownie.

## Część C. Ten sam klucz w kilku repozytoriach (dla chętnych)

Sekret repozytorium działa tylko w jednym repozytorium. Jeśli macie kilka projektów, możecie zapisać klucz raz, jako **sekret konta**: [github.com/settings/codespaces](https://github.com/settings/codespaces) → **Codespaces secrets** → **New secret** → nazwa i klucz jak w kroku 13 → w **Repository access** wybierzcie repozytoria, które mają go widzieć → **Add secret**. Codespace trzeba potem uruchomić ponownie (krok 15).

## Co jeśli…

- **`❌ Brak sekretu` mimo dodania:** codespace nie był uruchomiony ponownie (krok 15) albo nazwa sekretu ma literówkę. Nazwa musi być dokładnie taka, jak w tabeli na górze.
- **Klucz wyciekł** (trafił do notatnika, Czatu, commita): usuńcie go w Google Cloud (**Dane logowania** → kosz przy kluczu), utwórzcie nowy i podmieńcie sekret (**Settings → Secrets and variables → Codespaces** → ołówek przy sekrecie). Sam commit z kluczem nie wystarczy usunąć: stary klucz trzeba unieważnić.
- **Google prosi o kartę płatniczą:** przerwijcie i zapytajcie prowadzącego.

[← Przepisy](README.md) · [Przepis 2: komentarze z YouTube →](02_youtube.md)
