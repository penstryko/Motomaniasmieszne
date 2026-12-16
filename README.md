# Motomania · Jak pisać prompty do Google Flow

**Najpierw wybierz, co ma być widać w pierwszej sekundzie.** Jeżeli masz już zdjęcie mechanika i auta, w prompcie opisz przede wszystkim to, co ma się zmienić po rozpoczęciu nagrania. Jeśli zaczynasz od tekstu, musisz też zbudować scenę.

Poradnik do krótkich rolek z polskim dialogiem. Źródła sprawdzone 16 grudnia 2026 r. Przykład i proponowane testy to wskazówki dla Motomanii. Przykładowego promptu nie sprawdzono w generatorze.

[**Wszystkie pomysły na rolki Motomanii**](pomysly/README.md) · [Analiza 113 Shortsów i 28 rolek oraz plan testów Motomanii](research/README.md)

**Znak rozpoznawczy [Mietka](pomysly/warsztat.md#pan-mietek)** · Za prawym uchem zawsze nosi mały klucz płaski 10 mm. Przy wyborze zdjęcia do Flow sprawdź, czy widać na nim ten szczegół.

## Jak wybrać tryb

| Co masz lub chcesz zrobić | Funkcja w Flow | Co wpisać |
|---|---|---|
| Sam pomysł | **Text to Video** | Kto jest w kadrze, co robi, gdzie stoi kamera, jak wygląda otoczenie i co słychać. |
| Gotowe zdjęcie całej sceny | **Frames to Video** lub pole pierwszej klatki | Ruch postaci, zachowanie kamery, kolejność kwestii i dźwięki. |
| Dwa kadry tego samego ujęcia | **Start frame / End frame** | Jak postać lub przedmiot przechodzi ze stanu początkowego do końcowego. |
| Portret stałego bohatera i osobne zdjęcie auta | **Ingredients to Video** | Kto ma się pojawić, gdzie stoi względem auta i co robi. Model układa nową scenę z referencji. |
| Dobre ujęcie urywa się przed reakcją | **Extend**, jeśli jest dostępne | Co dzieje się bezpośrednio po ostatnim ruchu. |

**Pierwsza klatka ustala kompozycję.** Referencja pomaga zachować wygląd postaci lub rekwizytu. Jeśli zdjęcie pokazuje dokładnie takie schody przy samochodzie, jakie chcesz mieć w filmie, użyj go jako pierwszej klatki. W polu obsługującym `@` możesz wybrać konkretny materiał z biblioteki. Samo wpisanie imienia bohatera nie wskazuje pliku.

Źródła Google dotyczące [trybów i dźwięku we Flow][flow], [wyboru materiałów przez @][assets] oraz [klatek początkowych i końcowych][frames].

## Jeden prompt do skopiowania · Gwarancja

**W ustawieniach Flow** wybierz pion 9:16, 8 sekund i model z obsługą mowy, jeśli masz takie opcje. Jako pierwszą klatkę wgraj pionowe zdjęcie, na którym widać twarz mechanika, drzwi auta i granitowe schodki z poręczą. Klienta słychać zza kamery. Wklej cały poniższy blok do jednego pola.

```text
A single continuous wide shot filmed on a stationary smartphone. Keep the original framing throughout.

The man wipes the handrail, listening with his mouth closed.
A younger male customer behind the camera asks in Polish: Panie Mietku, a gwarancja na ile?

The man stops wiping and looks up at the customer.
He answers in Polish, his voice low and slightly raspy, with a subtle rural accent: Na silnik? Do piątku.

He glances down at the steps. After a short pause, the same man adds with quiet pride: Na schody trzydzieści lat.

Hold the shot for a beat. He remains completely serious.
The two voices take turns. A cloth rubs softly against the rail. Faint birds in the distance.
```

**Co zmieniać w kolejnych odcinkach?** Zachowaj kolejność zdarzeń. Klient pyta, mechanik wykonuje jeden czytelny gest, pada odpowiedź, a po krótkiej pauzie puenta. Widz ma czas zauważyć, na co spojrzał mechanik. Po ostatniej kwestii zostaw chwilę ciszy.

## Jak prowadzić obraz i dialog

1. **Wybierz jeden moment.** W krótkim klipie łatwiej pokazać reakcję na pytanie niż kilka zmian miejsca i serię odkrywanych przedmiotów. [Google o krótkich scenach][moment]
2. **Przy zdjęciu kieruj ruchem.** Zamiast ponownie opisywać ubranie, model auta i pogodę, napisz, kiedy mechanik przestaje wycierać poręcz i na kogo patrzy. Wybierz jeden sposób pracy kamery. [Google o animowaniu zdjęcia][motion]
3. **Przy generowaniu z tekstu utrzymuj stałe cechy.** Powtarzaj imię, wygląd, barwę głosu i sposób mówienia bohatera. W kolejnych odcinkach zmieniaj akcję. Jeśli używasz referencji, wybieraj ten sam portret. [Google o spójności postaci i głosu][identity]
4. **Wskaż mówcę przy każdej kwestii.** Rozróżnij głos klienta zza kamery i mechanika w kadrze. Opisz, co robi słuchający. Dźwięki otoczenia i efekty zapisz w osobnych zdaniach. [Google o dźwięku][audio]
5. **Przeczytaj tekst ze stoperem.** Wlicz pauzę, gest i ciszę na końcu. Jeśli trzeba przyspieszać, skróć kwestię. Google ostrzega, że dialog, który nie mieści się w klipie, może się nie pojawić. [Wskazówki zespołu Flow][tips]

## Co zależy od modelu

- **Czas.** [Karta Veo 3.1 w Google Cloud][veo] wymienia 4, 6 lub 8 sekund, a dla trybu referencyjnego w tej specyfikacji 8 sekund. [Gemini Omni 1.2 Flash][omni] obsługuje klipy do 15 sekund i usprawnia rozróżnianie rozmówców. Sprawdź dostępny czas i format w swoim projekcie. Samo wpisanie „15 sekund” do promptu nie zmieni ustawień modelu.
- **Język.** Karta Veo 3.1 w Google Cloud podaje angielski jako język promptu. To specyfikacja API. Angielskie instrukcje i polskie kwestie w przykładzie to wariant do przetestowania w Flow. Odsłuchaj wymowę, akcent i przypisanie głosów przed kolejną generacją.
- **Cudzysłowy.** [Poradnik Google Cloud][quotes] zaleca zapis po dwukropku bez cudzysłowów, żeby zmniejszyć ryzyko tekstu na ekranie. [Przewodnik Veo 3.1][veoguide] pokazuje też kwestie w cudzysłowach. W przykładzie wybraliśmy pierwszą metodę.

## Jak poprawiać nieudane generacje

W każdej próbie zmień **jedną rzecz**. Pozostałe ustawienia, w tym model, kadr, czas i format, zostaw bez zmian. Zapisz wynik razem z dokładną wersją promptu.

| Co widać lub słychać | Pierwsza zmiana do sprawdzenia |
|---|---|
| Mechanik wypowiada pytanie klienta | Dodaj przy pytaniu `The customer speaks entirely off camera. The visible man listens silently.` |
| Znikają schody lub zmienia się ich liczba | Użyj zdjęcia całej sceny jako pierwszej klatki zamiast luźnej referencji. |
| Twarz jest nieruchoma | Dodaj konkretną reakcję, np. `He looks up at the customer and raises one eyebrow.` |
| Pojawiają się zbędne napisy | Usuń cudzysłowy wokół kwestii. Jeśli jest osobne pole negatywne, w kolejnej próbie wpisz tam `subtitles, captions`. [Instrukcja Google][negative] |
| Urwana puenta | Skróć pytanie klienta. Zostaw najzabawniejsze słowo na końcu odpowiedzi. |
| Dialog brzmi dobrze, ale scena nie bawi | Obejrzyj pierwszą sekundę bez dźwięku. Jeśli absurd jest niewidoczny, popraw kadr. Jeśli jest czytelny, przetestuj inną puentę. |

**Próba jest udana**, gdy widz rozpoznaje sytuację od razu, słyszy właściwego rozmówcę, widzi ten sam rekwizyt przez całe ujęcie i ma chwilę na reakcję po puencie.

[flow]: https://blog.google/innovation-and-ai/products/veo-updates-flow/
[assets]: https://blog.google/innovation-and-ai/models-and-research/google-labs/flow-updates-february-2026/
[frames]: https://blog.google/innovation-and-ai/models-and-research/google-labs/new-creative-controls-google-flow/
[tips]: https://blog.google/innovation-and-ai/products/flow-video-tips/
[moment]: https://docs.cloud.google.com/gemini/platform/models/video/best-practice#focus-short-videos-on-a-single-scene
[motion]: https://docs.cloud.google.com/gemini/platform/models/video/best-practice#prompt-for-motion-only
[identity]: https://docs.cloud.google.com/gemini/platform/models/video/best-practice#achieve-character-and-voice-consistency
[audio]: https://docs.cloud.google.com/gemini/platform/models/video/video-gen-prompt-guide#audio
[negative]: https://docs.cloud.google.com/gemini/platform/models/video/video-gen-prompt-guide#negative-prompts
[veo]: https://docs.cloud.google.com/gemini/platform/models/veo/3-1-generate
[omni]: https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemini-omni-1-2-flash/
[quotes]: https://docs.cloud.google.com/gemini/platform/models/video/best-practice#avoid-quotation-marks
[veoguide]: https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1
