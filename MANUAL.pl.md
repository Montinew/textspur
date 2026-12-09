# Textspur — podręcznik użytkownika

[Deutsch](HANDBUCH.md) · [English](MANUAL.en.md) · [Español](MANUAL.es.md) · **Polski**

Textspur zamienia nagrania w czytelny tekst. Wszystko działa na własnym
komputerze, bez chmury i bez zakładania konta.

Ten podręcznik opisuje wersję 1.5.0 dla systemów Windows i macOS.

---

## Spis treści

1. [Co robi Textspur](#1-co-robi-textspur)
2. [Instalacja](#2-instalacja)
3. [Pierwsza transkrypcja](#3-pierwsza-transkrypcja)
4. [Sposób pracy](#4-sposób-pracy)
5. [Karty po kolei](#5-karty-po-kolei)
6. [Ustawienia](#6-ustawienia)
7. [Co powstaje w wyniku](#7-co-powstaje-w-wyniku)
8. [Rozpoznawanie i nazywanie mówców](#8-rozpoznawanie-i-nazywanie-mówców)
9. [Lepsze rozpoznawanie: słownik](#9-lepsze-rozpoznawanie-słownik)
10. [Zawartość ekranu z wideo](#10-zawartość-ekranu-z-wideo)
11. [Tłumaczenie](#11-tłumaczenie)
12. [Gdzie Textspur przechowuje dane](#12-gdzie-textspur-przechowuje-dane)
13. [Gdy coś nie działa](#13-gdy-coś-nie-działa)

---

## 1. Co robi Textspur

Textspur przyjmuje pliki audio i wideo i tworzy z nich transkrypcję. Mowę
rozpoznaje [WhisperX](https://github.com/m-bain/whisperX), który działa lokalnie
na procesorze. Żadne dane nie trafiają do sieci.

Wynik to coś więcej niż sam tekst:

- **Kto i kiedy mówił.** Na życzenie Textspur rozdziela mówców i pozwala nadać
  im nazwy.
- **Znaczniki czasu co do pojedynczego słowa.** Na ich podstawie powstają
  napisy, a na karcie Mówcy każde miejsce można od razu odsłuchać.
- **Zawartość ekranu.** W nagraniach wideokonferencji Textspur odnajduje
  pokazywane slajdy i wstawia je do dokumentu we właściwym miejscu osi czasu.
- **Tłumaczenia**, jeśli skonfigurowano odpowiednią usługę.

**Czym Textspur nie jest:** nie zapisuje rozmów na bieżąco i nie służy do
nagrywania. Przetwarza gotowe pliki.

### Ile to trwa

Na zwykłym biurowym procesorze przebieg trwa mniej więcej tyle, ile samo
nagranie; zmierzono ok. 1,1-krotność czasu nagrania przy włączonym rozdzielaniu
mówców. Godzinne nagranie jest więc gotowe po nieco ponad godzinie. W systemie
Windows karta graficzna nie jest potrzebna i nie jest wykorzystywana.

Na Macu z procesorem Apple (M1 i nowsze) Textspur liczy na GPU i działa
znacznie szybciej: na Macu mini M2 Pro z modelem `large-v3` i rozdzielaniem
mówców 66-minutowe spotkanie zajęło nieco ponad 15 minut, a spotkanie trwające
niespełna trzy godziny — ok. 40 minut.

---

## 2. Instalacja

### Program Textspur

Instalator jest dostępny w zakładce
[Releases](https://github.com/Montinew/textspur/releases/latest) jako
`Textspur-<Version>-Setup.exe`. Instaluje program dla bieżącego użytkownika w
`%LocalAppData%\Programs\Textspur` i **nie wymaga uprawnień administratora**.

Instalator nie jest podpisany cyfrowo, dlatego Windows SmartScreen ostrzega przy
pierwszym uruchomieniu. Aby kontynuować, kliknij „Więcej informacji”, a potem
„Uruchom mimo to”. Dla pewności można sprawdzić sumę kontrolną podaną przy
wydaniu:

```
certutil -hashfile Textspur-<Version>-Setup.exe SHA256
```

### Na Macu

Dla komputerów Mac przeznaczony jest plik
`Textspur-<Version>-macOS-AppleSilicon.dmg`. Po dwukrotnym kliknięciu otworzy
się okno z Textspur i folderem Programy; wystarczy przeciągnąć Textspur na
Programy. Od tej chwili Textspur uruchamia się jak każdy inny program,
najszybciej przez ⌘ + spacja i wpisanie „Textspur”.

Wersja na Maca **nie jest jeszcze poświadczona przez Apple** (notaryzacja).
Dlatego macOS przy pierwszym uruchomieniu odmawia otwarcia aplikacji z
komunikatem, że nie można jej otworzyć. Dalej postępuj tak:

1. Zamknij komunikat przyciskiem „Gotowe”.
2. Otwórz **Ustawienia systemowe → Prywatność i ochrona** i przewiń na sam dół.
3. Przy informacji, że Textspur został zablokowany, kliknij **Otwórz mimo to** i
   potwierdź hasłem.

Wystarczy to zrobić raz. Od macOS 15 kliknięcie aplikacji prawym przyciskiem i
wybranie „Otwórz” już nie wystarcza.

Do wbudowanego podglądu wideo Textspur potrzebuje odtwarzacza VLC
([videolan.org](https://www.videolan.org)) zainstalowanego w folderze Programy.
Bez VLC wszystko inne działa normalnie.

### Czego Textspur dodatkowo potrzebuje

| Narzędzie | Do czego | Skąd się bierze |
|---|---|---|
| ffmpeg | odczyt dźwięku, wyodrębnianie obrazów | instalator proponuje instalację przez winget |
| WhisperX | właściwe rozpoznawanie mowy | Textspur konfiguruje je sam przy pierwszym przebiegu |
| token Hugging Face | rozdzielanie mówców | bezpłatny, patrz niżej |
| Tesseract | odczyt tekstu z przechwyconych slajdów | opcjonalnie, `winget install UB-Mannheim.TesseractOCR` |

**ffmpeg** to jedyny warunek, który naprawdę musi być spełniony. W systemie
Windows sprawdza go strona wymagań w instalatorze i proponuje doinstalowanie
przez winget. Na Macu Textspur pobiera ffmpeg sam przy pierwszym przebiegu,
razem z WhisperX; jeśli ffmpeg jest już zainstalowany (np. przez Homebrew), ma
pierwszeństwo. Kto woli zarządzać nim samodzielnie, umieszcza go w `PATH` albo
wpisuje pełną ścieżkę w ustawieniach.

**WhisperX** nie trzeba instalować samodzielnie. Przy pierwszym przebiegu
Textspur pyta, czy skonfigurować własne środowisko, a następnie pobiera Pythona
3.12 wraz z WhisperX do folderu `runtime` w folderze danych (rozdział 12). To
jednorazowe pobranie niespełna jednego gigabajta. Jeśli Python z WhisperX jest
już zainstalowany, wystarczy wpisać jego ścieżkę w ustawieniach i pominąć ten
krok.

---

## 3. Pierwsza transkrypcja

1. Uruchom Textspur.
2. Na karcie **Źródło i wyjście** kliknij **Dodaj...** i wybierz nagranie.
3. Na pasku narzędzi u góry kliknij **▶ Rozpocznij transkrypcję**.

Za pierwszym razem sporo dzieje się potem w tle. Textspur konfiguruje
środowisko WhisperX i pobiera model językowy, razem ok. dwóch gigabajtów.
Dziennik na żywo u dołu okna pokazuje, co się aktualnie dzieje. Od drugiego
przebiegu ten etap odpada.

Po zakończeniu przebiegu transkrypcja leży w folderze wyników, a karta
**Transkrypcja** pokazuje tekst.

### Włączanie rozdzielania mówców

Bez rozdzielania mówców cała transkrypcja jest przypisana jednemu zbiorczemu
mówcy. Do rozdzielania potrzebny jest bezpłatny dostęp do Hugging Face:

1. Załóż konto na [huggingface.co](https://huggingface.co).
2. Na stronie
   [pyannote/speaker-diarization-community-1](https://huggingface.co/pyannote/speaker-diarization-community-1)
   zaakceptuj warunki korzystania.
3. W ustawieniach konta utwórz token dostępu z uprawnieniem do odczytu.
4. Wpisz token w Textspur w **⚙ Ustawienia** i zaznacz **Włącz diaryzację
   mówców**.

---

## 4. Sposób pracy

Textspur jest zbudowany wokół tabeli. Każdy wiersz to jedno nagranie, a w
wierszu znajduje się wszystko, co dotyczy tego nagrania.

### Osobno czy razem

Po prawej stronie nad tabelą znajduje się przełącznik **Tryb wsadowy**.

**Tryb wsadowy jest domyślny i stanowi typowy przypadek.** Każde nagranie staje
się osobną transkrypcją z własnym folderem i własną nazwą. Każdy gotowy plik od
razu podświetla się na zielono i można go edytować na karcie Mówcy, podczas gdy
pozostałe są jeszcze przetwarzane. Jeśli jeden plik się nie powiedzie, pozostałe
są przetwarzane dalej; nieudany zostaje na liście z czerwonym oznaczeniem. Plik
usunięty z tabeli w trakcie przebiegu zostaje pominięty i nie liczy się jako
błąd.

**Scalanie** to wyjątek. Wszystkie nagrania zostają połączone w **jedną**
transkrypcję — przydaje się to np. przy spotkaniu nagranym w kilku plikach.
Wtedy dla całego przebiegu obowiązuje **pierwszy wiersz**: jego nazwa eksportu i
jego opcje. Pozostałe wiersze są zablokowane i właśnie po tym widać, w jakim
trybie się pracuje.

### Co zawiera wiersz

| Kolumna | Znaczenie |
|---|---|
| Plik | Nazwa pliku. Zielone tło z ptaszkiem: transkrypcja gotowa, plik można edytować na karcie Mówcy. Czerwony znak ostrzegawczy oznacza, że ten plik nie powiódł się w ostatnim przebiegu; podpowiedź po najechaniu myszą podaje przyczynę. |
| Nazwa eksportu | Nazwa bazowa folderu i plików. Puste pole oznacza, że zostanie użyta nazwa pliku. |
| Język | Język nagrania, domyślnie ten z ustawień. Kliknięcie otwiera wybór: jeden język albo **Wielojęzyczne** (patrz niżej). |
| Długość, Format, Rozmiar | Odczytane z pliku. „n/a” oznacza, że brakuje ffprobe. |
| Audio | Zachowaj tylko ścieżkę dźwiękową. **Jedyna operacja, która coś usuwa.** |
| Kopia | Pozostaw oryginał na miejscu, zamiast przenosić go do folderu zadania. |
| Slajdy | Przechwyć z wideo prezentowaną zawartość ekranu. |

### Co dzieje się z plikiem źródłowym

To na tyle ważne, że zasługuje na osobny akapit, bo tutaj pliki są przenoszone.

**Domyślnie:** po udanej transkrypcji nagranie zostaje **przeniesione** do
folderu zadania. Leży potem obok transkrypcji, a nie w pierwotnym miejscu. Dzięki
temu to, co do siebie należy, pozostaje razem.

**Kopia:** oryginał zostaje tam, gdzie był, a do folderu zadania trafia
dodatkowo jego kopia.

**Audio:** w przypadku wideo po transkrypcji zostaje wyodrębniona ścieżka
dźwiękowa, a wideo zostaje **usunięte**. To jedyna operacja w Textspur, która
coś usuwa. Wykonuje się dopiero wtedy, gdy ścieżka dźwiękowa została na pewno
zapisana, wybiera się ją dla każdego pliku osobno, a przed startem okno
potwierdzenia wymienia z nazwy pliki, których to dotyczy. Po każdym przebiegu
ustawienie wraca do bezpiecznej wartości domyślnej.

### Nagrania w kilku językach

Przy ustalonym języku Whisper transkrybuje **wszystko** w tym języku.
Fragmenty w innym języku są przy tym po cichu tłumaczone, pomijane albo
zastępowane bzdurami — często słowami ze słownika, powtarzanymi w kółko. Dla
takich nagrań kolumna **Język** oferuje ustawienie **Wielojęzyczne**, w dwóch
wariantach:

**Zaznaczenie kilku konkretnych języków** (np. `de` i `en`): Textspur
transkrybuje nagranie osobno w każdym z nich, a następnie dla każdego fragmentu
wybiera tę wersję, której słowa akustycznie najlepiej pasują do tego, co
powiedziano. Przetłumaczony tekst słabo pasuje do ścieżki dźwiękowej i
przegrywa. To wariant bardziej niezawodny, ale każdy język kosztuje pełny czas
przebiegu.

**Zaznaczenie `auto`:** jeden przebieg; język jest rozpoznawany osobno dla
każdego fragmentu mowy (od kilku do 15 sekund). To szybsze, ale jeśli język
zmienia się w środku fragmentu, cały fragment dostaje jeden język, a krótkie
wtrącenia mogą przepaść.

W gotowej transkrypcji przy każdym segmencie zapisano, w jakim języku został
rozpoznany. Wybór pozostaje po przebiegu bez zmian. Opcja **Ustaw jako domyślne
dla nowych plików** w oknie wyboru czyni go ustawieniem domyślnym; to samo
ustawienie domyślne można zmienić w ustawieniach.

---

## 5. Karty po kolei

### Źródło i wyjście

U góry tabela, pośrodku podgląd z wbudowanym odtwarzaczem, na dole dziennik na
żywo. Dziennik można ukryć; to ustawienie jest zapamiętywane. W razie problemów
to pierwsze miejsce, do którego warto zajrzeć, bo widać tam również, z jakimi
ustawieniami uruchomiono przebieg.

Kolejność wierszy można zmieniać przyciskami ze strzałkami. Przy scalaniu
określa ona, w jakiej kolejności nagrania zostaną połączone.

### Transkrypcja

Gotowy tekst, podzielony według mówców, z wyszukiwaniem. Dwukrotne kliknięcie
wiersza przenosi odtwarzacz do odpowiedniego miejsca.

**📂 Otwórz transkrypcję** ponownie otwiera gotowe transkrypcje, jedną lub
wiele naraz. Wybiera się **folder**, nie plik: jeden lub kilka folderów zadań
(kilka przez Ctrl lub ⌘ + kliknięcie) albo folder, w którym leżą foldery zadań.
Potem wszystko wygląda jak po przebiegu wsadowym: każde nagranie ma w tabeli
zielony wiersz, a na karcie Mówcy pojawia się przełącznik między
transkrypcjami. Foldery bez transkrypcji są wymienione w dzienniku.

### Mówcy

Tutaj rozpoznane głosy dostają nazwy. Szczegóły w rozdziale 8.

### Slajdy

Przechwycona z wideo zawartość ekranu w postaci siatki miniatur do zaznaczania.
Szczegóły w rozdziale 10.

### Słownik

Terminy fachowe i skróty, które Textspur ma znać przy następnym przebiegu.
Szczegóły w rozdziale 9.

### Przycinanie pliku

Skraca nagranie z przodu i z tyłu, np. gdy zapomniano zatrzymać nagrywanie,
albo dzieli je na dwa pliki. Do wyboru są pliki z tabeli; przyciskiem **Dodaj
plik…** można przyciąć także inne nagranie. Przebieg fali wczytuje się dopiero
po otwarciu karty, bo przy długich nagraniach trwa to chwilę.

Textspur proponuje początek i koniec na podstawie poziomu dźwięku: za mowę
uznaje to, co w ciągu minuty jest słyszalne przez kilka sekund. Pojedynczy
dźwięk systemowy w poza tym cichym półgodzinnym fragmencie nie przesuwa więc
końca. Oba żółte znaczniki można przeciągać w przebiegu fali albo wpisać ich
czas. Kółko myszy powiększa, Shift + przeciąganie przesuwa widoczny fragment,
dwukrotne kliknięcie znów pokazuje całość. **▶ Odsłuchaj** odtwarza kilka
sekund za początkiem lub przed końcem.

- **✂ Przytnij** wycina to, co ma zostać, czyli fragment między znacznikami.
- **Podziel w miejscu odtwarzania** robi z nagrania dwa pliki: „… (część 1)” i
  „… (część 2)”. Najpierw kliknij w przebieg fali tam, gdzie ma nastąpić
  podział. Ze środka pliku Textspur celowo niczego nie wycina: w tym celu
  podziel plik i przytnij części osobno.

Cięcie jest **bezstratne**, bez ponownego kodowania, dlatego nawet przy dużych
plikach trwa tylko kilka sekund. W efekcie wideo zaczyna się od ostatniej
klatki kluczowej przed znacznikiem, czyli czasem kilka sekund wcześniej. Okno
potwierdzenia przed zastosowaniem podaje rzeczywisty początek. Bezstratne
formaty dźwięku (FLAC, WAV) są cięte z dokładnością do próbki.

**Zachowaj tylko dźwięk** (tylko dla wideo) zamienia wynik w plik dźwiękowy
(M4A) zamiast wideo. Działa to także bez przycinania. 41-minutowe nagranie
ekranu o rozmiarze 151 MB zmniejszyło się w ten sposób do niespełna 20 MB.

**Zastąp oryginał** decyduje o tym, co stanie się z plikiem źródłowym:

- **Wyłączone** (domyślnie): wynik powstaje jako kopia „… (przycięty)” obok
  oryginału. Oryginał i transkrypcje pozostają bez zmian.
- **Włączone**: wynik zastępuje oryginał, ale dopiero po sprawdzeniu przez
  Textspur. Transkrypcje pliku zostają dopasowane: czasy, słowa, tłumaczenia i
  slajdy przesuwają się o usunięty początek, a to, co znalazło się poza
  zakresem, przepada. Przy włączonym **Zachowaj tylko dźwięk** wideo zostaje
  następnie usunięte, a transkrypcje wskazują na plik dźwiękowy. **Usunięta
  część przepada bezpowrotnie.**

Ustawienie domyślne dla „Zastąp oryginał” określa się w ustawieniach. Jeśli plik
należy do scalonej transkrypcji z kilku nagrań, Textspur odmawia zastąpienia.
Plik, który ma już transkrypcję, można podzielić tylko jako kopię.

---

## 6. Ustawienia

Otwiera się je przyciskiem **⚙ Ustawienia** w prawym górnym rogu. Wszystko, co
tu ustawisz, obowiązuje globalnie, czyli dla wszystkich nagrań. To, co może się
różnić między nagraniami, znajduje się w tabeli.

**Język** — niemiecki, angielski, hiszpański lub polski dla interfejsu i
eksportowanych dokumentów. **Automatycznie (język systemu)** przejmuje język
systemu operacyjnego, jeśli Textspur go obsługuje, a w przeciwnym razie
angielski. Nowy język obowiązuje od następnego uruchomienia. Dziennik (dziennik
na żywo, `session.log`) jest po niemiecku przy niemieckim interfejsie, a w
pozostałych przypadkach po angielsku, aby można go było przekazać do analizy
błędów. Ten podręcznik jest dostępny w tych samych czterech językach; przycisk
**❓ Pomoc** otwiera wersję w języku interfejsu.

**Wyniki** — folder wyników, w którym powstają foldery zadań.

**Jakość modelu** — od `tiny` do `large-v3`. `large-v3` jest znacznie
dokładniejszy i znacznie wolniejszy. Do poważnej pracy to właściwy wybór;
mniejsze modele nadają się do wypróbowania programu.

**Język źródłowy** — wartość domyślna dla nowych wierszy tabeli; dla
poszczególnych nagrań można ją zmienić w kolumnie „Język”. Ustalony język jest
szybszy i bardziej niezawodny niż `auto`. Przy `auto` Whisper rozpoznaje język
raz, na podstawie pierwszych 30 sekund, co zajmuje czas i zawodzi przy
nagraniach zaczynających się w innym języku. Dla nagrań w kilku językach
przeznaczone jest ustawienie **Wielojęzyczne** (rozdział 4, „Nagrania w kilku
językach”).

**Rozmiar partii** — ile fragmentów dźwięku jest przetwarzanych jednocześnie.
Na procesorze wyższa wartość prawie nie przyspiesza pracy, za to zużywa pamięć.
Pomiar na dwóch minutach dźwięku z modelem `large-v3`:

| Rozmiar partii | Szczytowe zużycie pamięci | Czas |
|---|---|---|
| 8 (domyślnie) | 4837 MB | 115 s |
| 4 | 4357 MB | 119 s |
| 1 | 3562 MB | 123 s |

Na komputerze z niewielką ilością pamięci warto zmniejszyć tę wartość. Jeśli
przebieg zostanie przerwany z komunikatem o braku pamięci, Textspur i tak
automatycznie powtórzy plik raz z rozmiarem partii 1.

**Rozpoznawanie na GPU (mlx-whisper)** — widoczne tylko na Macach z
procesorem Apple i tam domyślnie włączone. Rozpoznawanie mowy, wyszukiwanie
fragmentów mowy i rozdzielanie mówców działają wtedy na GPU zamiast na
procesorze, z praktycznie identycznym wynikiem. Wyłączanie ma sens tylko dla
porównania.

**Przekazuj słownik do rozpoznawania** — domyślnie wyłączone, patrz
rozdział 9.

**Formaty** — które pliki są zapisywane: napisy SRT i dokument HTML można
wyłączyć, pliki JSON i TXT powstają zawsze.

**Diaryzacja** — włączanie i wyłączanie rozdzielania mówców oraz token
Hugging Face.

**Tłumaczenie** — patrz rozdział 11.

**Próbki na mówcę** — ile próbek do odsłuchania karta Mówcy oferuje dla
każdego głosu.

**Znane osoby** — zapamiętane głosy i twarze (rozdział 8). Każdą osobę można
rozwinąć: twarze są widoczne z miniaturą, źródłem i datą, głosy ze źródłem i
czasem trwania wypowiedzi. Każdą pojedynczą próbkę można usunąć, np. twarz
zapamiętaną pod niewłaściwym nazwiskiem, albo od razu całą osobę. Nad listą
znajduje się pole wyboru **Automatycznie nazywaj mówców podczas transkrypcji**
(domyślnie wyłączone).

**Przycinanie pliku** — czy przy przycinaniu domyślnie zastępować oryginał
(rozdział 5, „Przycinanie pliku”). Domyślnie wyłączone; wtedy powstaje kopia.

**Narzędzia zewnętrzne** — ścieżki do Pythona, ffmpeg i Tesseracta, jeśli nie
ma ich w `PATH`. Obok przycisk, którym Textspur konfiguruje własne środowisko
WhisperX.

**Dopasowania słów** (word alignment) nie ma już w ustawieniach. Działa
zawsze, bo według pomiarów nie kosztuje czasu, nie zmienia rozpoznanego tekstu,
a jest podstawą znaczników czasu dla słów, czystych granic zdań i korekty
przypisania mówców.

---

## 7. Co powstaje w wyniku

Dla każdego nagrania powstaje folder nazwany według nazwy eksportu i znacznika
czasu:

```
<Ausgabe-Verzeichnis>\
  Teammeeting_20260904_105034\
    Teammeeting.normalized.json     <- das Transkript, die maßgebliche Datei
    Teammeeting.txt                 <- Fließtext nach Sprechern
    Teammeeting.srt                 <- Untertitel
    Teammeeting.html                <- lesbares Dokument mit Folien
    screens\                        <- die erfassten Bildschirm-Inhalte
    01-of-01_Aufnahme_20260904_105034\
      Aufnahme.mkv                  <- die Quelldatei
      Aufnahme.json                 <- die Rohausgabe von WhisperX
```

Objaśnienie: `<Ausgabe-Verzeichnis>` to folder wyników. Plik
`.normalized.json` to transkrypcja, czyli plik nadrzędny; `.txt` to tekst ciągły
podzielony według mówców; `.srt` to napisy; `.html` to czytelny dokument ze
slajdami; `screens\` zawiera przechwyconą zawartość ekranu. W podfolderze
`01-of-01_…` leżą plik źródłowy (`Aufnahme.mkv`) i surowe wyjście WhisperX
(`Aufnahme.json`).

**Plik JSON jest oryginałem.** Zawiera wszystko: tekst, znaczniki czasu dla
każdego słowa, mówców, slajdy, tłumaczenia. Pozostałe pliki powstają na jego
podstawie i w każdej chwili można je wygenerować ponownie.

**Dokument HTML** ma własne reguły drukowania. Jeśli potrzebny jest PDF,
wystarczy otworzyć dokument w przeglądarce i wydrukować go do pliku PDF. Osobny
eksport do PDF wymagałby dodatkowej zewnętrznej biblioteki dla wyniku, który
każda przeglądarka i tak zapewnia.

**Folder jest samowystarczalny i można go przenosić.** Odwołania do pliku
źródłowego są względne. Także starsze transkrypcje ze ścieżkami bezwzględnymi
odnajdują swoje nagranie, o ile leży ono w tym samym folderze.

### Ponowny eksport

Przycisk **⤴ Eksportuj ponownie** na pasku narzędzi, dostępny także pod
skrótem Ctrl+S, zapisuje na nowo pliki TXT, SRT i HTML według bieżącego stanu.
Jeśli zmieniono nazwę eksportu, ponowny eksport zmienia też nazwy plików i
folderu zadania. Następnie obok przycisku przez kilka sekund widoczny jest
zielony komunikat z godziną, nazwą i folderem. Ponowny eksport działa także w
trakcie przebiegu wsadowego, dla każdego pliku, który jest już gotowy.

---

## 8. Rozpoznawanie i nazywanie mówców

Gdy diaryzacja jest włączona, Textspur rozdziela głosy i początkowo nazywa je
`Mówca 1`, `Mówca 2` i tak dalej. Karta Mówcy służy do tego, by zamienić te
oznaczenia na nazwy.

Dla każdego głosu Textspur oferuje kilka próbek do odsłuchania. Są dobierane
tak, by były przydatne: co najmniej dwie sekundy rzeczywistej mowy, pół sekundy
odstępu od innych głosów, co najmniej trzydzieści sekund odstępu między
próbkami. Miejsca, w których dwóch mówców dzieli ten sam czas, są brane pod
uwagę dopiero wtedy, gdy jednoznacznych próbek nie wystarcza.

**Najszybszy sposób:** odsłuchaj pierwszą próbkę, wpisz nazwę w pole, przejdź
do następnego głosu. Nazwa zapisuje się od razu, nie ma przycisku zapisu.

### Automatyczne rozpoznawanie nazw

Przycisk **👤 Rozpoznaj nazwy z wideo** wpisuje nazwy w pola, które są jeszcze
puste. Korzysta z trzech źródeł:

- **Plakietki z nazwiskiem w wideo z Teams.** Teams wyświetla nazwę w lewym
  dolnym rogu każdego kafelka, także przy wyłączonej kamerze. Osoba, która
  właśnie mówi, dostaje fioletową ramkę i na tej podstawie Textspur łączy nazwę
  z głosem. W rozmowie 1:1 Teams nikogo nie wyróżnia ramką; wtedy pomaga głos
  (patrz niżej). Do odczytu plakietek potrzebny jest Tesseract.
- **Zapamiętane głosy.** Osoba raz zapamiętana jest rozpoznawana po głosie w
  kolejnych nagraniach, nawet zupełnie bez wideo.
- **Zapamiętane twarze.** Pokazują, kto jest w kadrze. Twarzy nie da się
  przypisać do mówcy, ale słabo czytelna plakietka pod znaną twarzą otrzymuje
  dzięki temu właściwą nazwę. Bardzo małe twarze, np. własny kafelek kamery w
  prawym dolnym rogu, są pomijane: są za małe na wiarygodne rozpoznanie.

Jeśli na koniec zostaje dokładnie jeden mówca bez nazwy i dokładnie jedna nazwa
w obrazie, należą do siebie („przez eliminację”). To typowa rozmowa 1:1: głos
rozpoznaje osobę nagrywającą, a plakietka podaje nazwę rozmówcy.

Nazwa wpisana ręcznie nigdy nie zostaje nadpisana.

Jeśli obraz nie pozwala na przypisanie, dziennik podaje przyczynę: nazwa nigdy
nie była wyróżniona ramką, była wyróżniona, ale nikt wtedy nie mówił, albo
najlepszy kandydat znalazł się tuż poniżej progów — wraz ze zmierzonymi
wartościami. Tekst z ekranu, który Textspur wziął za plakietkę (menu, okna
wyboru plików, symbole zastępcze takie jak „Teilnehmer” — niemieckie
„Uczestnik”), zostaje odrzucony. W webinarach, w których prezentacja wypełnia
obraz, a prelegent jest wyróżniany ramką tylko sporadycznie, wystarcza mniej
wyróżnionych klatek, o ile niemal zawsze przypadają na ten sam głos.

### Zapamiętywanie osób

**🎙 Zapamiętaj osoby** zapisuje głosy wszystkich nazwanych mówców oraz — tam,
gdzie potwierdza to plakietka — ich twarze. Wcześniej okno dialogowe pokazuje
wiersz po wierszu, co zostanie zapisane pod jaką nazwą; nowe osoby są
oznaczone. Jeśli któraś nazwa się nie zgadza, anuluj i popraw pole. Ponowne
zapamiętanie tej samej transkrypcji zastępuje pochodzące z niej wcześniejsze
próbki.

To dane biometryczne. Pozostają wyłącznie na tym komputerze i można je
sprawdzić oraz pojedynczo usunąć w ustawieniach, w sekcji **Znane osoby**.
Prosimy korzystać z tej funkcji tylko za zgodą osób, których dotyczy.

**Automatycznie podczas transkrypcji:** przy zaznaczonym polu
**Automatycznie nazywaj mówców podczas transkrypcji** (Ustawienia, Znane osoby)
Textspur szuka plakietek i twarzy już w trakcie działania WhisperX, a po
rozdzieleniu mówców porównuje głosy. Gotowa transkrypcja ma wtedy już wpisane
nazwy. Nic przy tym nie jest zapamiętywane — to zadanie pozostaje dla
przycisku.

### Gdy przypisanie się nie zgadza

Dwukrotne kliknięcie karty próbki otwiera edytor granic. Można w nim
przeciągać początek i koniec fragmentu; przy wciśniętym klawiszu Ctrl znacznik
przyciąga się do dziesiątych części sekundy.

Textspur sam poprawia przypisanie mówców już przy wczytywaniu. WhisperX
przypisuje etykietę mówcy według nakładania się w czasie, przez co jedno źle
zmierzone słowo może przerzucić cały segment na niewłaściwy głos. Textspur
ustala etykietę na podstawie większości słów. W prawdziwej transkrypcji z 287
segmentami poprawiło to jedenaście przypisań.

### Kilka transkrypcji jednocześnie

W trybie wsadowym każdy wynik trafia do przełącznika u góry karty Mówcy od
razu po zakończeniu pliku, a nie dopiero na koniec przebiegu. Można więc nadawać
nazwy pierwszym mówcom, podczas gdy kolejne nagrania są jeszcze transkrybowane.
Obok znajduje się pole nazwy eksportu. To jedyne miejsce, w którym można zmienić
nazwę już utworzonej transkrypcji. Ten sam przełącznik pojawia się, gdy przez
**📂 Otwórz transkrypcję** otwarto kilka gotowych transkrypcji (rozdział 5).

**👥 Rozpoznaj głosy we wszystkich transkrypcjach** pojawia się, gdy otwarta
jest więcej niż jedna transkrypcja. Przycisk porównuje mówców bez nazw we
wszystkich transkrypcjach z zapamiętanymi głosami i wpisuje rozpoznane nazwy.
Pliki JSON, TXT, SRT i HTML są aktualizowane na miejscu, bez zmiany nazw i bez
ruszania pliku źródłowego. Wideo nie jest przy tym analizowane. Na jedną
transkrypcję przypada ok. 15 sekund, a cały proces można przerwać. Na koniec
Textspur wymienia, gdzie wciąż są mówcy bez nazw. Bardzo krótkie głosy poniżej
1% czasu mowy nie liczą się jako nienazwane — to odpryski rozdzielania mówców.

---

## 9. Lepsze rozpoznawanie: słownik

Terminy fachowe, skróty, nazwy własne i angielskie słownictwo branżowe to
typowe pułapki. Słownik na karcie **Słownik** sprawia, że w transkrypcji są
zapisane poprawnie.

Droga do tego celu prowadzi wstecz — i to celowo. Prowadzenie listy z
wyprzedzeniem jest niewykonalne, bo z góry nie wiadomo, na czym model się
potknie. Przy korekcie widać to natomiast od razu.

**Jak to działa:**

1. Otwórz transkrypcję w Textspur.
2. Otwórz odpowiadający jej plik TXT w edytorze tekstu, popraw go i zapisz.
3. Na karcie Słownik kliknij **📄 Porównaj poprawiony plik tekstowy…** i wybierz
   plik.

Textspur porównuje plik z otwartą transkrypcją, dodaje przydatne słowa do
słownika i proponuje przeniesienie poprawionych zdań do transkrypcji.

**Zwykłe słowa są przy tym odsiewane.** Jeśli ktoś powiedział „aber”, a
program usłyszał „oder” (niemieckie „ale” i „lub”), to błąd słuchu, a nie
słówko do nauczenia. Takie poprawki nie trafiają do słownika, tylko na prawą
listę **Odrzucone przy ostatnim porównaniu**, każda z uzasadnieniem. Z kolei
skróty, słowa z wielkimi literami w środku i wszystko, co zawiera cyfry, zawsze
przechodzi.

**Znane błędy rozpoznawania są zastępowane po każdym przebiegu.** Jeśli przy
terminie w kolumnie „Rozpoznano jako” wpisano błędną pisownię, Textspur po
przebiegu zastępuje ją w całej transkrypcji, zanim pliki zostaną zapisane.
Zastępowane są tylko całe słowa, bez względu na wielkość liter; dziennik na
żywo wymienia każde zastąpienie. Jeśli błędna pisownia jest zwykłym słowem albo
ma mniej niż trzy litery, Textspur jej nie zastępuje, bo nadpisałby też
poprawne miejsca. To również jest odnotowane w dzienniku.

**Ostrożnie z podobnie brzmiącymi terminami.** Jeśli istnieją dwa prawdziwe
terminy, które brzmią tak samo (np. dwie nazwy firm), reguła zastępuje każde
wystąpienie tak samo i myli się tam, gdzie chodziło o ten drugi. Takie miejsca
lepiej odsłuchać na karcie Mówcy i poprawić ręcznie.

Każdy wpis można odznaczyć — wtedy pozostaje zapisany, ale nie jest
zastępowany. Albo usunąć.

**Terminy domyślnie nie są przekazywane do rozpoznawania.** Wcześniej Whisper
otrzymywał listę jako podpowiedź. Okazało się to szkodliwe: Whisper traktuje
podpowiedź jak tekst, który już padł. W trzygodzinnym spotkaniu przebieg z
listą pominął ok. 40 fragmentów, a w czterech miejscach zapisywał w pętli już
tylko terminy z listy, podczas gdy przebieg
bez listy miał w tych miejscach prawdziwy tekst. W **⚙ Ustawienia →
Przekazuj słownik do rozpoznawania** można przywrócić dawne zachowanie. Wtedy
obowiązuje zasada: miejsce w modelu jest ograniczone, a terminy z największą
liczbą trafień idą jako pierwsze. Po każdym przebiegu Textspur liczy, które
terminy rzeczywiście wystąpiły.

---

## 10. Zawartość ekranu z wideo

W nagranych wideokonferencjach to, co pokazywano, ginie w tekście. Kolumna
**Slajdy** na liście plików to przywraca: Textspur odnajduje fragmenty, w
których coś jest prezentowane, i robi z nich zrzuty ekranu.

Wykrywanie szuka **bezruchu**, a nie zmian sceny. Slajd stoi w miejscu,
człowiek nigdy. W obrębie fazy prezentacji zmiany slajdów sygnalizują potem
skoki w obrazie.

**Wykrywanie jest nastawione na kompletność i godzi się na fałszywe
trafienia.** Puste ekrany, widoki z kamer i tapety są normalne. Wyboru dokonuje
człowiek: na karcie **Slajdy** wszystkie znaleziska leżą jako miniatury do
zaznaczenia. Dwukrotne kliknięcie otwiera dane miejsce w wideo w osobnym oknie.
Do dokumentu HTML trafiają tylko zaznaczone obrazy.

Jeśli zainstalowano Tesseract, Textspur odczytuje dodatkowo tekst z obrazów.
Ułatwia to selekcję: prawdziwe slajdy dają spójne zdania, fałszywe trafienia
tylko sieczkę znaków, a podgląd tekstu jest widoczny na miniaturze.

Przechwytywanie działa równolegle z transkrypcją, więc prawie nie wydłuża
czasu. Przycisk **🔍 Przechwyć zawartość ekranu teraz** pozwala uzupełnić je dla
gotowej transkrypcji, bez ponownego rozpoznawania mowy.

---

## 11. Tłumaczenie

Textspur może przetłumaczyć gotową transkrypcję. To jedyny krok, w którym dane
opuszczają komputer, i domyślnie jest wyłączony.

Potrzebne są: endpoint zgodny z OpenAI dla Chat Completions, nazwa modelu i
klucz. Może to być usługa w sieci albo serwer działający lokalnie. Można wybrać
kilka języków docelowych jednocześnie; dla każdego języka powstaje osobny
komplet plików wynikowych.

---

## 12. Gdzie Textspur przechowuje dane

Wszystko leży w `%LocalAppData%\Textspur`, na Macu w
`~/Library/Application Support/Textspur` (w Finderze: ⌘ + ⇧ + G i wpisz
ścieżkę):

| Ścieżka | Zawartość |
|---|---|
| `settings.json` | ustawienia |
| `vocabulary.json` | słownik |
| `people.json`, `people-faces\` | zapamiętane głosy i twarze z miniaturami (dane biometryczne, tylko lokalnie) |
| `session.log` | dziennik bieżącej sesji, tworzony od nowa przy każdym uruchomieniu |
| `crash.log` | na wypadek, gdyby Textspur uległ awarii |
| `runtime\` | samodzielnie skonfigurowane środowisko WhisperX i modele, na Macu także ffmpeg |
| `tessdata\` | własne pliki językowe dla Tesseracta |

Folder `runtime` bywa duży, zwykle zajmuje kilka gigabajtów. Leżą w nim modele
językowe. Można go bezpiecznie usunąć; przy następnym przebiegu Textspur pobierze
ponownie to, czego potrzebuje.

Same transkrypcje **nie** leżą tutaj, tylko w ustawionym folderze wyników.

---

## 13. Gdy coś nie działa

**Pierwszym miejscem, do którego warto zajrzeć, jest dziennik na żywo** u dołu
karty Źródło i wyjście. Przed każdym plikiem znajduje się tam wiersz z użytymi
ustawieniami. Te same wiersze trafiają do `%LocalAppData%\Textspur\session.log`,
ale tylko dla bieżącej sesji; ponowne uruchomienie nadpisuje plik.

### Częste przypadki

**„Nie znaleziono ffmpeg”** — brakuje ffmpeg albo nie ma go w `PATH`. W
systemie Windows uruchom `winget install Gyan.FFmpeg`, na Macu kliknij w
ustawieniach **Skonfiguruj środowisko WhisperX** (pobiera też ffmpeg) albo
wpisz pełną ścieżkę w ustawieniach. Textspur celowo przerywa od razu, zamiast
zawieść dopiero po kilkuminutowym pobieraniu modelu.

**„Nie skonfigurowano działającego środowiska WhisperX”** — użyj przycisku
konfiguracji w ustawieniach albo wpisz ścieżkę do odpowiedniego Pythona.

**„Błąd 448, niezaufany punkt instalacji”** — Windows odmawia uruchomionemu
programowi dostępu do jego własnego środowiska Pythona. Zdarzało się to, gdy
Textspur był uruchamiany bezpośrednio na końcu instalacji; obecnie Textspur w
takiej sytuacji sam na chwilę uruchamia się ponownie i błąd już nie występuje.
Jeśli komunikat mimo to się pojawi: środowisko jest w porządku i nie zostanie
naruszone. Zamknij Textspur i uruchom go ponownie z menu Start lub skrótu na
pulpicie.

**Plik nie ma ścieżki dźwiękowej** — Textspur sprawdza to wcześniej i odrzuca
plik. Bez tej kontroli WhisperX przeszedłby cały przebieg i zwrócił pustą
transkrypcję.

**Na końcu widnieje „Untertitelung des ZDF, 2020”** (niemieckie „Napisy: ZDF,
2020”) — typowy wymysł Whispera w ciszy lub przy dźwiękach systemowych. Textspur
już po przebiegu usuwa segmenty składające się wyłącznie z takich znanych
formułek („Untertitel im Auftrag des ZDF”, „Vielen Dank fürs Zuschauen” —
„Dziękujemy za uwagę” — i podobnych). Segment, w którym formułka jest tylko
częścią zdania, pozostaje. Jeśli potem na końcu zostaje dużo ciszy, pomoże
karta **Przycinanie pliku**.

**Przerwanie z komunikatem o braku pamięci** — Textspur automatycznie powtarza
plik raz z rozmiarem partii 1. Jeśli zdarza się to częściej, ustaw rozmiar
partii na stałe na 4 lub 1.

**Wszyscy mówcy mają tę samą nazwę** — diaryzacja była wyłączona albo token
Hugging Face nie ma dostępu do modelu pyannote. Warunki na stronie modelu muszą
być zaakceptowane.

**Na karcie Mówcy nie można odnaleźć nagrań wideo** — dzieje się tak, gdy plik
źródłowy po przebiegu przeniesiono ręcznie w inne miejsce. Jeśli wciąż leży w
folderze zadania, Textspur odnajdzie go nawet po przeniesieniu całego folderu.

**Brak tekstu na slajdach** — brakuje Tesseracta. Bez niego obrazy i tak
powstają, tylko bez rozpoznanego tekstu. Dla języka niemieckiego potrzebny jest
dodatkowo plik `deu.traineddata`; instalator
dla Windows zawiera tylko angielski. Plik można umieścić bez uprawnień
administratora w `%LocalAppData%\Textspur\tessdata\`.

### Zgłaszanie błędów

Jako [Issue](https://github.com/Montinew/textspur/issues), najlepiej z wersją
Textspur z okna **ℹ O programie**, wersją systemu Windows lub macOS i
odpowiednim fragmentem dziennika. Dziennik nie zawiera tokenu Hugging Face,
więc można go bezpiecznie udostępnić.

---

Textspur to darmowe oprogramowanie (freeware) autorstwa
[Davida Bachmanna](https://david-bachmann.de).
