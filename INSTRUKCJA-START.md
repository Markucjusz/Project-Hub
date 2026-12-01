# Project Hub 1.0 — wdrożenie bez programowania

## 1. Utwórz repozytorium
- GitHub → `+` → New repository.
- Nazwa: `Project-Hub`.
- Public.
- Nie zaznaczaj tworzenia README, .gitignore ani licencji (pakiet ma już pliki).
- Create repository.

## 2. Wgraj pliki
- W repozytorium kliknij Add file → Upload files.
- Rozpakuj paczkę na telefonie/komputerze.
- Wgraj zawartość folderu `project-hub-v1` (pliki i foldery, nie sam folder nadrzędny).
- Commit changes.

## 3. Włącz GitHub Pages
- Repozytorium → Settings → Pages.
- Build and deployment: Deploy from a branch.
- Branch: `main`; folder: `/ (root)`.
- Save. Poczekaj na publikację.

## 4. Sprawdź stronę
- Otwórz URL pokazany w Settings → Pages.
- Przetestuj PL/EN, filtry, linki, widok mobilny.

## 5. Zmiana projektu na Current Focus
- Otwórz `data/projects.js`.
- Zmień `featured: true` na wybranym projekcie; u pozostałych ustaw `featured: false` lub usuń tę właściwość.
- Zaktualizuj opis, currentGoal i nextStep.
- Commit changes.

## 6. Dodawanie wpisu
- Otwórz `data/updates.js`.
- Skopiuj istniejący wpis, edytuj datę, nazwę projektu, title, description i tags.
- Wstaw go na początku tablicy `window.UPDATES`.
- Wypełnij wersję polską i angielską.
- Commit changes.

## 7. Edycja roadmapy i pomysłów
- Roadmap: `data/roadmap.js`.
- Future ideas: `data/ideas.js`.
- Opisy i etapy powinny być dostępne w PL oraz EN.

## Uwaga
Wpisy dziennika dokumentują wykonane działania; roadmapa pokazuje plany. Nie opisuj planowanych funkcji jako już wdrożonych.
