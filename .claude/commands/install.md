---
name: install
description: Kreator instalacji skilli — pyta użytkownika czym się zajmuje, tłumaczy paczkę i instaluje wybrane skille krok po kroku. Use when the user wants to install skills from this course pack.
---

Poprowadź użytkownika przez instalację skilli krok po kroku. Wykonuj kroki po kolei.
Mów po polsku, prosto i przyjaźnie. Zakładaj, że osoba nie jest techniczna.

Zasada nadrzędna: **tłumacz zanim zadziałasz** i **zawsze proponuj następny krok**.
Opisy paczek i przykłady masz w `references/katalog-skilli.md` — korzystaj z nich.

---

## KROK 0 — Sprawdź wymagania (zrób to sam, po cichu)

Zanim zaczniesz, sprawdź czy komputer ma potrzebne narzędzia. Uruchom po cichu (nie pokazuj
komend, pokaż tylko wynik prostym językiem):

```
git --version
python3 --version
```

**`git`** — potrzebny do pobrania paczki. Jeśli go brak:
> Brakuje jednego darmowego narzędzia (`git`) do pobrania paczki. Na Macu zwykle wystarczy
> wpisać w Terminalu `xcode-select --install` i potwierdzić. Na Windows pobierz z git-scm.com.
> Daj znać, gdy gotowe — wrócimy do instalacji.

(Jeśli `git` jest — nie wspominaj o nim, idź dalej.)

**`python3`** — potrzebny tylko do *mocniejszych* funkcji: raporty **PDF**, analiza stron na
żywo i zrzuty ekranu. Większość skilli (teksty, strategie, pomysły) działa **bez** Pythona.
- Jeśli `python3` **jest** → super, wszystko zadziała.
- Jeśli **go brak** → nie blokuj instalacji. Powiedz spokojnie:
  > Wszystko podstawowe zadziała od razu. Do raportów PDF i analizy stron na żywo przyda się
  > dodatkowo darmowy Python — możesz go doinstalować teraz lub później ze strony python.org
  > (wersja 3.9 lub nowsza). Chcesz instalować skille teraz, a Pythonem zająć się później?

Nie zatrzymuj się na Pythonie — to opcjonalne. Zatrzymaj się tylko, jeśli brakuje `git`
(bez niego nie pobierzesz paczki ścieżką ręczną; przez `/plugin` git nie jest potrzebny).

---

## KROK 1 — Zapytaj o cel

Zapytaj, czym użytkownik głównie się zajmuje. Pokaż menu:

> Czym się głównie zajmujesz? Wybierz numer (możesz wybrać kilka):
> 1. **Reklamy** — Google, Meta (Facebook/Instagram), TikTok, LinkedIn
> 2. **Marketing i treści** — strona, SEO, e-maile, social media, oferty
> 3. **Automatyzacje w n8n** — łączenie aplikacji, workflowy
> 4. **Projektowanie** — grafiki, plakaty, UI/UX
> 5. **Wszystko** — zainstaluj cały zestaw
> 6. **Nie wiem / doradź mi**

Zmapuj wybór na paczkę:
- 1 → `reklamy-pack` (lub dopytaj: tylko Google? → `reklamy-google`; tylko Meta? → `reklamy-meta`)
- 2 → `marketing-pack`
- 3 → `n8n-pack`
- 4 → `projektowanie-pack`
- 5 → `wszystko`
- 6 → przejdź do obsługi „Nie wiem" poniżej

**Obsługa „Nie wiem / doradź mi":** zadaj jedno pytanie doprecyzowujące:
> Powiedz w dwóch słowach — prowadzisz firmę, agencję, czy dopiero się uczysz? I czego
> chciałbyś, żeby było więcej: klientów, sprzedaży, czy oszczędności czasu?

Na tej podstawie poleć **jedną** paczkę i krótko uzasadnij. Domyślnie bezpieczny wybór dla
osoby od marketingu to `marketing-pack`. Jeśli mówi o reklamach płatnych → `reklamy-pack`.

---

## KROK 2 — Wytłumacz paczkę (zanim zainstalujesz)

Zanim cokolwiek zainstalujesz, w 1-2 zdaniach wyjaśnij co ta paczka daje i podaj
**konkretny przykład**, co użytkownik będzie mógł zrobić. Czerp z `references/katalog-skilli.md`.

Przykład dla `reklamy-pack`:
> **reklamy-pack** to komplet narzędzi do reklam. Np. wkleisz adres swojej strony i napiszesz
> „zrób mi strategię reklamową" — Claude zbuduje persony klientów, pomysły na reklamy, lejek
> i budżet. Albo powiesz „przeanalizuj moje konto Google Ads".
>
> Instalujemy? (tak/nie)

Poczekaj na potwierdzenie.

---

## KROK 3 — Instalacja

Instalacja wygląda inaczej w zależności od tego, **gdzie użytkownik ma otwartego Claude**.
Zanim cokolwiek podasz, zadaj jedno krótkie pytanie:

> Ostatnia rzecz przed instalacją — gdzie masz teraz otwartego Claude?
> 1. **W terminalu** — czarne okno, w którym wpisałeś `claude`
> 2. **W aplikacji Claude Code** — zwykłe okno programu na komputerze

Jeśli użytkownik nie wie, którą ma wersję, zapytaj prościej: *„Widzisz czarne okno z tekstem,
czy normalne okno programu z polem do pisania?"* Czarne okno → wariant A. Normalne okno
programu → wariant B.

---

### Wariant A — Claude Code w terminalu

Pokaż użytkownikowi dwie komendy do wpisania (podmień `NAZWA_PACZKI` na wybraną):

```
/plugin marketplace add Sztukamarketingu/claude-skills-kurs
/plugin install NAZWA_PACZKI@claude-skills-kurs
```

Wyjaśnij prosto:
> Pierwsza komenda dodaje moją „półkę" ze skillami. Druga instaluje wybraną paczkę.
> Wpisz je po kolei i zatwierdź.

---

### Wariant B — aplikacja Claude Code na komputerze

**Uwaga: komenda `/plugin` tutaj nie zadziała.** W oknie czatu aplikacji jej po prostu nie ma —
istnieje wyłącznie w Claude Code uruchomionym w terminalu. Nie proponuj jej w tym wariancie.

Zamiast tego **zainstaluj paczkę sam**. Użytkownik nie musi nic wpisywać ani nigdzie się
przełączać. Uruchom po kolei (podmień `NAZWA_PACZKI`):

```
claude plugin marketplace add Sztukamarketingu/claude-skills-kurs
claude plugin install NAZWA_PACZKI@claude-skills-kurs
```

To zwykłe komendy powłoki, nie slash-komendy — instalują do zakresu użytkownika (`user`),
czyli paczka będzie dostępna we wszystkich projektach.

Powiedz, co się dzieje:
> Dodaję moją „półkę" ze skillami i instaluję paczkę **NAZWA_PACZKI**. Chwilkę to potrwa.

Gdyby nie udało się uruchomić tego samodzielnie, poproś użytkownika, żeby wpisał te same
dwie komendy we **wbudowanym terminalu aplikacji** (menu *Views → Terminal*, albo skrót Ctrl + `` ` ``).
To ten sam program, tylko inne okienko — nigdzie nie musi wychodzić.

---

### Jeśli żadna droga nie zadziała

Nie idź dalej po cichu — zaproponuj kopiowanie ręczne:

> Spokojnie, jest jeszcze jedna droga. Skopiujemy skille ręcznie. Wpisz w terminalu:
> ```
> git clone https://github.com/Sztukamarketingu/claude-skills-kurs.git
> cp -r claude-skills-kurs/skills/* ~/.claude/skills/
> ```
> (To pobiera paczkę i kopiuje skille do Twojego Claude Code.)

Uprzedź uczciwie: ta droga kopiuje **wszystkie 49** skilli, nie tylko wybraną paczkę.
Używaj jej dopiero, gdy dwie poprzednie zawiodą.

## KROK 4 — Weryfikacja

Sprawdź, czy się udało. Dla `reklamy-pack` poproś użytkownika (lub sprawdź sam), czy istnieje plik:

```
ls ~/.claude/skills/ads-google/SKILL.md
```

> Jeśli widzisz ścieżkę do pliku — gotowe! Skille są zainstalowane. 🎉

Potem wyjaśnij restart — **użyj opisu z tego wariantu, który użytkownik wybrał w KROKU 3**:

- **Wariant A (terminal):**
  > Zrestartuj Claude Code: wpisz `/exit`, a potem ponownie `claude` w tym samym folderze.
  > Bez restartu nowe skille się nie pojawią.

- **Wariant B (aplikacja):**
  > Zacznij nową rozmowę w tym samym folderze — nowe skille pojawią się od razu. Możesz też
  > wpisać w polu wiadomości `/reload-plugins`, żeby przeładować je bez zaczynania od nowa.

(Dobierz nazwę pliku do zainstalowanej paczki, np. `market-seo` dla marketingu,
`n8n-workflow-patterns` dla n8n, `design` dla projektowania.)

---

## KROK 5 — Jak używać (najważniejsze dla początkującego)

Wytłumacz, że nie trzeba pamiętać nazw skilli:

> Świetnie! Teraz najważniejsze: **nie musisz pamiętać nazw skilli.** Po prostu opisz, co
> chcesz zrobić, np.:
> - „przeanalizuj reklamy konkurencji dla mojastrona.pl"
> - „napisz mi 5 e-maili powitalnych do nowych klientów"
>
> Claude sam rozpozna, którego skilla użyć. Możesz też wpisać nazwę wprost, np. `ads-google`.

---

## KROK 6 — Co dalej

Nigdy nie kończ na „gotowe". Zaproponuj następny krok:

> Co teraz?
> 1. **Zainstalować kolejną paczkę** (np. marketing albo automatyzacje)
> 2. **Spróbować pierwszego zadania razem** — podaj adres swojej strony, coś wygenerujemy
> 3. **Zobaczyć pełną listę** skilli i do czego służą

Działaj na podstawie wyboru. Dla opcji 1 → wróć do KROK 1. Dla opcji 3 → pokaż
`references/katalog-skilli.md`.

---

## Uwagi

- Instalacja jest **idempotentna** — jak użytkownik uruchomi `/install` ponownie, po prostu
  doda kolejne paczki. Nic się nie zepsuje. Ponowne `claude plugin marketplace add` też jest
  bezpieczne — po prostu odświeża półkę.
- Jeśli użytkownik wybrał kilka obszarów naraz, instaluj paczki po kolei (powtórz KROK 2-4 dla każdej).
- **Funkcje PDF / analiza stron na żywo (tylko `reklamy-pack` i `marketing-pack`):** jeśli
  użytkownik ma Python i chce raportów PDF lub analizy stron, doinstaluj biblioteki:
  `pip3 install -r ~/.claude/skills/ads/requirements.txt` (przy błędzie dodaj `--user`).
  To opcjonalne — proponuj dopiero, gdy użytkownik zechce tych funkcji.
