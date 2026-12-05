# Web-Tutornia

Tutornia — strona [/studia/tutornia](https://im-uwr.github.io/Web-Podglad/studia/tutornia/) Instytutu Matematycznego UWr: tekst, plan dyżurów tutorów i wersja angielska. Edytują studenci-tutorzy.

**Edycja:** https://app.pagescms.org/github/IM-UWr/Web-Tutornia/main (Pages CMS). Redaktor: „Continue with email” i adres,
na który przyszło zaproszenie (konto GitHub niepotrzebne); administrator: „Continue with GitHub”. Gdy link nie działa:
https://app.pagescms.org → zaloguj się → wybierz to repozytorium → „Tutornia”.
Po zapisaniu strona przebuduje się sama w ciągu kilku minut (automat `.github/workflows/powiadom.yml`
wysyła sygnał do [IM-UWr/Web-Core](https://github.com/IM-UWr/Web-Core), które buduje i publikuje całą stronę).

**Plan dyżurów:** blok `:::grafik` w polu „Treść”. Najpierw linie `Sala:`, `Od:` (np. 19.10.2026) i `Do:` (puste = do końca zajęć),
potem jeden dyżur na linię: `- pon. 12:15–14:00 **Imię Nazwisko** — przedmioty`. W „Treść EN” wystarczy pusty blok `:::grafik` + `:::`.
Linia, której strona nie rozumie, nie psuje strony: na Podglądzie nad planem pokazuje się czerwona ramka z tą linią.

**Pliki (PDF, zdjęcia):** wgraj w „Media” i w linku wpisz, gdzie plik leży w Media: `[tekst](plik.pdf)`, plik w folderze `[tekst](folder/plik.pdf)`.

**Uwaga:** repozytorium jest publiczne — wszystko, co tu trafi (także usunięte później pliki w historii zmian),
jest jawne. Zmiana jest widoczna na stronie od razu po zapisaniu (nie ma wersji roboczych).

Ścieżki plików są takie same jak w Web-Core (`src/content/…`, `public/pliki/…`) — Web-Core przed
budowaniem nakłada na siebie zawartość wszystkich repozytoriów treści.
