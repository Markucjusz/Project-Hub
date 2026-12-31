# PROJECT CONTINUITY — Markucjusz / Project Lab

> Centralny dokument ciągłości prac. Aktualizuj go po istotnych decyzjach, wdrożeniach, testach i zmianach planu. W razie utraty historii czatu zacznij od tego pliku, a następnie zweryfikuj stan repozytoriów i otwartych PR-ów.  
 > Ostatnia aktualizacja: 2026-12-18.
> Tryb: **żywy backup — aktualizowany po każdej istotnej sesji i decyzji projektowej.**

## 1. Cel dokumentu

Ten plik jest trwałym punktem odzyskiwania kontekstu dla portfolio i projektów Markucjusza. Ma pozwolić kontynuować pracę bez ponownego ustalania podstawowych zasad, decyzji, celów i kolejności etapów.

Nie traktuj opisanych tu statusów jako wiecznie aktualnych: przed kolejną implementacją sprawdź stan GitHub, branch, commity, PR-y, workflow i działającą stronę.

## 2. Zasady stałe — obowiązują we wszystkich projektach

1. **Project Lab jest centralnym portfolio.** Główny adres: https://markucjusz.github.io/Project-Hub/
2. **Jednolity odnośnik:** każda publiczna strona projektu i README repozytorium powinny zawierać odnośnik do Project Lab jako miejsca prezentującego pozostałe projekty. Nie kieruj w tym miejscu do przypadkowego, pojedynczego projektu ani wyłącznie do profilu GitHub.
3. **Bezpośrednie linki pozostają:** linki „Uruchom”, „Zagraj”, demo i dokumentacja konkretnego projektu nadal prowadzą bezpośrednio do właściwego zasobu. Link do Project Lab jest dodatkowym wspólnym punktem nawigacji, a nie zamiennikiem linku do aplikacji.
4. **Tylko publiczne repozytoria mogą być pokazywane w portfolio, katalogu aplikacji, publicznej roadmapie i dzienniku.** Nigdy nie odkrywaj, nie wyświetlaj, nie dodawaj automatycznie ani nie ujawniaj prywatnych repozytoriów lub ich szczegółów. W danych Project Lab publikacja ma być jawna (np. `public: true`).
5. Zachowuj istniejący wygląd, działające funkcje, dane użytkownika i kompatybilność wsteczną. Nie usuwaj ani nie zmieniaj mechanik lub formatu zapisów bez uzasadnienia i testów.
6. Pracuj etapami, w małych i możliwych do zweryfikowania zmianach. Najpierw audyt i plan, potem implementacja, testy, dopiero potem publikacja/merge.
7. Nie scalaj PR ani nie wykonuj nieodwracalnych zmian bez wyraźnej zgody użytkownika.
8. Nie deklaruj testu, wdrożenia ani sukcesu, jeśli nie zostały rzeczywiście sprawdzone. Oddzielaj: zmieniono kod, workflow przeszedł, użytkownik przetestował, wdrożono na stronie.
9. Preferuj prosty, czytelny, utrzymywalny kod i interfejs. Unikaj niepotrzebnego mnożenia repozytoriów i projektów.
10. Komunikacja z użytkownikiem: po polsku, konkretnie, krok po kroku. Wyjaśniaj ryzyka i proś o decyzję tylko tam, gdzie jest ona rzeczywiście potrzebna.

## 3. Portfolio i publiczne projekty

Główne portfolio: https://markucjusz.github.io/Project-Hub/  
Repozytorium: https://github.com/Markucjusz/Project-Hub

Publiczne projekty potwierdzone w portfolio / kolejce prac:
- Odkrywam-Przyszlosc — https://markucjusz.github.io/Odkrywam-Przyszlosc/
- kroniki-cienia — https://markucjusz.github.io/kroniki-cienia/
- kroniki-cienia-portal — https://markucjusz.github.io/kroniki-cienia-portal/
- HomeFit-Tracker — https://markucjusz.github.io/HomeFit-Tracker/
- flow-optima-sim — https://markucjusz.github.io/flow-optima-sim/
- Project-Hub / Project Lab — https://markucjusz.github.io/Project-Hub/

Lista nie jest upoważnieniem do automatycznego publikowania innych repozytoriów. Przed dodaniem nowego projektu sprawdź jego widoczność i upewnij się, że jest publiczny.

### Ujednolicone odnośniki do Project Lab — stan 2026-12-15

Zaktualizowano publiczne strony i README pięciu projektów:
- Odkrywam-Przyszlosc — zmiany na gałęzi `pwa-1.1-hardening`, ponieważ PR PWA 1.1 pozostaje otwarty.
- kroniki-cienia — zmiany na `main`.
- kroniki-cienia-portal — zmiany na `main`.
- HomeFit-Tracker — zmiany na `main`.
- flow-optima-sim — zmiany na `main`.

Na stronach dodano link do Project Lab w dolnej części interfejsu/stopce; w README dodano sekcję „Portfolio autora”. Bezpośrednie linki do aplikacji pozostały. Po scaleniu PR Odkrywam-Przyszłość sprawdź, czy link z gałęzi PWA jest już widoczny na stronie GitHub Pages.

## 4. PWA — kolejność wdrażania

Zaakceptowana kolejność:
1. Odkrywam-Przyszłość.
2. HomeFit Tracker.
3. Kroniki Cienia.
4. FlowOptima SIM.
5. Personal Organizer — na końcu, po zabezpieczeniu danych i rozdzieleniu wersji demo/publicznej od prywatnej.

PWA nie wymaga publikacji w Google Play. GitHub Pages może hostować aplikację instalowaną bezpośrednio z przeglądarki.

### Odkrywam-Przyszłość — PWA 1.1

Repo: https://github.com/Markucjusz/Odkrywam-Przyszlosc  
PR: https://github.com/Markucjusz/Odkrywam-Przyszlosc/pull/2  
Branch: `pwa-1.1-hardening`

Zakres przygotowany:
- manifest i ikony PWA;
- Service Worker, wersjonowanie cache i precache;
- strategia sieć-najpierw dla aktualizowanych danych z kopią offline;
- zachowanie istniejących danych LocalStorage;
- komunikat o braku połączenia;
- dokumentacja ograniczeń i checklista testów;
- zabezpieczenie linków do zewnętrznych źródeł: offline kliknięcie ma pozostać w aplikacji i pokazać komunikat, że oryginalna strona wydawcy wymaga internetu.

Ważne ograniczenie potwierdzone przez użytkownika:
- zapisane artykuły są dostępne offline wewnątrz aplikacji;
- przejście do oryginalnej strony źródłowej wymaga internetu — zewnętrzna witryna nie staje się częścią lokalnej kopii aplikacji;
- nie obiecuj pełnej dostępności zewnętrznych stron, obrazów, fontów, GoatCounter ani świeżych danych RSS offline.

Testy zgłoszone przez użytkownika:
- instalacja i uruchomienie na Androidzie: działa bezbłędnie;
- test w Chrome na komputerze: użytkownik potwierdził, że działa;
- zachowanie offline i linków źródłowych po ostatniej poprawce należy jeszcze zweryfikować ponownie na wdrożonej wersji.

Status PR: według ostatniego sprawdzenia PR #2 był otwarty i nie scalony. Nie scalaj bez potwierdzenia wymaganych testów i wyraźnej zgody użytkownika. Po testach sprawdź workflow i stronę GitHub Pages.

## 5. Katalog aplikacji w Project Lab — Markucjusz App Hub

Użytkownik zaakceptował koncepcję katalogu aplikacji jako części istniejącego Project Lab — nie tworzyć osobnego repozytorium.

Planowana sekcja/katalog:
- Aplikacje — katalog gotowych aplikacji.
- Zainstaluj — instrukcje instalacji PWA.
- Uruchom — bezpośrednie przejście do aplikacji.
- Eksperymenty — projekty demonstracyjne (tylko publiczne).
- Aktualizacje — historia rozwoju aplikacji.

Karta aplikacji powinna zawierać: ikonę, krótki opis, status, wersję, link „Uruchom” oraz informację instalacyjną, jeśli aplikacja jest PWA.

Zachować obecną estetykę Project Lab i obsługę PL/EN. Dodać katalog jako odrębną sekcję z własną nawigacją, nie naruszając istniejących sekcji (Current Focus, Projects, Roadmap, Development Log, Future Ideas, About). W katalogu pokazywać wyłącznie projekty publiczne.

Status: kierunek zaakceptowany, implementacja katalogu jeszcze nierozpoczęta.

## 6. Najważniejsze projekty — cele i uzgodnione ograniczenia

### HomeFit Tracker
Repo: https://github.com/Markucjusz/HomeFit-Tracker  
Live: https://markucjusz.github.io/HomeFit-Tracker/

- Zatwierdzony rozwój 0.2, pełny zakres.
- Zachować dotychczasowy wygląd i działające funkcje.
- Priorytet: historia treningów, statystyki i analiza progresu.
- Projekt rozwijać w kierunku PWA jako drugi po Odkrywam-Przyszłość.
- Dane użytkownika i istniejące zapisy wymagają ochrony przy każdej zmianie.

### Kroniki Cienia — gra i portal
Gra: https://markucjusz.github.io/kroniki-cienia/  
Portal: https://markucjusz.github.io/kroniki-cienia-portal/  
Repozytoria: `kroniki-cienia`, `kroniki-cienia-portal`.

- Zachować mechaniki, fabułę i kompatybilność istniejących zapisów.
- Użytkownik zatwierdził styl ilustracji „painted” / mroczne fantasy; animacje pozostają na później.
- Każda obecna i przyszła klasa ma mieć wariant męski i żeński. Warianty różnią się wyglądem/ilustracją; nie wymagają odrębnych mechanik ani statystyk.
- Prace graficzne prowadzić etapami, zaczynając od Wojownika — Strażnika Popiołów, a następnie pozostałe klasy.
- Użytkownik zatwierdza koncepcje przed publikacją. Nie scalaj PR bez zgody.
- Poprawiono układ gry w oknie; komentarze mogą pozostawać poniżej obszaru przewijania. Użytkownik potwierdził, że okno dopasowuje się do gry i nie pokazuje komentarzy w obszarze gry.

### FlowOptima SIM
Repo: https://github.com/Markucjusz/flow-optima-sim  
Live: https://markucjusz.github.io/flow-optima-sim/

- Symulator przepływu produkcji; opisywać uczciwie jako uproszczony model, nie pełny cyfrowy bliźniak.
- Użytkownik potwierdził, że poprawiony model dostępności i dashboard działają.
- Zachować jawne założenia obliczeniowe i ograniczenia modelu.
- Projekt ma być osobno prezentowany na LinkedIn, nie tylko przez stronę twórcy.
- W kolejce PWA po Kronikach Cienia.

### Personal Organizer
Repozytorium ma charakter mieszany: przygotowywana wersja demonstracyjna/publiczna i prywatne dane użytkownika.
- Nie dodawać do publicznego App Hub ani portfolio jako gotowej publicznej aplikacji, dopóki użytkownik nie zatwierdzi zakresu publicznego i zabezpieczenia danych.
- Dane osobiste muszą pozostać prywatne. Nie ujawniać prywatnych repozytoriów ani danych.
- Rozwój obejmował branch `public-release-preparation`, moduł Projects i poprawki CI; przed kontynuacją sprawdzić aktualny stan branchy, PR i testów.

## 7. Project Lab — kierunek rozwoju

- Project Lab jest centralnym, publicznym portfolio twórcy.
- Zachować jasny, prosty interfejs, polski i angielski, sekcje projektów, Current Focus, roadmapę, dziennik zmian i Future Ideas.
- Katalog aplikacji ma być częścią Project Lab.
- Statystyki publicznych projektów mogą korzystać z prywatnego licznika GoatCounter; nie ujawniać prywatnych danych.
- Nie publikować prywatnych pomysłów, repozytoriów, danych ani szczegółów.
- W razie zmiany nazwy marketingowej zachować spójność: marka „Project Lab”, repozytorium/URL pozostaje `Project-Hub`, chyba że użytkownik wyraźnie zdecyduje inaczej.

## 8. Sposób prowadzenia prac

Dla każdego etapu:
1. Sprawdź repozytorium, branch, ostatnie commity, otwarte PR-y, workflow i stronę live.
2. Porównaj stan faktyczny z tym dokumentem i zgłoś rozbieżności.
3. Przygotuj krótki plan i wskaż ryzyka.
4. Wdrażaj małe zmiany, zachowując istniejące funkcje i dane.
5. Uruchom dostępne testy automatyczne.
6. Poproś użytkownika o test manualny tam, gdzie potrzebny jest prawdziwy telefon/przeglądarka.
7. Nie scalaj PR bez zgody użytkownika.
8. Po zatwierdzeniu zaktualizuj README, changelog lub dokumentację właściwego projektu.
9. Zaktualizuj ten plik po istotnej zmianie: status, commit/PR, testy, decyzje i następny krok.

## 9. Instrukcja odzyskania kontekstu w nowej rozmowie

Gdy użytkownik napisze, że kontynuujemy projekty lub utracił historię:
- zacznij od tego pliku;
- sprawdź aktualny stan GitHub i live stron, nie polegaj wyłącznie na zapisanym statusie;
- zachowaj wszystkie zasady z sekcji 2;
- nie pytaj ponownie o decyzje, które są już tu zapisane;
- przedstaw krótko aktualny stan, rozbieżności i jeden najbardziej sensowny następny krok;
- przed pracą w prywatnym repozytorium lub publikacją prywatnych informacji uzyskaj jasne upoważnienie i przestrzegaj zasady public-only dla portfolio.

## 10. Najbliższe kroki

1. Dokończyć testy PWA 1.1 Odkrywam-Przyszłość (Android/Chrome, w tym zachowanie offline i linków źródłowych), sprawdzić workflow i PR #2; merge tylko po zgodzie użytkownika.
2. Rozpocząć projekt katalogu Markucjusz App Hub wewnątrz Project Lab.
3. Następnie przygotować HomeFit Tracker jako PWA, bez naruszania historii i zapisów.
4. Kontynuować PWA dla Kronik Cienia, a potem FlowOptima SIM.
5. Personal Organizer pozostawić na końcu, po bezpiecznym rozdzieleniu wersji publicznej i prywatnej.

---
Ten dokument jest roboczym źródłem ciągłości, a nie zastępstwem dla repozytoriów, testów i aktualnego stanu GitHub. Po każdej większej decyzji lub zakończonym etapie aktualizuj go.

## 11. Protokół żywego backupu — zasada stała

Ten dokument jest obowiązkowym punktem kontrolnym przy dalszej pracy nad portfolio i projektami.

- **Po każdej istotnej sesji pracy** zaktualizuj ten plik przed zakończeniem: wykonane zmiany, repozytorium i branch, commit lub PR (jeśli dotyczy), status testów, decyzje użytkownika, otwarte problemy i najbliższy krok.
- **Po każdej nowej decyzji użytkownika** zapisz ją w odpowiedniej sekcji, szczególnie jeśli zmienia zakres, kolejność, wygląd, prywatność lub kompatybilność.
- **Po zamknięciu etapu** oznacz poprzedni etap jako zakończony dopiero po potwierdzeniu wymaganych testów; odróżniaj test automatyczny od testu użytkownika.
- **Przed rozpoczęciem nowego zadania po przerwie** odczytaj ten plik i sprawdź bieżący stan repozytoriów/PR. Nie zakładaj, że zapisany status nadal jest aktualny.
- Nie zapisuj sekretów, tokenów, danych logowania, prywatnych danych ani szczegółów prywatnych repozytoriów.
- Jeśli praca nie zmieniła stanu, nie twórz sztucznego wpisu — pozostaw dokument bez zmian.
- W razie większej reorganizacji portfolio aktualizuj też README i właściwe dokumenty projektowe, ale ten plik pozostaje centralnym indeksem ciągłości.

**Zasada odzyskiwania:** w nowej rozmowie użytkownik może wkleić link do tego pliku i napisać „kontynuuj według backupu”. Wtedy odczytaj dokument, zweryfikuj GitHub i przejdź do najbliższego uzgodnionego kroku bez ponownego ustalania zapisanych decyzji.


## 12. Decyzja z 2026-12-15 — kolejność PWA i App Hub

Użytkownik zatwierdził kolejność prac:
1. Dokończyć Odkrywam-Przyszłość PWA 1.1.
2. Następnie rozpocząć Markucjusz App Hub wewnątrz istniejącego Project Lab (repozytorium `Project-Hub`), bez tworzenia nowego repozytorium.

### Stan audytu Odkrywam-Przyszłość PWA 1.1
- PR: https://github.com/Markucjusz/Odkrywam-Przyszlosc/pull/2 — nadal otwarty, nie scalony; ostatni odczyt stanu: `open`, `mergeable=true`.
- Branch: `pwa-1.1-hardening`.
- Ostatni head SHA widziany podczas audytu: `f6fc155ce8bdc935cd24964902d541fb0828b68d`.
- Workflow `PWA validation`, run `49560390920`, zakończony `success`; job `validate-pwa` i wszystkie jego kroki zakończone sukcesem.
- Sprawdzono implementację blokady zewnętrznych linków offline w `assets/js/app.js`: obsługa linku w podglądzie artykułu, karcie wyróżnionej, kartach listy i odnośniku NASA korzysta z `guardExternalSource`.
- Service Worker: cache shell z wersjonowaniem, sieć-najpierw dla danych newsów/APOD i fallback strony startowej; manifest `manifest.json` zawiera nazwę, scope, tryb standalone i ikony SVG.
- Użytkownik wcześniej potwierdził działanie instalacji/uruchomienia na Androidzie i Chrome desktop. Potwierdził również, że zapisane artykuły są dostępne offline w aplikacji, ale oryginalna witryna wydawcy wymaga internetu.
- **Do potwierdzenia przez użytkownika:** ponowny test offline po ostatnich poprawkach — kliknięcie linku do źródła ma pozostać w aplikacji i pokazać komunikat o wymaganym internecie. Nie oznaczać jako zaliczonego przed potwierdzeniem.
- Po teście sprawdzić ponownie PR/workflow, przedstawić podsumowanie i poprosić użytkownika o osobną zgodę na merge. Nie scalać PR bez zgody.

### Zakres App Hub po zamknięciu PWA 1.1
- App Hub będzie częścią Project Lab i zachowa dotychczasowy styl oraz PL/EN.
- Sekcje/funkcje: katalog aplikacji, instrukcje instalacji PWA, bezpośrednie uruchamianie, publiczne eksperymenty i historia aktualizacji.
- Karty aplikacji: ikona, opis, status, wersja, link uruchomienia oraz informacja instalacyjna, jeśli PWA.
- Bezwzględna reguła: prezentować wyłącznie publiczne projekty; nie ujawniać prywatnych repozytoriów ani danych. Personal Organizer nie trafia do publicznego App Hub, dopóki nie zostanie osobno zatwierdzony bezpieczny zakres publiczny.


## 13. Potwierdzenie instalacji Android — 2026-12-15

Użytkownik wyjaśnił, że opcja instalacji PWA na Androidzie w Chrome była dostępna w innym miejscu menu niż pasek adresu. Po odnalezieniu jej potwierdził: **„działa wszystko”**.

- Problem z pozornym brakiem opcji instalacji nie był błędem aplikacji ani manifestu — użytkownik po prostu szukał opcji w innym miejscu interfejsu Chrome.
- Instalacja PWA na Androidzie/Chrome jest potwierdzona przez użytkownika.
- Wcześniejsze potwierdzenie działania na komputerze pozostaje aktualne.
- Nie wprowadzaj zmian w ikonach/manifestach wyłącznie z powodu wcześniejszego nieporozumienia dotyczącego lokalizacji opcji instalacji.
- Nadal warto wykonać końcowy test offline po ostatnich poprawkach guardów linków zewnętrznych. Po tym sprawdzić aktualny PR i workflow, a następnie poprosić użytkownika o zgodę na merge.


## 14. Końcowy test offline — potwierdzenie użytkownika (2026-12-15)

Użytkownik potwierdził: **„offline działa”** po ostatnich poprawkach PWA 1.1.

- Test manualny trybu offline po poprawkach został zaliczony przez użytkownika.
- Wcześniej potwierdzono również instalację na Androidzie w Chrome (opcja instalacji była w innym miejscu menu niż pasek adresu) oraz działanie na komputerze.
- Aktualny PR #2: otwarty, nie scalony, mergeable=true; branch pwa-1.1-hardening, head SHA f6fc155ce8bdc935cd24964902d541fb0828b68d.
- Workflow PWA validation dla tego head SHA: run 49560390920, status completed, conclusion success.
- Zestaw testów wymaganych przed merge jest więc potwierdzony: instalacja Android/Chrome, działanie desktopowe, zapisane artykuły offline w aplikacji oraz poprawione zachowanie offline dla linków zewnętrznych (ostatni test potwierdzony przez użytkownika).
- **Następny krok: uzyskać wyraźną zgodę użytkownika na scalenie PR #2. Nie scalaj bez tej zgody.** Po merge sprawdzić wdrożenie GitHub Pages i rozpocząć App Hub w Project Lab zgodnie z zatwierdzoną kolejnością.


## 15. Scalenie Odkrywam-Przyszłość PWA 1.1 — 2026-12-15

Użytkownik wyraźnie zatwierdził scalenie PR #2. Operacja zakończyła się sukcesem.

- Repozytorium: Markucjusz/Odkrywam-Przyszlosc
- PR: https://github.com/Markucjusz/Odkrywam-Przyszlosc/pull/2
- Tytuł: PWA 1.1 — wzmocnienie instalacji i trybu offline
- Metoda: squash
- Status po operacji: closed, merged=true.
- Merge commit SHA: 5cbd42ea1b09e68aa4d2a6b0aee2ac1517cbcfd9.
- Zweryfikowano przez ponowny odczyt PR: GitHub potwierdza merged=true i datę scalenia 2026-12-15.
- Testy użytkownika przed scaleniem: instalacja Android/Chrome, działanie desktopowe i tryb offline — potwierdzone.
- Workflow walidacyjny PR dla head SHA f6fc155ce8bdc935cd24964902d541fb0828b68d: run 49560390920, conclusion success.
- Nie znaleziono w odczycie workflow uruchomienia push dla merge commit SHA; nie należy twierdzić, że osobny workflow po merge przeszedł.
- Weryfikacja live URL przez narzędzie przeglądania nie powiodła się z powodu niedostępności strony w tym narzędziu. W razie potrzeby poproś użytkownika o odświeżenie aplikacji i potwierdzenie wdrożenia; nie zakładaj jeszcze niezależnie zweryfikowanego deployu.
- **Etap PWA 1.1 uznajemy za scalony i testy funkcjonalne za potwierdzone.** Ostatni krok operacyjny to potwierdzenie aktualnej wersji na GitHub Pages (może wymagać chwili na publikację).
- Następny etap zgodnie z decyzją użytkownika: rozpocząć Markucjusz App Hub wewnątrz istniejącego repozytorium Project-Hub / Project Lab. Przed implementacją przeprowadzić audyt aktualnego repozytorium, branchy i struktury; zachować istniejące sekcje, styl PL/EN i regułę public-only. Nie tworzyć nowego repozytorium.


## 16. Markucjusz App Hub 1.0 — implementacja przygotowana do testów (2026-12-15)

Użytkownik potwierdził, że poprzedni etap Odkrywam-Przyszłość PWA działa, i zlecił wdrożenie kolejnego etapu: Markucjusz App Hub wewnątrz istniejącego Project Lab.

### Audyt przed implementacją
- Repozytorium: `Markucjusz/Project-Hub`, publiczne, domyślna gałąź `main`.
- Stack: statyczny HTML/CSS/JavaScript, bez frameworka.
- Audytowane pliki: `index.html`, `css/style.css`, `js/app.js`, `js/language.js`, `data/projects.js`, `data/roadmap.js`, `data/updates.js`, `data/ideas.js`, README.
- Na początku audytu nie było otwartych PR dla Project-Hub. Utworzono gałąź `app-hub-1.0` z `main`.
- Istniejący filtr projektów korzysta z jawnego `public:true`; nowy App Hub otrzymał osobną allowlistę w `data/apps.js`.

### Zakres przygotowanej implementacji
- Dodano sekcję App Hub i link w głównej nawigacji.
- Dodano osobny katalog danych `data/apps.js` i moduł renderujący `js/app-hub.js`.
- Dodano filtry: wszystkie, aplikacje, PWA, eksperymenty.
- Karty pokazują opis, status, etykietę wersji, dostępność PWA oraz bezpośrednie linki uruchomienia i repozytorium.
- Dodano ogólne instrukcje instalacji PWA z zastrzeżeniem, że możliwości zależą od przeglądarki/urządzenia i nie oznaczają pełnej pracy offline.
- Dodano tłumaczenia PL/EN i responsywne style.
- Zaktualizowano README i Development Log.
- Katalog zawiera wyłącznie jawnie wymienione publiczne pozycje: Odkrywam Przyszłość, HomeFit Tracker, Kroniki Cienia, FlowOptima SIM oraz publiczną demonstrację Kroniki Cienia Portal.
- Personal Organizer celowo pominięty. Nie skanowano ani nie ujawniono żadnych prywatnych repozytoriów.

### Pull Request i testy
- PR: https://github.com/Markucjusz/Project-Hub/pull/1
- Tytuł: `Markucjusz App Hub 1.0 — public app catalogue`
- Branch: `app-hub-1.0` → `main`
- Head SHA przy utworzeniu PR: `f1749be87447c1c0cb6175da6b05931fb0aa83c4`.
- PR jest otwarty, nie scalony.
- Zmienione pliki: `README.md`, `css/style.css`, `data/apps.js`, `data/updates.js`, `index.html`, `js/app-hub.js`, `js/language.js`.
- Nie znaleziono workflow run dla head SHA w evencie pull_request w chwili kontroli. Nie deklarować testów CI jako zaliczonych.
- Kod i pliki zostały ponownie odczytane z gałęzi PR; kontrola źródła nie zastępuje testu w przeglądarce.
- Nadal wymagane: sprawdzenie statusu PR/CI, test manualny desktop/mobile, przełączanie PL/EN, filtrów, linków Uruchom/GitHub, responsywności i zachowania dotychczasowych sekcji.
- Nie scalaj PR bez wyraźnej zgody użytkownika.

### Najbliższy krok
Poprosić użytkownika o otwarcie podglądu PR/strony z gałęzi i wykonanie krótkiego testu wizualno-funkcjonalnego. Po poprawkach i potwierdzeniu testów przedstawić podsumowanie i osobno poprosić o zgodę na merge. Po merge sprawdzić publikację GitHub Pages i zaktualizować ten backup.


### Uzupełnienie po teście użytkownika — App Hub 1.0 (2026-12-15, 16:51)
- Użytkownik potwierdził: „działa dalej” — ręczny test bieżącej wersji App Hub zakończony pozytywnie.
- PR #1 nadal otwarty, `mergeable=true`, `merged=false`; head SHA bez zmian: `f1749be87447c1c0cb6175da6b05931fb0aa83c4`.
- Ponowne sprawdzenie workflow runs dla eventów `pull_request` i `push` na tym SHA zwróciło pustą listę. Brak potwierdzonego wyniku CI; nie oznaczać kontroli automatycznych jako zaliczonych.
- Kolejny krok: uzyskać wyraźną zgodę użytkownika na merge PR #1 (preferowana metoda squash). Po scaleniu sprawdzić publikację Pages i zaktualizować backup.


### App Hub 1.0 — scalony do main (2026-12-15)
- Użytkownik wyraźnie zatwierdził merge PR #1.
- PR #1 scalony pomyślnie metodą squash.
- Merge commit: `b4994745aa325534a4730effe732cc1a8cd3b7b4`.
- Gałąź docelowa: `main`; App Hub 1.0 znajduje się już w głównej gałęzi.
- Potwierdzono odczytem `index.html` z `main`, że sekcja App Hub i skrypty `data/apps.js` oraz `js/app-hub.js` są obecne.
- Użytkownik wcześniej potwierdził ręczny test funkcjonalny App Hub jako działający.
- Nie znaleziono workflow run dla eventu `push` na merge SHA. Nie deklarować CI jako zaliczonego.
- Publikacja GitHub Pages po merge nie została jeszcze niezależnie zweryfikowana. Użytkownik powinien odświeżyć stronę https://markucjusz.github.io/Project-Hub/ (najlepiej twarde odświeżenie / Ctrl+F5) i potwierdzić, że App Hub jest widoczny w wersji publicznej.
- Następny krok: potwierdzenie wdrożenia live. Potem aktualizacja App Hub/Project Lab w razie potrzeby i wybór kolejnego etapu według roadmapy; nie dodawać prywatnych repozytoriów.


## 17. HomeFit Tracker 0.3 — PWA i rozwój historii (2026-12-17)

Repozytorium: https://github.com/Markucjusz/HomeFit-Tracker  
Live: https://markucjusz.github.io/HomeFit-Tracker/  
PR: https://github.com/Markucjusz/HomeFit-Tracker/pull/1  
Branch PR: `homefit-0.2-history-progress` → `main`  
Head SHA po przygotowaniu PWA: `e1dca3b88b081d674bf9342c047358c1aa6d697c`

### Zakres przygotowany
- Zintegrowano istniejącą aktualizację 0.2 (historia, czas trwania, statystyki, wykres 8 tygodni i porównanie progresu) z PWA 1.0.
- Dodano `manifest.json`, `sw.js`, `js/pwa.js`, ikony SVG 192/512, wskaźnik online/offline i przycisk instalacji.
- Service Worker precache'uje powłokę aplikacji i bazę ćwiczeń; nawigacja ma fallback do `index.html`.
- README opisuje PWA i ograniczenia lokalnego przechowywania danych.
- Zachowano dotychczasowe klucze Local Storage: `homefit-workout-draft`, `homefit-saved-workouts`, `homefit-workout-history`.
- Dane treningowe nadal pozostają lokalne; nie dodano synchronizacji ani wysyłania ich na serwer.

### Stan GitHub i testów
- Wykryto istniejący PR #1 w wersji draft; zamiast tworzyć duplikat, zachowano ten PR i poszerzono jego zakres do wersji 0.3.
- PR #1 pozostaje otwarty i draft, `mergeable=true`, `merged=false`; head SHA `e1dca3b88b081d674bf9342c047358c1aa6d697c`.
- Zmienione pliki: README.md, css/style.css, icons/homefit-192.svg, icons/homefit-512.svg, index.html, js/app.js (zawartość 0.2), js/pwa.js, manifest.json, sw.js.
- Nie znaleziono workflow run dla head SHA w evencie pull_request. Nie deklarować CI jako zaliczonego.
- Kod i pliki zostały odczytane z gałęzi PR, ale nie wykonano jeszcze pełnych testów w przeglądarce ani na telefonie.
- Nie scalaj PR bez wyraźnej zgody użytkownika.

### Testy manualne wymagane przed merge
1. Otworzyć podgląd PR na desktopie i telefonie.
2. Sprawdzić istniejące plany, draft oraz historię sprzed aktualizacji — nic nie może zniknąć.
3. Utworzyć, zapisać, uruchomić i zakończyć trening; sprawdzić czas trwania i statystyki.
4. Sprawdzić bibliotekę ćwiczeń, filtry, nawigację, timer i responsywność.
5. Zainstalować PWA na Androidzie/Chrome i desktopie, jeśli przeglądarka udostępnia instalację.
6. Po pierwszym uruchomieniu online przełączyć urządzenie w tryb offline i sprawdzić otwieranie aplikacji oraz bazy ćwiczeń.

### Następny krok
Przekazać użytkownikowi link do PR #1 i poprosić o testy manualne. Naprawić ewentualne regresje, ponownie sprawdzić CI i stan PR, a następnie poprosić osobno o zgodę na merge. Po scaleniu sprawdzić GitHub Pages i aktualizować Project Lab/App Hub, że HomeFit jest PWA dopiero po potwierdzonym wdrożeniu.


## 18. HomeFit Tracker 0.3 — zabezpieczenie danych i testy zgodności (2026-12-17)

Repo: https://github.com/Markucjusz/HomeFit-Tracker  
Live (gałąź main): https://markucjusz.github.io/HomeFit-Tracker/  
PR draft: https://github.com/Markucjusz/HomeFit-Tracker/pull/1  
Branch: `homefit-0.2-history-progress` → `main`  
Aktualny head SHA: `a8d8fc166b3e634fdf43bdb19e4a4da37d58ce40`

### Istotne rozróżnienie środowisk
- Użytkownik testował publiczny GitHub Pages (main), a nie podgląd zmian z PR.
- PR #1 jest nadal otwarty i draft, `merged=false`; zmiany 0.3 i zabezpieczenia danych nie są jeszcze na live.
- Potwierdzono, że `main` nadal wskazuje starszy plik `js/app.js`; branch PR zawiera zmiany.
- W historii Actions widoczne są udane wdrożenia Pages dla starszych commitów, ale nie dla aktualnego head PR. Nie traktować tego jako testu zmian 0.3.

### Zmiany zabezpieczające na branchu PR
- Dodano wspólny odczyt kolekcji JSON z Local Storage i walidację, że kolekcja jest tablicą.
- Przed migracją formatu zapisywana jest pierwsza surowa kopia kolekcji z kluczem `-backup-v1`.
- Jeśli rekord planu lub historii ma nierozpoznany format, aplikacja nie zapisuje po cichu przefiltrowanej kolekcji z powrotem do Local Storage.
- Zapisy planów i historii są blokowane, gdy odczyt/migracja nie są bezpieczne.
- Normalizator historii odrzuca błędne elementy zamiast pomijać je i prezentować niepełny rekord.
- Normalizator planów analogicznie nie akceptuje częściowo błędnych list ćwiczeń.
- README uzupełniono o zasady przechowywania i ochrony danych.
- Commity wprowadzające zabezpieczenia: `791bc710`, `5c934960`, `a8d8fc16`; dokumentacja: `7dbe224f`.

### Ograniczenia i wymagane testy
- Nie wykonano jeszcze testów w prawdziwej przeglądarce ani automatycznych testów jednostkowych dla migracji.
- Przed merge trzeba przetestować: poprawne plany, poprawną historię, nieprawidłowy JSON, błędny rekord, kopię surowych danych, blokadę zapisu, ponowne uruchomienie, PWA online/offline i instalację.
- Nie scalać PR bez wyraźnej zgody użytkownika.
- Po testach użytkownika i ewentualnych poprawkach dopiero poprosić o zgodę na merge. Następnie sprawdzić publikację Pages i potwierdzić aktualną wersję na live.


## 19. HomeFit Tracker 0.3 — automatyczne testy ochrony danych (2026-12-17)

Repo: https://github.com/Markucjusz/HomeFit-Tracker  
PR: https://github.com/Markucjusz/HomeFit-Tracker/pull/1  
Branch: `homefit-0.2-history-progress` → `main`  
Head SHA po ostatniej aktualizacji README: `187667238877959089ff1b632d44051b7a06038d`

### Wydzielony, testowalny moduł Local Storage
- Dodano `js/storage.js` jako wspólny moduł odczytu, backupu i zapisu kolekcji.
- `js/app.js` korzysta teraz z tego modułu dla planów i historii.
- Dodano skrypt modułu do `index.html` przed `app.js`.
- Service Worker otrzymał cache shell v2 i precache `js/storage.js`, aby nowy moduł działał także offline.
- Zapis kolekcji respektuje flagę bezpieczeństwa i nie nadpisuje danych, gdy kolekcja zawiera nierozpoznane rekordy lub kopia przed migracją nie powiodła się.

### Testy automatyczne
- Dodano `tests/storage/storage.test.js` i `npm test` (Node.js built-in test runner).
- 8 przypadków: brak danych, poprawna kolekcja, migracja z backupem, nieznane rekordy i blokada zapisu, błędny JSON, nieprawidłowy kształt danych, zachowanie pierwszej kopii, błąd zapisu/quota.
- Dodano workflow `.github/workflows/storage-tests.yml` uruchamiany dla pull requestów do main oraz push do main/gałęzi roboczej.
- Potwierdzony wynik workflow dla aktualnego head SHA `187667238877959089ff1b632d44051b7a06038d`: event `pull_request`, status completed, conclusion success. Run #12.
- Wcześniejszy head SHA `a16200db415bde564b941c35db942edc48de6a27` również przeszedł workflow dla push i pull_request.

### Stan i następne kroki
- PR #1 nadal draft, otwarty, niescalony.
- Nie wykonano jeszcze manualnych testów pełnej aplikacji w przeglądarce ani instalowanej PWA.
- W szczególności sprawdzić zapis/odczyt planu, zakończenie treningu i zapis historii, odświeżenie, uruchomienie offline oraz aktualizację Service Workera.
- Nie scalać PR bez osobnej, wyraźnej zgody użytkownika.
- Po testach manualnych i ewentualnych poprawkach ponownie sprawdzić Actions, następnie poprosić użytkownika o decyzję dotyczącą merge.


## 20. HomeFit Tracker — zatwierdzona kolejność dalszego rozwoju (2026-12-18)

Użytkownik zatwierdził poniższą kolejność prac. Jest to plan realizacji na przyszłość; samo zapisanie roadmapy nie oznacza, że te funkcje zostały już wdrożone.

### Kolejność etapów

1. **Dokończenie HomeFit Tracker 0.3 — PWA i ikony**
   - Dodać ikony PNG 192×192 i 512×512 jako fallback kompatybilności, zachowując spójny projekt graficzny.
   - Zaktualizować manifest, precache Service Workera i dokumentację.
   - Ponownie sprawdzić workflow oraz kompletność plików.
   - Przeprowadzić testy manualne PWA na urządzeniu i GitHub Pages.
   - PR #1 pozostaje otwarty, draft i niescalony; nie scalać bez osobnej, wyraźnej zgody użytkownika.

2. **HomeFit Tracker 0.3.1 — kopia zapasowa danych pod kontrolą użytkownika**
   - Eksport planów i historii do pliku JSON.
   - Import kopii na tym samym lub innym urządzeniu.
   - Potwierdzenie i zabezpieczenie przed przypadkowym nadpisaniem danych.
   - Informacja o dacie ostatniej kopii.
   - Dane nadal lokalne; nie dodawać synchronizacji chmurowej bez osobnej decyzji.

3. **HomeFit Tracker 0.3.2 — historia i statystyki**
   - Liczba treningów w tygodniu i miesiącu.
   - Łączny czas ćwiczeń.
   - Liczba wykonanych serii i powtórzeń.
   - Wykres regularności oraz porównanie bieżącego i poprzedniego miesiąca.
   - Rozwijać istniejącą historię/statystyki, bez niepotrzebnego dublowania modułów.

4. **HomeFit Tracker 0.3.3 — wygodniejszy przebieg treningu**
   - Czytelne rozpoczęcie i zakończenie treningu.
   - Automatyczne zapisywanie postępu w trakcie treningu.
   - Licznik przerw między seriami.
   - Możliwość poprawienia liczby powtórzeń/serii.
   - Wyraźne oznaczenie wykonanych ćwiczeń.

5. **HomeFit Tracker 0.4 — Exercise Visual Guide**
   - Małe ilustracje przy ćwiczeniach oraz większy podgląd po wybraniu ćwiczenia.
   - Dwie fazy ruchu: pozycja początkowa i końcowa.
   - Krótki opis techniki i najczęstsze błędy.
   - Spójny styl: nowoczesny podręcznik fitness, realistyczna uproszczona sylwetka, czytelne detale, bez kreskówkowej stylistyki.
   - Ilustracje przechowywane lokalnie i dostępne offline.
   - Zacząć od najważniejszych ćwiczeń z istniejącej biblioteki; nie obciążać niepotrzebnie ekranu treningu.

6. **Późniejszy etap — rozbudowa planów treningowych**
   - Kopiowanie istniejących planów.
   - Zmiana kolejności ćwiczeń.
   - Przypisywanie ćwiczeń do konkretnych dni.
   - Oznaczanie dni treningowych i regeneracyjnych.
   - Tworzenie kolejnego planu na podstawie poprzedniego.

### Zasady realizacji
- Trzymać się powyższej kolejności; nie rozpoczynać późniejszych etapów, zanim wcześniejsze nie zostaną zakończone i zweryfikowane.
- Priorytet: bezpieczeństwo danych, prostota, szybkość działania i użyteczność offline.
- Zachować dotychczasowy wygląd, działające funkcje i kompatybilność zapisów.
- Po każdym istotnym etapie aktualizować README/dokumentację HomeFit oraz ten centralny backup.
- Oddzielać implementację, testy automatyczne, testy manualne użytkownika i wdrożenie live.
- Nie scalać PR ani nie publikować zmian bez wymaganej wyraźnej zgody użytkownika.

### Najbliższy krok
Wrócić do aktualnego PR HomeFit Tracker 0.3, zweryfikować jego bieżący stan na GitHub i dokończyć etap ikon PNG oraz testów PWA. Dopiero po zamknięciu 0.3 przejść do eksportu/importu kopii danych (0.3.1).



## 21. HomeFit Tracker 0.3 — ikony PNG i aktualizacja PWA (2026-12-18)

Repo: https://github.com/Markucjusz/HomeFit-Tracker  
PR: https://github.com/Markucjusz/HomeFit-Tracker/pull/1  
Branch: `homefit-0.2-history-progress` → `main`  
Ostatni zweryfikowany head SHA: `c05d912f610d361e3c8928f6de14d9a7976b30d7`

### Wykonane zmiany na branchu PR
- Przygotowano minimalistyczne ikony aplikacji PNG: `icons/homefit-192.png` (192×192) i `icons/homefit-512.png` (512×512).
- Zachowano dotychczasowe ikony SVG jako dodatkowe warianty/fallback.
- Zaktualizowano `manifest.json`: PNG są pierwszymi wpisami ikon, z właściwymi rozmiarami i typem `image/png`.
- Zaktualizowano `sw.js`: cache shell otrzymał wersję `homefit-shell-v3`; precache obejmuje oba PNG i istniejące SVG.
- Zaktualizowano README: opis PWA, ikon, wymagań HTTPS/localhost i uruchomienia offline po pierwszym poprawnym załadowaniu online.
- Zweryfikowano drzewo GitHub dla head SHA: oba PNG istnieją w repozytorium i mają oczekiwane rozmiary/ścieżki.
- PR #1 nadal otwarty i draft, nie scalony. Nie wykonano merge.

### Automatyczne testy
- Workflow push dla head SHA `c05d912f610d361e3c8928f6de14d9a7976b30d7`: run #27, zakończony `success`.
- Workflow pull_request dla tego samego SHA: run #28, w chwili zapisu backupu był `in_progress`; nie oznaczać go jeszcze jako zaliczonego.
- Workflow runy dla poprzedniego head SHA `164df8f10a71eabcf87c07baa35ab7e9cf2e4948`: push #25 i pull_request #26 zakończone `success`.
- Testy dotyczą modułu ochrony Local Storage; nie zastępują manualnego testu całej aplikacji ani PWA.

### Co jeszcze jest potrzebne, aby zamknąć 0.3
1. Sprawdzić zakończenie workflow pull_request #28 dla aktualnego head SHA.
2. Przeprowadzić manualny test na GitHub Pages po scaleniu: otwarcie online, rejestracja/aktywacja Service Workera, instalacja, ponowne uruchomienie offline, dostępność powłoki aplikacji i bazy ćwiczeń.
3. Przetestować zachowanie zapisów planów/historii po odświeżeniu i ponownym uruchomieniu aplikacji.
4. Przed scaleniem uzyskać od użytkownika osobną, wyraźną zgodę. PR pozostaje niescalony.
5. Po merge sprawdzić publikację Pages i poprosić użytkownika o potwierdzenie testu na jego urządzeniu.

### Następny etap po zamknięciu 0.3
Zgodnie z zaakceptowaną roadmapą przejść do HomeFit Tracker 0.3.1: eksport/import kopii danych JSON, potwierdzenie przed nadpisaniem i informacja o dacie ostatniej kopii. Nie rozpoczynać 0.3.1 przed zamknięciem i weryfikacją 0.3.


### Uzupełnienie weryfikacji 0.3 — 2026-12-18
- Workflow dla head SHA `c05d912f610d361e3c8928f6de14d9a7976b30d7` zakończyły się sukcesem: push #27 i pull_request #28.
- Wykonano dodatkowy przegląd `index.html`: usunięto powielony link do Project Lab, dopasowano kolor motywu strony do manifestu i wskazano favicon PNG.
- Aktualny head PR po tej poprawce: `a8cef01eddcf2855af6846ed39368262ea96fd76`.
- Po poprawce uruchomiły się nowe workflow: push #29 i pull_request #30; w chwili aktualizacji backupu oba miały status `queued`, więc ich wyniku jeszcze nie potwierdzono.
- Potwierdzono w drzewie GitHub obecność obu plików PNG oraz wpisy PNG w manifeście i precache Service Workera.
- PR #1 nadal otwarty, Draft i niescalony.


## 22. HomeFit Tracker 0.3 — testy manualne użytkownika zakończone (2026-12-18)

Użytkownik potwierdził zaliczenie wszystkich pięciu testów manualnych dla bieżącego środowiska testowego:

1. **Zapis planu:** utworzenie i zapis planu testowego, odświeżenie strony i ponowne otwarcie — OK.
2. **Historia treningów:** ukończenie treningu, zapis w historii i zachowanie wpisu po odświeżeniu — OK.
3. **PWA/offline:** instalacja aplikacji i uruchamianie/działanie bez internetu — OK.
4. **Ponowne uruchomienie/aktualizacja:** po powrocie do sieci i ponownym uruchomieniu plan oraz historia pozostały dostępne — OK.
5. **Test kopii/ochrony danych:** użytkownik potwierdził wykonanie etapu 5 — OK.

### Aktualny stan GitHub — ponowna weryfikacja 2026-12-18
- Repo: `Markucjusz/HomeFit-Tracker`.
- PR #1: https://github.com/Markucjusz/HomeFit-Tracker/pull/1
- Branch: `homefit-0.2-history-progress` → `main`.
- Head SHA: `a8cef01eddcf2855af6846ed39368262ea96fd76`.
- PR nadal `open`, `draft=true`, `merged=false`, `mergeable=true`; nie wykonano merge.
- GitHub Actions dla aktualnego head SHA: workflow `HomeFit data safety tests`, pull_request run #30 — `success`; push run #29 — `success`.
- Automatyczne testy obejmują 8 przypadków regresyjnych modułu Local Storage.
- Testy manualne użytkownika oraz automatyczne testy ochrony danych są potwierdzone. Nie oznacza to jeszcze, że PR został scalony ani że zmiany 0.3 są opublikowane na GitHub Pages — branch PR jest oddzielony od `main`.

### Decyzja / następny krok
- Etap HomeFit Tracker 0.3 uznajemy za przetestowany na podstawie potwierdzeń użytkownika i zielonych workflow.
- PR #1 pozostaje otwarty i niescalony. **Przed merge należy uzyskać osobną, wyraźną zgodę użytkownika.**
- Po ewentualnym merge sprawdzić publikację GitHub Pages i poprosić użytkownika o potwierdzenie wersji live.
- Dopiero po zamknięciu 0.3 rozpocząć 0.3.1: eksport/import kopii danych JSON, potwierdzenie przed nadpisaniem i informacja o dacie ostatniej kopii.


## 23. HomeFit Tracker 0.3 — PR #1 scalony (2026-12-18)

- Użytkownik wyraźnie zatwierdził scalenie PR #1.
- PR: https://github.com/Markucjusz/HomeFit-Tracker/pull/1
- Metoda: **Squash and merge**.
- GitHub początkowo odmówił merge, ponieważ PR był w trybie Draft. PR został oznaczony jako Ready for review, a następnie scalony.
- Potwierdzony wynik merge: `merged=true`, PR `state=closed`.
- Merge commit SHA: `31f337c768b7ca069ed5422caf00059aadeded95`.
- Head SHA scalonego PR: `a8cef01eddcf2855af6846ed39368262ea96fd76`.
- PR zawiera 38 commitów, 15 zmienionych plików; zmiany obejmują HomeFit Tracker 0.3, PWA, historię/statystyki i ochronę danych.
- Testy manualne użytkownika 1–5: OK. GitHub Actions dla head SHA: pull_request run #30 — success; push run #29 — success.
- **Nie potwierdzono jeszcze niezależnie publikacji GitHub Pages po merge.** Nie deklarować wdrożenia live jako zakończonego, dopóki nie sprawdzimy statusu Pages i użytkownik nie potwierdzi wersji na stronie.
- Następny krok: zweryfikować wdrożenie https://markucjusz.github.io/HomeFit-Tracker/ i poprosić użytkownika o odświeżenie/uruchomienie aplikacji oraz sprawdzenie, czy widzi wersję 0.3. Po potwierdzeniu przejść do etapu 0.3.1 — eksport/import kopii JSON z potwierdzeniem nadpisania i datą ostatniej kopii.
- Zachować zasadę: dane są lokalne dla przeglądarki/profilu; eksport/import ma dać użytkownikowi przenośną kopię bez wprowadzania synchronizacji chmurowej.


## 24. HomeFit Tracker 0.3.1 — PR kopii zapasowej JSON otwarty (2026-12-18)

- Po potwierdzeniu przez użytkownika, że HomeFit Tracker 0.3 działa na GitHub Pages, rozpoczęto etap 0.3.1 zgodnie z roadmapą.
- Repo: https://github.com/Markucjusz/HomeFit-Tracker
- Branch: `homefit-0.3.1-data-backup`, utworzony z `main` po merge 0.3.
- PR #2: https://github.com/Markucjusz/HomeFit-Tracker/pull/2
- Tytuł: `HomeFit Tracker 0.3.1 — kopia zapasowa JSON`.
- PR #2 jest otwarty jako Draft; nie scalony. Head SHA przy utworzeniu: `89647e373dc8c699d1161185400b9e62143e7617`.
- Zmodyfikowano 7 plików: `js/storage.js`, `js/app.js`, `index.html`, `css/style.css`, `sw.js`, `README.md`, `tests/storage/storage.test.js`.

### Zakres przygotowany na branchu PR
- Eksportuje do JSON wersję roboczą, zapisane plany i historię treningów.
- Import sprawdza aplikację, wersję formatu, strukturę JSON i normalizuje/odrzuca nieprawidłowe rekordy przed zapisaniem.
- Przed importem pokazuje potwierdzenie, informuje o liczbie planów i wpisów historii.
- Przed nadpisaniem tworzy lokalne kopie dotychczasowych wartości Local Storage; przy błędzie zapisu próbuje przywrócić poprzednie dane.
- Wyświetla datę ostatniego eksportu lokalnie w danej przeglądarce.
- Nie dodano chmury ani synchronizacji; plik kopii jest pobierany przez użytkownika.
- Dodano panel w sekcji Postępy i historię, responsywne style, dokumentację README i podniesiono cache Service Workera do `homefit-shell-v4`.
- Poprawiono `js/storage.js`, by zwracał oryginalny surowy tekst kolekcji jako `raw`, potrzebny istniejącemu mechanizmowi backupu migracji; dodano test tej właściwości.

### Weryfikacja i ograniczenia
- PR utworzony jako Draft; nie scalono i nie wdrożono na live.
- Próba pobrania workflow runs dla head SHA `89647e373dc8c699d1161185400b9e62143e7617` w evencie pull_request zwróciła pustą listę. Nie ma jeszcze potwierdzonego wyniku CI dla PR #2.
- Workflow `.github/workflows/storage-tests.yml` ma trigger push tylko dla `main` i starej gałęzi `homefit-0.2-history-progress`; pull_request do `main` powinien uruchamiać workflow, ale wynik dla PR #2 wymaga ponownego sprawdzenia. Rozważyć dopisanie nowej gałęzi do listy push, jeśli potrzebne.
- Nie wykonano jeszcze pełnych testów manualnych eksportu/importu w przeglądarce.
- Przed uznaniem etapu za gotowy należy przeprowadzić audyt kodu, testy automatyczne oraz testy manualne: eksport pliku, import do pustej/próbnej przeglądarki, odmowa importu, potwierdzenie zastąpienia, zachowanie danych po odświeżeniu i zachowanie danych po błędnym pliku.
- **Nie scalaj PR #2 bez osobnej, wyraźnej zgody użytkownika.**

### Następny krok
Przejrzeć PR #2 i poprawić ewentualne problemy, uzyskać zielone testy automatyczne, następnie poprosić użytkownika o test eksportu/importu na urządzeniu. Dopiero po potwierdzeniu testów przedstawić podsumowanie i poprosić o zgodę na merge.


### Aktualizacja weryfikacji PR #2 — 2026-12-18
- Użytkownik potwierdził: „Działa” po wdrożeniu i testowaniu funkcji kopii JSON.
- GitHub Actions dla PR #2, head SHA `89647e373dc8c699d1161185400b9e62143e7617`: pull_request run #32 — `success`.
- PR #2 jest teraz oznaczony jako Ready for review (`draft=false`), nadal `open`, `merged=false`, `mergeable=true`.
- Nie wykonano merge ani wdrożenia na main/live.
- Przed merge poprosić użytkownika o odrębną zgodę; po merge sprawdzić publikację Pages i potwierdzić wersję 0.3.1.


## 25. HomeFit Tracker 0.3.1 — PR #2 scalony (2026-12-18)

- Użytkownik wyraźnie zatwierdził merge PR #2.
- PR: https://github.com/Markucjusz/HomeFit-Tracker/pull/2
- Metoda: Squash and merge.
- Status potwierdzony: `state=closed`, `merged=true`.
- Merge commit SHA: `a1e206e629ec4e4b8889a34d6859196f9453a022`.
- PR zawierał 7 plików, 209 additions i 6 deletions.
- Testy manualne eksportu/importu: użytkownik potwierdził „Działa”.
- CI dla PR head SHA `89647e373dc8c699d1161185400b9e62143e7617`: pull_request run #32 success.
- Push workflow dla merge SHA `a1e206e629ec4e4b8889a34d6859196f9453a022`: run #33 w chwili sprawdzenia `queued`; nie deklarować jeszcze wyniku.
- Publikacja GitHub Pages 0.3.1 wymaga potwierdzenia po merge; użytkownik powinien odświeżyć live i sprawdzić panel kopii.
- Następny etap roadmapy: 0.3.2 — rozszerzenie historii/statystyk (treningi tydzień/miesiąc, łączny czas, serie/powtórzenia, regularność, porównanie miesięcy).
- Nie scalaj kolejnych PR bez odrębnej, wyraźnej zgody użytkownika.


## 26. Aktualizacja publicznych stron projektowych — HomeFit Tracker 0.3.1 (2026-12-18)

Użytkownik potwierdził działanie HomeFit Tracker 0.3.1 na GitHub Pages. Zaktualizowano publiczne informacje o projekcie w repozytorium Project Hub oraz repozytorium samej aplikacji.

### Project Lab / Project Hub — zmiany na main
Repo: https://github.com/Markucjusz/Project-Hub
- `data/apps.js`: HomeFit Tracker ma status Aktywna, wersję 0.3.1, `pwa:true`; opis podaje instalowalną PWA, offline po pierwszym załadowaniu oraz eksport/import JSON.
- `data/projects.js`: opis projektu, cel bieżący i następny krok zaktualizowane do 0.3.1 i planu 0.3.2.
- `data/roadmap.js`: etapy 0.3 i 0.3.1 oznaczone jako zakończone; 0.3.2 jako bieżący, następnie 0.3.3, 0.4 i 0.5.
- `data/updates.js`: dodano wpis PL/EN z datą 2026-12-18 opisujący wydanie 0.3.1 i potwierdzone testy.

### HomeFit Tracker — zmiany na main
Repo: https://github.com/Markucjusz/HomeFit-Tracker
- `index.html`: etykiety wersji zmienione z 0.3 na 0.3.1.
- `README.md`: aktualizacja nagłówka i opisu wydania.

### Ważne ograniczenie
- Zmiany w Project Hub i HomeFit Tracker zapisano bezpośrednio na `main` przez GitHub connector. Nie wykonano dodatkowego PR dla tych zmian.
- Nie sprawdzono jeszcze niezależnie publikacji GitHub Pages dla aktualizacji opisów Project Lab ani zmiany etykiet wersji HomeFit; linki i treść repozytoriów są zaktualizowane, ale użytkownik powinien odświeżyć strony i potwierdzić efekt.
- Nie publikowano żadnych postów w mediach społecznościowych ani nie zmieniano LinkedIn.
- Zachowano zasadę: publiczny katalog zawiera tylko jawnie zatwierdzone publiczne projekty; nie dodano prywatnych repozytoriów.

### Następny etap HomeFit
Po potwierdzeniu aktualizacji publicznych stron kontynuować roadmapę HomeFit Tracker 0.3.2 — rozszerzenie historii i statystyk tygodniowych/miesięcznych, czasu treningu, serii, powtórzeń i regularności.


## 14. Elektronika Lab — publikacja 0.2 (2026-12-31)

Repo: https://github.com/Markucjusz/elektronika-arduino  
Live: https://markucjusz.github.io/elektronika-arduino/  
PR wdrożeniowy: https://github.com/Markucjusz/elektronika-arduino/pull/1 — scalony 2026-12-31.

- Publiczna platforma edukacyjna: cztery ścieżki nauki, 16 lekcji, katalog komponentów, kalkulatory (prawo Ohma, LED, dzielnik napięcia), dekoder rezystora 4-/5-paskowego i kategorie projektów.
- Użytkownik potwierdził testem manualnym na telefonie wszystkie osiem obszarów: ładowanie/wygląd, nawigacja, otwieranie lekcji, brak duplikatów w encyklopedii, kalkulatory, dekoder, kategorie projektów i responsywność.
- GitHub Actions run 4: https://github.com/Markucjusz/elektronika-arduino/actions/runs/52984957520 — success. Kroki potwierdzone: Node syntax checks, testy kalkulatorów, konfiguracja Pages, upload artefaktu i deploy.
- Postęp nauki pozostaje lokalnie w przeglądarce; aplikacja nie wymaga konta ani backendu.
- Następny etap: rozwój akademii równomiernie we wszystkich obszarach — encyklopedia, kalkulatory, materiały edukacyjne, laboratorium, projekty i diagnostyka. Najpierw plan i małe PR-y, zachowując istniejące funkcje.
- Projekt dodawany do publicznego Project Lab na gałęzi `feature/add-elektronika-lab-portfolio`; nie scalać PR bez wyraźnej zgody użytkownika.
