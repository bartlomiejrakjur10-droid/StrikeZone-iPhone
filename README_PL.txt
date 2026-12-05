STRIKE ZONE 5.0.0 - plik .ipa na iPhone'a (budowanie w chmurze GitHub)
=====================================================================
Nie testowałem tego (nie mam Maca). Pierwsza próba może wymagać poprawek - wtedy wyślij mi tekst błędu.

CZĘŚĆ 1: zbuduj plik .ipa
1. Na github.com utwórz nowe repozytorium (np. StrikeZone-iPhone).
2. Wgraj całą zawartość tego folderu (Add file > Upload files), razem z folderami Sources, Game, Assets.xcassets i .github,
   oraz plikiem project.yml. Jeśli folder .github się nie wgra, utwórz plik przez Add file > Create new file
   o nazwie .github/workflows/ios.yml i wklej zawartość ios.yml.
3. Zakładka Actions > "Build Strike Zone iOS (IPA)" > Run workflow. Czas: ok. 5-10 minut.
4. Wejdź w ukończone uruchomienie (zielony znaczek) i pobierz z sekcji Artifacts plik StrikeZone-ipa (zip z plikiem .ipa w środku).

CZĘŚĆ 2: zainstaluj na iPhonie (bez płatnego konta Apple)
Plik jest niepodpisany, więc iPhone go nie przyjmie bez przepisania podpisu. Użyj Sideloadly (sideloadly.io, Windows/Mac)
albo AltStore (altstore.io):
1. Zainstaluj Sideloadly (potrzebny iTunes i iCloud pobrane z apple.com, nie ze sklepu Microsoft).
2. Podłącz iPhone'a kablem i zaufaj komputerowi.
3. Przeciągnij plik .ipa do Sideloadly, wpisz swój Apple ID (najlepiej dodatkowe konto) i kliknij Start.
4. Na iPhonie: Ustawienia > Prywatność i ochrona > Tryb dewelopera - włącz (iOS 16 i nowszy), zrestartuj telefon.
5. Ustawienia > Ogólne > VPN i zarządzanie urządzeniem > Twój Apple ID > Zaufaj.
Z darmowym Apple ID aplikacja działa 7 dni, potem trzeba ją przepisać (ponownie przeciągnąć .ipa do Sideloadly).
Z płatnym kontem deweloperskim Apple (99 USD rocznie) podpis trwa rok i można używać TestFlight.
