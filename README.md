# Porównanie taryf / Tariff comparison

Integracja Home Assistant (HACS) · Home Assistant custom integration (HACS)

[Polski](#polski) · [English](#english)

---

## Polski

Integracja liczy koszt prądu (**brutto**) dla okresu wybranego przez Ciebie, w scenariuszach *sprzedawca × taryfa dystrybucyjna*, i pomaga odpowiedzieć na dwa pytania:

1. Czy taryfa **G11**, **G12w**, **G12sezON** lub **G13active** jest tańsza od obecnej (np. G12) przy niezmienionym zużyciu?
2. Czy opłaca się wrócić do sprzedawcy z umową kompleksową zamiast sprzedaży dynamicznej **Pstryk** — z uwzględnieniem **Tarczy Pstryk**?

Dane zużycia i koszty sprzedaży pochodzą z API Pstryk. Stawki dystrybucyjne pochodzą z presetu (Enea Operator 2026: G11, G12, G12w, G12sezON, G13active) i można je zmienić w opcjach.

### Ważne zastrzeżenia

Przeczytaj, zanim zaufasz wynikowi.

- **Nieoficjalny endpoint.** Integracja korzysta z endpointu Pstryk, który nie jest opisany w dokumentacji Pstryk (`.../meter-data/unified-metrics/`). Może się zmienić lub zniknąć bez uprzedzenia. Wtedy integracja pokazuje w Naprawach problem „Endpoint Pstryk odrzuca zapytania” i liczy dalej z danych zapisanych lokalnie (bez nowych godzin).
- **Tarcza Pstryk 2027 jest niezweryfikowana.** Preset 2026 odtwarza fakturę; preset 2027 pochodzi z artykułu prasowego, a nie z regulaminu Pstryk. Ostrzeżenie `tarcza_niezweryfikowana:2027` towarzysi każdemu wynikowi, który go używa. Zweryfikuj parametry w regulaminie i popraw je w opcjach.
- **Stawki dystrybucyjne zmieniają się co roku.** Nowa taryfa operatora jest publikowana w grudniu. Preset jest na rok 2026; dla odczytów z innego roku pojawia się ostrzeżenie `stawki_spoza_roku:<rok>`. Po zmianie taryfy zaktualizuj stawki.
- **Zapis opcji „VAT i stawki” oraz „Tarcza” utrwala WSZYSTKIE wartości z formularza.** Późniejsze poprawki presetu w nowej wersji integracji (np. stawki na 2027 czy zweryfikowana Tarcza 2027) nie trafią do Ciebie, dopóki nie zmienisz tych wartości ręcznie albo nie usuniesz i nie dodasz integracji od nowa.
- **Zużycie jest stałe.** Wynik zakłada, że po zmianie taryfy lub sprzedawcy zużywasz prąd w tych samych godzinach. To często nieprawda: jeśli na przykład ładujesz samochód w godzinach 13–15, bo opłaca się to przy G12 i cenach dynamicznych, u sprzedawcy ze stałą ceną albo w innej taryfie optymalny wzorzec byłby inny. Integracja tego nie modeluje.
- **Zegar strefowy licznika.** Taryfa operatora (pkt 2.2.12) dopuszcza liczniki, których zegar stref pozostaje przez cały rok na czasie zimowym (CET), jeśli licznik sam się nie przestawia. Integracja liczy strefy wg zegara ściennego (czas lokalny). Jeśli Twój licznik trzyma czas zimowy, latem rzeczywiste strefy są przesunięte o godzinę (np. dla G12sezON 5–7 i 10–18). Dotyczy to wszystkich taryf strefowych.
- **Pojedynczy miesiąc myli.** Taryfa droższa w jednym miesiącu bywa tańsza w skali roku (różnice sezonowe). **Decyzję o taryfie opieraj na okresie co najmniej 12 miesięcy** (okres „Rok” albo własny zakres).
- To narzędzie orientacyjne. Wynik nie jest poradą ani gwarancją; porównaj go z fakturami.

### Wymagania

- Jesteś klientem **Pstryk** i masz klucz API (w ustawieniach konta Pstryk, w sekcji API) — to ten klucz, o który integracja prosi przy dodawaniu.
- Dane z licznika energii elektrycznej są dostępne w API Pstryk.
- Home Assistant **2026.8** lub nowszy.
- Zainstalowany **HACS**.
- Preset dopasowano do obszaru **Enea Operator**. W obszarze innego operatora (OSD) możesz zmienić stawki dystrybucyjne w opcjach, ale definicje stref G12w, G12sezON i G13active pozostają takie jak u Enei (nie da się ich edytować).

### Instalacja przez HACS

1. W Home Assistant otwórz **HACS**, kliknij menu **⋮** (trzy kropki, prawy górny róg) → **Niestandardowe repozytoria**.
2. W polu „Repozytorium” wklej `https://github.com/sharezz1/ha-porownanie-taryf`, jako typ wybierz **Integracja** i kliknij **Dodaj**.
3. Znajdź w HACS **Porównanie taryf**, kliknij **Pobierz** i potwierdź.
4. **Zrestartuj Home Assistant** (wymagana wersja 2026.8 lub nowsza).
5. Wejdź w **Ustawienia → Urządzenia i usługi → Dodaj integrację**, wyszukaj **Porównanie taryf** i wybierz ją.
6. Wklej **klucz API Pstryk** (znajdziesz go w ustawieniach konta Pstryk, w sekcji API), ustaw układ przyłącza (3f lub 1f) i obecną taryfę, potwierdź.
7. W pasku bocznym pojawi się panel **Porównanie taryf**. Przy pierwszym uruchomieniu integracja pobiera dane do 24 miesięcy wstecz, więc wyniki mogą pojawić się po chwili.

**Instalacja ręczna (bez HACS):** skopiuj katalog `custom_components/porownanie_taryf` z tego repozytorium do `/config/custom_components/` w swoim Home Assistant, zrestartuj go i dodaj integrację jak w punktach 5–7.

### Konfiguracja

| Pole | Znaczenie |
|---|---|
| Klucz API Pstryk | Sprawdzany jednym zapytaniem o 1 dobę danych. Zapisywany w konfiguracji HA, wysyłany tylko do Pstryk. |
| Układ przyłącza | 3f lub 1f; wpływa na stały składnik opłaty dystrybucyjnej. |
| Preset | Na razie tylko Enea Operator 2026. |
| Obecna taryfa | G11, G12, G12w, G12sezON lub G13active. Wszystkie „różnice względem obecnej” są liczone względem Pstryk + ta taryfa. |
| Tanie godziny G12 | Godziny rozpoczęcia tanich godzin (domyślnie 22–6 i 13–15). Dotyczy tylko G12. |

G11 ma jedną strefę całodobową (całe zużycie liczy się wtedy jako „tanie”, „drogie” = 0). Strefy G12w, G12sezON i G13active pochodzą z presetu i nie są edytowalne w interfejsie (G12w: szczyt w dni robocze 6–21, poza szczytem reszta oraz soboty, niedziele i święta; G13active: strefy zależne od miesiąca).

**G12sezON** ma dwie strefy: *zalecanego poboru* (tania) i *pozostałe godziny*. Godziny strefy zalecanej zależą od sezonu i są takie same we wszystkie dni tygodnia, także w weekendy i święta:

| Sezon | Strefa zalecanego poboru (godziny od–do, zegar ścienny) |
|---|---|
| kwiecień–wrzesień | 4–6 oraz 9–17 |
| październik–marzec | 22–6 oraz 11–13 |

Godziny liczone są wg zegara ściennego (Europe/Warsaw), czyli lokalnego czasu urzędowego. Stawki sieciowe G12sezON w presecie Enea są takie same jak G12 (zalecana = jak noc G12); różnią się wyłącznie godziny stref. To osobne wartości: zmiana stawek G12 w opcjach nie zmienia stawek G12sezON (i odwrotnie), więc przy innych stawkach popraw obie taryfy. Zmiana grupy taryfowej u operatora jest ograniczona (zasadniczo raz na 12 miesięcy), więc sprawdź warunki u swojego OSD, zanim ją wybierzesz.

**Opcje** (Ustawienia → Urządzenia i usługi → Porównanie taryf → Konfiguruj), zapis każdego kroku przeładowuje integrację:

- **VAT i stawki dystrybucyjne:** VAT (domyślnie 0,23) i wszystkie stawki netto presetu.
- **Tarcza Pstryk:** dla 2026 i 2027 — limit średniej ceny, podstawa (brutto/netto), czy w średniej liczy się opłata handlowa, daty obowiązywania.
- **Własny cennik sprzedawcy:** jeden cennik (obok wbudowanych ofert kompleksowych, patrz „Oferty kompleksowe”): nazwa, opłata handlowa (zł/mc netto), akcyza (zł/kWh netto, wchodzi do podstawy VAT; domyślnie 0,005) i ceny netto energii w strefach wybranych taryf. Taryfa uczestniczy w porównaniu tylko z kompletem stref. Pusta nazwa usuwa cennik.

### Encje

Wszystkie encje należą do jednego urządzenia (usługi) „Porównanie taryf”, więc ich identyfikatory zaczynają się od `porownanie_taryf_` (np. `select.porownanie_taryf_okres`).

**Sterowanie okresem** (stan jest przywracany po restarcie):

| Encja | Działanie |
|---|---|
| `select` Okres | Dzień / Miesiąc / Rok / Zakres własny (domyślnie Miesiąc). |
| `date` Data | Dzień (lub miesiąc/rok zawierający tę datę, lub początek zakresu). Domyślnie 1. dzień poprzedniego miesiąca. |
| `date` Koniec zakresu | Używany tylko w trybie „Zakres własny”. Domyślnie równy Dacie (zakres jednodniowy). |

Zmiana okresu przelicza wynik z danych zapisanych lokalnie, **bez zapytań do API**. Jeśli koniec zakresu wypada przed datą, sensory mają stan `unknown`, a atrybut `powod` = `koniec_przed_data`.

**Sensory** (PLN, brutto, `device_class: monetary`, bez `state_class`, zaokrąglone do 2 miejsc):

| Encja | Znaczenie |
|---|---|
| `<scenariusz> — razem` | Sprzedaż po Tarczy + dystrybucja dla scenariusza. |
| `<scenariusz> — różnica względem obecnej` | `razem` scenariusza minus `razem` obecnego. **Dodatnia = drożej niż obecnie**, ujemna = taniej. Nie ma jej dla scenariusza obecnego. |
| `kWh w tanich godzinach` / `kWh w drogich godzinach` | Zużycie w tanich i w pozostałych strefach obecnej taryfy (kWh). |

Scenariusze to *Pstryk + G11*, *Pstryk + G12*, *Pstryk + G12w*, *Pstryk + G12sezON*, *Pstryk + G13active*, wbudowane oferty kompleksowe (patrz „Oferty kompleksowe”): *Enea prawo wyboru + G11 / G12 / G12w*, *Enea EneoPewność + G11 / G12 / G12w / G12sezON / G13active*, *Enea Komfort + G11 / G12 / G12w / G12sezON / G13active*, *Enea Fachowiec + G11 / G12 / G12w / G12sezON / G13active*, *Tauron Twój Extra Elektryk 24H + G11 / G12 / G12w*, *Tauron Energia dla natury i pszczół + G11 / G12 / G12w*, *PGE cennik taryfowy + G11 / G12 / G12w*, *Energa Podstawowa 2 lata + G11 / G12 / G12w* oraz, jeśli zdefiniujesz własny cennik, `<nazwa cennika> + <taryfa>` dla taryf z kompletem cen.

**Atrybuty sensorów** (nazwy bez polskich znaków, wygodne w szablonach):

| Atrybut | Znaczenie |
|---|---|
| `okres_od`, `okres_do` | Granice okresu (ISO). |
| `pokrycie` | Udział godzin zmierzonych w godzinach możliwych w okresie (0–1). |
| `dane_z` | Czas ostatniego udanego pobrania z API (ISO) lub `null`. |
| `scenariusz` | Klucz scenariusza, np. `pstryk_G12` (tylko sensory `razem` i `roznica`). |
| `etykieta` | Czytelna nazwa scenariusza, np. `Pstryk + G12` albo `Enea EneoPewność + G12`. |
| `grupa` | `pstryk` (sprzedaż dynamiczna) albo `kompleksowa` (oferta kompleksowa, także własny cennik). |
| `sprzedawca` | Nazwa sprzedawcy: `Pstryk`, `Enea` albo nazwa własnego cennika. |
| `oferta` | Nazwa oferty: `prawo wyboru`, `EneoPewność`, `Komfort` albo `Fachowiec` (Enea); pusta dla Pstryk i własnego cennika. |
| `uwagi` | Lista uwag do oferty (warunki, ważność cennika); pusta dla Pstryk i własnego cennika. |
| `id_oferty` | Klucz oferty z katalogu (np. `enea_eneopewnosc_2026`), `cennik` dla własnego cennika, pusty dla Pstryk (sensory `razem` i `roznica`). |
| `cena_do` | Do kiedy oferta gwarantuje stałą cenę (np. `36 mies.`, `do 09.2027`); pusty dla ofert bez gwarancji, Pstryk i własnego cennika. |
| `znaczniki` | Lista par `[etykieta, dymek]` — krótkie znaczniki oferty pokazywane w panelu; pusta dla Pstryk i własnego cennika. |
| `taryfy` | Uporządkowana lista taryf liczonych przez integrację (kolejność kolumn tabeli w panelu). |
| `taryfa` | Taryfa dystrybucyjna scenariusza, np. `G12`. |
| `obecny` | `true` dla scenariusza obecnej taryfy. |
| `sprzedaz_przed` | Sprzedaż brutto przed Tarczą. |
| `tarcza` | Rabat Tarczy (wartość ujemna lub 0). |
| `sprzedaz_po` | Sprzedaż po Tarczy (`sprzedaz_przed` + `tarcza`). |
| `dystrybucja` | Dystrybucja brutto. |
| `netto` | Suma bez VAT (z akcyzą): sprzedaż po Tarczy + dystrybucja. |
| `szacunek` | `true`, gdy w magazynie brakuje części godzin miesiąca użytego do Tarczy, więc rabat jest oszacowany. |
| `ostrzezenia` | Lista kodów ostrzeżeń (patrz niżej). |
| `kwh_na_strefe` | Zużycie (kWh) w poszczególnych strefach taryfy scenariusza. |
| `vat` | Stawka VAT (ułamek, np. `0.23`). Atrybuty cen poniżej są tylko na sensorach `razem`, to kwoty netto (zł/kWh lub zł/mies.); zaokrąglone do 4 miejsc są tylko stawki. |
| `stawki_dystrybucji` | Stawka dystrybucji na strefę: składnik zmienny + opłata jakościowa + OZE + kogeneracyjna. |
| `oplaty_dystrybucji_mc` | Opłaty miesięczne dystrybucji: `sieciowa` (składnik stały), `abonament`, `mocowa`. |
| `ceny_energii` | Oferty kompleksowe i własny cennik: cena energii na strefę (zł/kWh). |
| `oplata_handlowa_mc` | Oferty kompleksowe i własny cennik: opłata handlowa (zł/mies.). |
| `akcyza_kwh` | Akcyza zł/kWh netto (objęta VAT): 0 w katalogu (ceny z akcyzą), z cennika własnego; dla Pstryk średnia z okresu (`null` bez odczytów). |
| `srednia_cena_energii` | Tylko Pstryk: `przed_tarcza` i `po_tarczy`, średnia cena energii z obsługą (zł/kWh) w okresie; `null` bez odczytów. |
| `powod` | Tylko gdy wynik jest niedostępny: `koniec_przed_data`. |

Sensory „kWh” mają tylko `okres_od`, `okres_do`, `pokrycie` i `dane_z`.

### Oferty kompleksowe

Obok scenariuszy Pstryk integracja ma wbudowany katalog ofert kompleksowych (**Enea**, **Tauron**, **PGE**, **Energa**). To wydanie dodaje oferty dla obszaru **Enea Operator**; kolejne obszary są w przygotowaniu. Ceny w katalogu są netto **z akcyzą**; VAT jest doliczany do całości.

**0.6.1:** poprawka — akcyza PGE i własnego cennika wchodzi do podstawy VAT.

**1. „Prawo wyboru” (`enea_2026_wybor`)** — taryfa dla klienta, który zmienił sprzedawcę i wraca do Enei, 2026: opłata handlowa 10,49 zł/mc netto.

| Taryfa | Ceny energii (zł/kWh netto, z akcyzą) |
|---|---|
| G11 | 0,5050 |
| G12 | dzień 0,5900 · noc 0,3486 |
| G12w | szczyt 0,5050 · pozaszczyt 0,5050 |

- **Źródło:** „Taryfa dla energii elektrycznej dla klientów z grup taryfowych G korzystających z prawa wyboru sprzedawcy”, Zarządzenie Dyr. Dep. Sprzedaży Enea S.A. nr 558/2025 z 16.12.2025, od 1.01.2026 (`https://www.enea.pl/media/6823/taryfa-g-tpapdf.pdf`). To cennik handlowy, nie zatwierdzany przez URE; nie sprawdzono, czy nowemu klientowi Enea zaproponuje właśnie ten cennik, a nie taryfę URE lub ofertę rynkową. Potwierdź w Enei.
- Nie obejmuje G12sezON ani G13active, więc nie ma scenariuszy *prawo wyboru + G12sezON* ani *+ G13active* (brak encji i brak błędu).
- W G12w cena energii Enei jest taka sama w szczycie i poza szczytem; zysk z G12w wynika wtedy wyłącznie z dystrybucji.

**2. „EneoPewność” (`enea_eneopewnosc_2026`)** — oferta rynkowa Enei, cennik dla umów zawieranych od 1.10 do 31.12.2026, opłata handlowa 15,94 zł/mc netto.

| Taryfa | Ceny energii (zł/kWh netto, z akcyzą) |
|---|---|
| G11 | 0,4950 |
| G12 | dzień 0,5736 · noc 0,3365 |
| G12w | szczyt 0,6464 · pozaszczyt 0,3459 |
| G12sezON | pozostałe godziny 0,5841 · zalecany pobór 0,3465 |
| G13active | ograniczanie 0,6435 · pozostałe 0,4950 · pobór 0,2772 |

- **Opłata i czas trwania:** cena energii i opłata handlowa są stałe przez **36 miesięcy**. Opłata 15,94 zł/mc netto dotyczy e-faktury (przy fakturze papierowej jest wyższa: 20,01 zł netto) i obejmuje usługę „Elektryk”, której nie można odłączyć od oferty.
- **Warunek grupy taryfowej:** przy zawarciu umowy w związku ze zmianą sprzedawcy grupa taryfowa dystrybucji rozliczana bezpośrednio przed zmianą musi być taka sama jak grupa wybrana w nowej umowie. Jeśli dziś masz G12, a chcesz inną grupę (np. G12sezON), najpierw zmień grupę u operatora; samą zmianą sprzedawcy się nie da.
- **Ważność cennika:** obowiązuje dla umów zawieranych od 1.10 do 31.12.2026, ceny są stałe przez 36 miesięcy.
- **Źródło:** Cennik oferty EneoPewność 36 miesięcy (nr EP36010330_G) i Regulamin oferty z 1.10.2026, `https://www.enea.pl/eneopewnosc`. To oferta rynkowa; przed decyzją potwierdź warunki w Enei.

**2a. „Komfort” (`enea_komfort_2026`)** — oferta rynkowa Enei, umowy zawierane od 2.11 do 31.12.2026, opłata handlowa 12,19 zł/mc netto (e-faktura; 16,25 zł netto przy papierowej), bez usługi „Elektryk”.

| Taryfa | Ceny energii (zł/kWh netto, z akcyzą) |
|---|---|
| G11 | 0,5000 |
| G12 | dzień 0,5795 · noc 0,3399 |
| G12w | szczyt 0,6529 · pozaszczyt 0,3494 |
| G12sezON | pozostałe godziny 0,5900 · zalecany pobór 0,3500 |
| G13active | ograniczanie 0,6500 · pozostałe 0,5000 · pobór 0,2800 |

- Cena energii stała przez **36 miesięcy**; warunek grupy taryfowej jak w EneoPewność. **Źródło:** `https://www.enea.pl/enea-komfort`. Bonus 100 zł z promocji nie jest wliczony.

**2b. „ENERGIA+ Fachowiec” (`enea_fachowiec_2026`)** — oferta rynkowa Enei, umowy zawierane od 2.11 do 31.12.2026. Ceny energii takie same jak w Komforcie; opłata handlowa 20,81 zł/mc netto z e-fakturą (24,88 zł netto przy papierowej) w wariancie Komfortowym, który obejmuje do 3 interwencji fachowców w roku. Wariant Rozszerzony (hydraulik, szklarz) kosztuje o 1 zł netto więcej (21,81 zł) przy tych samych cenach energii — w katalogu jest wariant Komfortowy.

- Cena energii stała przez **36 miesięcy**. **Źródło:** cenniki EF36120330_G i EF36130330_G, `https://www.enea.pl/fachowiec`. Bonus 100 zł nie jest wliczony.

**3. „Twój Extra Elektryk 24H” (`tauron_extra_2026`)** — oferta Taurona dla klientów poza obszarem TAURON Dystrybucja (m.in. obszar Enea Operator), umowę trzeba zawrzeć od 1.10 do **31.10.2026**, ceny i stawki stałe do **30.09.2027**; opłata handlowa 6,80 zł/mc netto (8,36 zł brutto).

| Taryfa | Ceny energii (zł/kWh netto, z akcyzą) |
|---|---|
| G11 | 0,5020 |
| G12 | dzień 0,5480 · noc 0,4180 |
| G12w | szczyt 0,6270 · pozaszczyt 0,4180 |

- Opłata handlowa obejmuje gwarancję niezmienności cen i stawek oraz usługę „Elektryk 24H”; wcześniejsze wypowiedzenie bez opłaty.
- **Źródło:** Cennik „Prąd z Twoim Extra Elektrykiem 24H” (Q4 2026), `https://www.tauron.pl/-/media/offer-documents/produkty/2026/10-2026/twoj-extra-elektryk/exp/EE-GD-GSC-B-Extra-E24D-TS-Ek-1-q4.ashx`; lejek zamówienia: `https://www.tauron.pl/dla-domu/prad/zmiensprzedawce/lejek?offer=elektryk_extra&contract=1`.
- Akcyza: cennik nie wymienia jej wprost; przyjęto, że ceny netto zawierają akcyzę (brutto = netto × 1,23) — do potwierdzenia u sprzedawcy.

**4. „Energia dla natury i pszczół” (`tauron_natura_2026`)** — oferta Taurona (z certyfikatem pochodzenia energii z OZE), umowę zawrzeć do **31.10.2026**, ceny i stawki stałe do **30.09.2029**; opłata handlowa **0 zł/mc do 31.12.2026, od 1.01.2027 — 25,61 zł/mc netto**.

| Taryfa | Ceny energii (zł/kWh netto, z akcyzą) |
|---|---|
| G11 | 0,4999 |
| G12 | dzień 0,5457 · noc 0,4163 |
| G12w | szczyt 0,6244 · pozaszczyt 0,4163 |

- **Ważne przy interpretacji wyniku:** w obliczeniach przyjęto opłatę docelową **25,61 zł/mc**, więc dla miesięcy 2026 r. (promocja: opłata 0 zł) panel pokazuje tę ofertę droższą o ok. 31,50 zł/mc brutto, niż jest w rzeczywistości.
- Kara za wcześniejsze wypowiedzenie: maks. 94,50 zł.
- **Źródło:** Cennik „Energia dla natury i pszczół” (Q4 2026), `https://www.tauron.pl/-/media/offer-documents/produkty/2026/10-2026/energia-dla-natury-i-pszczol/exp/EE-GD-GSC-B-eCert-ule-TS-Ek-3-q4.ashx`; lejek: `https://www.tauron.pl/dla-domu/prad/zmiensprzedawce/lejek?offer=pszczoly_natura&contract=3`.

**5. „Cennik taryfowy” GT-PA (`pge_taryfowy_gtpa`)** — cennik taryfowy PGE Obrót dla odbiorców z grup G korzystających z prawa wyboru sprzedawcy (obszary: Enea Operator, Energa-Operator, TAURON Dystrybucja; w obszarze PGE Dystrybucja PGE ma inne ceny), obowiązuje od 1.08.2025, bezterminowy — **bez gwarancji stałości cen**; opłata handlowa 9,99 zł/mc netto (12,29 zł brutto).

| Taryfa | Ceny energii (zł/kWh netto, z akcyzą) |
|---|---|
| G11 | 0,6220 |
| G12 | dzień 0,7025 · noc 0,4417 |
| G12w | szczyt 0,7220 · pozaszczyt 0,5077 |

- Uwaga na konwencję: cennik podaje ceny bez akcyzy — do tabeli doliczono akcyzę 0,005 zł/kWh (jest w podstawie VAT, np. G11 brutto (0,6170 + 0,005) · 1,23 = 0,7651), więc, jak w pozostałych ofertach katalogu, ceny są z akcyzą. Grupa G12N z cennika PGE nie ma odpowiednika u Enea Operator — pomijana.
- **Źródło:** Cennik taryfowy GT-PA (od 1.08.2025), `https://www.pge-obrot.pl/content/download/f9c840579ac156bf0860aefc6f0c846a/file/cennik-taryfowy-gtpa-082025.pdf`; lista OSD dla umowy kompleksowej: `https://www.pge-obrot.pl/content/download/f7dc6a2d2dc57624a76988b2dee26604/file/lista-operatorow-01.02.2026.pdf`.

**6. „Podstawowa 2 lata” (`energa_podstawowa_2026`)** — oferta Energi: umowę można zawrzeć do **31.12.2026**, stałe warunki przez **24 miesiące**; opłata handlowa 16,99 zł/mc netto (20,90 zł/mc brutto z e-fakturą; 25,90 zł brutto z fakturą papierową). Jedna cena dla G12 i G12w.

| Taryfa | Ceny energii (zł/kWh netto, z akcyzą) |
|---|---|
| G11 | 0,5000 |
| G12 | dzień 0,6080 · noc 0,4037 |
| G12w | szczyt 0,6080 · pozaszczyt 0,4037 |

- Regulamin podaje ceny wyłącznie brutto (0,6150 / 0,7478 / 0,4966 zł/kWh); wartości netto wyliczono jako brutto ÷ 1,23 (zaokrąglenia ±0,0001). Po okresie oferty rozliczenie wg cennika standardowego.
- **Źródło:** Regulamin „Podstawowa 2 lata” (od 16.02.2026), `https://www.energa.pl/dam/jcr:0767b1ed-5ea1-467d-9828-4905845ffc2b/Regulamin%20naszej%20oferty%20Podstawowa%202%20lata%20obowiązujący%20od%2016%20lutego%202026%20roku.pdf`.

Pozostałe informacje:

- Scenariusze katalogowe mają `grupa` = `kompleksowa`, `sprzedawca` = nazwa sprzedawcy (`Enea`, `Tauron`, `PGE`, `Energa`), a oferty rozróżnia atrybut `oferta` i klucz scenariusza. Własny cennik ma tę samą `grupę`, `sprzedawca` to jego nazwa, a `oferta` jest pusta; wszystkie mogą występować jednocześnie.
- Ważność cenników: „prawo wyboru” — 2026; „EneoPewność” — umowy od 1.10 do 31.12.2026; „Komfort” i „Fachowiec” — umowy od 2.11 do 31.12.2026; „Twój Extra Elektryk 24H” i „Energia dla natury i pszczół” — umowy do 31.10.2026; „Podstawowa 2 lata” — umowy do 31.12.2026; „Cennik taryfowy” PGE — bezterminowy.

**Aktualizacja z v0.3: zmiana nazw encji oferty kompleksowej.** Klucz scenariusza zawiera teraz identyfikator oferty: `kompleksowa_G12` zmienił się na `kompleksowa_enea_2026_wybor_G12` (i analogicznie dla G11, G12w, oraz encji `razem` i `roznica`). Po aktualizacji stare encje oferty Enea znikają z rejestru, a w ich miejsce powstają nowe, z nowymi identyfikatorami. **Zaktualizuj automatyzacje, szablony i karty, które odwoływały się do starych encji**. Encje Pstryk i własnego cennika zostają bez zmian.

### Panel „Porównanie taryf”

Integracja sama dodaje do paska bocznego HA panel **Porównanie taryf** (ikona wagi, widoczny dla wszystkich użytkowników). Układ, od góry:

- **Pasek okresu:** Dzień / Miesiąc / Rok / Zakres, strzałki ←/→ i pola dat dla zakresu.
- **Ostrzeżenia** (np. niepełne dane) — krótka lista nad tabelą.
- **Linijka odpowiedzi:** najtańsza oferta z taryfą i o ile złotych mniej niż obecna umowa. Gdy oszczędność wymaga zmiany taryfy u operatora, panel pokazuje najlepszą opcję bez zmiany taryfy, a obok wynik po zmianie. Opcja bez zmiany taryfy jest pokazana jako pierwsza tylko wtedy, gdy jej własna oszczędność wynosi co najmniej 1%. Gdy żadna opcja nie jest tańsza o co najmniej 1% — „Twoja umowa jest najtańsza” (z dopiskiem „różnice poniżej 1%”, gdy coś jest blisko).
- **Tabela oferta × taryfa:** wiersz to oferta (Pstryk, oferty z katalogu, własny cennik), kolumna to taryfa dystrybucyjna. Komórka pokazuje różnicę względem obecnej umowy w zł: zielona — taniej, czerwona — drożej (im mocniejszy kolor, tym większa różnica), szara z „≈” — różnica poniżej 1%. Obecna umowa ma podpis „teraz”, najtańsza komórka gruby obrys, najtańsza bez zmiany taryfy — obrys przerywany. Najedź na komórkę, żeby zobaczyć pełny koszt okresu. Kolumna „cena stała” pokazuje, do kiedy oferta gwarantuje cenę, a pigułki przy nazwie oferty (np. „Tarcza −134 zł”, „realnie taniej”) mają dymki z wyjaśnieniem. Na telefonie tabela przewija się w poziomie, a nazwy ofert zostają na miejscu.
- **Linijka statystyk:** zużycie, udział tanich godzin i Tarcza Pstryk (gdy rabat jest większy od zera).
- **Zwinięte sekcje „Ceny i stawki” i „Uwagi do ofert”:** w pierwszej każda liczba jest podana brutto (duży druk), a pod nią netto (mały druk) — stawki dystrybucji na strefę, opłaty stałe, średnia cena energii Pstryk przed i po Tarczy oraz ceny energii i opłaty handlowe ofert; w drugiej warunki i ważność cenników.

Dane bierze z encji integracji, więc niczego nie trzeba konfigurować. Panel pojawia się po dodaniu integracji i znika razem z ostatnim wpisem. Żeby go ukryć, zmień kolejność lub widoczność pozycji w pasku bocznym (przytrzymaj nagłówek paska bocznego lub wybierz „Edytuj pasek boczny”).

**0.7.0 (zmiana łamiąca):** panel to teraz jedna tabela oferta × taryfa (patrz „Panel”). Encja `select` **Sprzedawca** została usunięta — po aktualizacji jej wpis znika z rejestru, więc automatyzacje, szablony i karty odwołujące się do `select.porownanie_taryf_sprzedawca` (polski HA) lub `select.porownanie_taryf_seller` (angielski HA) trzeba poprawić. Sensory mają nowe atrybuty `cena_do`, `znaczniki` i `taryfy`; liczby i pozostałe encje bez zmian.

### Zakładka „Fotowoltaika”

Integracja zawiera symulator fotowoltaiki (PV) z baterią. Dla scenariusza **Pstryk + obecna taryfa dystrybucyjna** porównuje do 9 wariantów systemu (wielkość paneli: 50% / 75% / 100% dostępnej powierzchni dachu × pojemność baterii: 0 / 5 / 10 kWh) i pokazuje dla każdego wariantu: koszt, roczną produkcję, autokonsumpcję (udział energii zużytej na miejscu), zmianę poboru z sieci, oszczędność roczną, okres zwrotu oraz bilans 20-letni. Scenariusz nominalny uwzględnia: wzrost cen prądu (parametr, domyślnie 3%/rok; dotyczy tylko oszczędności, koszty wymian nie rosną), degradację paneli 0,5%/rok, wymianę falownika w roku 12 (koszt 10% wartości PV) i wymianę baterii w roku 15 (koszt 70% wartości baterii), bez dyskonta.

#### Konfiguracja dachu

1. **Adres:** wpisz adres i kliknij „Szukaj” (albo „Z lokalizacji HA”, żeby użyć współrzędnych skonfigurowanych w HA). Po wyszukaniu pojawi się zdjęcie lotnicze działki.
2. **Propozycja połaci:** na podstawie modelu wysokości Geoportalu (NMPT) system zaproponuje połacie dachu. Jeśli propozycja jest trafna, kliknij „Zgadza się” — ⚠️ **model może być starszy niż dom**, więc porównaj go ze zdjęciem.
3. **Wskazanie ręczne:** jeśli propozycja nie trafia, kliknij „Wskaż kalenicę”, a potem oba końce kalenicy na zdjęciu.
4. **Parametry:** nachylenie (domyślnie 35°), maksymalny kWp na płaszczyznę, procent zacieniowania.
5. **Koszty systemu:** zł/kWp (domyślnie 3000) i zł/kWh baterii (domyślnie 2000) to szacunki — wpisz kwoty z rzeczywistej oferty. Zwinięta sekcja „Zaawansowane” zawiera m.in. PR — współczynnik wydajności (ułamek 0,5–1), degradację paneli (%/rok), sprawność magazynu i głębokość rozładowania (%), zwrot niewykorzystanego depozytu (%) oraz rok i koszt (% ceny) wymiany falownika i magazynu; wartości procentowe wpisujesz w %.
6. Kliknij **„Zapisz”**.

Pod tabelą wyników widać etykietę „Z N miesięcy pomiaru, M uzupełnionych” (N — miesiące z pokryciem danymi ≥ 80%, M = 12 − N) i zwiniętą listę pokrycia danymi w każdym miesiącu.

#### Wymagane dane i ograniczenia

- **Zużycie:** co najmniej 6 pełnych miesięcy (minimum 2 w IV–IX, minimum 2 w X–III). Brakujące godziny są uzupełniane z profilu sąsiednich miesięcy i oznaczane ostrzeżeniem `pv_miesiac_uzupelniony:<YYYY-MM>`.
- **Koszty Pstryk:** gdy brakuje godzin, zastępowane średnią z miesiąca (ostrzeżenie `pv_koszt_szacowany`).
- **Ceny RCE:** energia oddana do sieci jest wyceniana wg cen RCE z PSE; gdy ceny brakuje, przyjmuje się 0 zł (ostrzeżenie `pv_brak_rce`).
- **Dach:** obsługiwana jest jedna kalenica (wskazywana kliknięciami). Dystrybucja wg stawek z ustawień integracji (preset Enea Operator 2026).

#### Źródła danych

- **Zużycie i ceny sprzedaży:** Pstryk (już wykorzystywane przez integrację).
- **Nasłonecznienie:** Open-Meteo Archive (na każdą płaszczyznę dachu).
- **Rynkowa Cena Energii (RCE):** PSE — przybliżenie godzinowej ceny RDN, po której Pstryk wycenia energię oddaną.
- **Geocoding, zdjęcia lotnicze, model wysokości (NMPT):** GUGiK / Geoportal.

**Prywatność:** adres i współrzędne trafiają wyłącznie do GUGiK/Geoportalu i Open-Meteo (Pstryk i PSE ich nie dostają). Przycisk „Usuń lokalizację” usuwa je z systemu.

#### Założenia

Rozliczenie **net-billingowe** (wg ustawy OZE i aneksu prosumenckiego Pstryka, 2026; sprawdź warunki u swojego sprzedawcy):

- Energia oddana do sieci jest wyceniana **godzinowo** wg ceny rynkowej (RCE z PSE jako przybliżenie ceny RDN Pstryka); cena ujemna = 0 zł; wartość × 1,23 trafia na depozyt prosumenta.
- U Pstryka depozyt pokrywa energię i opłaty, a nadwyżka (Bonus Lojalnościowy) także dystrybucję; depozyt nie wygasa, więc bilans liczony jest łącznie za 12 miesięcy (wynik nie zależy od miesiąca startu okna), a reszta ponad łączne rachunki liczona jest jako 0 zł (chyba że ustawisz zwrot niewykorzystanego depozytu).
- Bateria ładuje się **wyłącznie** z nadwyżki PV.
- Model bilansuje pobór i produkcję w obrębie godziny, więc liczona autokonsumpcja jest nieco wyższa niż rzeczywista.
- Pogoda z jednego roku — w innym roku uzysk zwykle różni się o ±10%.
- Opłata mocowa jest liczona wg obecnego progu zużycia; po montażu PV pobór może spaść do niższego progu, czego model nie uwzględnia.

### Kody ostrzeżeń

| Kod | Znaczenie |
|---|---|
| `pokrycie_ponizej_95` | Zmierzono mniej niż 95% godzin okresu (np. dziura w danych albo okres jeszcze trwa). Wynik jest niepełny. |
| `okres_krotszy_niz_miesiac` | Okres krótszy niż 28 dni. Opłaty stałe są liczone proporcjonalnie, a Tarcza przypisana proporcjonalnie do zużycia; wynik bywa mylący dla decyzji o taryfie. |
| `tarcza_niezweryfikowana:<rok>` | Użyto parametrów Tarczy z presetu, który nie został potwierdzony w regulaminie (obecnie 2027). |
| `brak_tarczy:<RRRR-MM>` | Dla tego miesiąca żaden preset Tarczy nie obowiązuje; rabat = 0. |
| `stawki_spoza_roku:<rok>` | Okres zawiera odczyty z roku innego niż rok stawek presetu; użyto stawek presetu. |
| `pv_miesiac_uzupelniony:<YYYY-MM>` | Miesiąc uzupełniony z profilu sąsiednich miesięcy (brakujące godziny w symulatorze PV). |
| `pv_koszt_szacowany` | Część godzin miesiąca brakuje w kosztach Pstryk — zastosowana średnia miesiąca. |
| `pv_brak_rce` | Część godzin bez ceny RCE z PSE — eksport wyceniany 0 zł. |

### Dane, odświeżanie i błędy

- Pierwsze pobranie sięga do 24 miesięcy wstecz. Potem odświeżanie co 6 godzin, od ostatniej zapisanej godziny minus 48 h (korekty nadpisują stare wartości).
- Godziny są zapisywane lokalnie w magazynie HA. Do Pstryk wychodzi wyłącznie klucz API i zapytanie o zakres dat.
- 401/403: HA prosi o ponowną autoryzację (nowy klucz). 400/404: naprawa „Endpoint Pstryk odrzuca zapytania”, praca na danych lokalnych. 429: respektowany `Retry-After`. Błąd sieci lub 5xx: dane lokalne zostają, a `dane_z` pokazuje czas ostatniego udanego pobrania.

### Jak liczone są koszty (skrót)

- **Dystrybucja:** stawki zmienne × kWh w strefach (wg zegara ściennego Europe/Warsaw) + opłaty stałe proporcjonalnie do zmierzonych godzin miesiąca, razem z VAT.
- **Sprzedaż Pstryk:** rzeczywiste koszty z API. **Tarcza** jest modelowana wzorem: rabat = nadwyżka średniej miesięcznej ceny ponad limit × zużycie. Dla miesiąca objętego okresem tylko częściowo średnia liczona jest z całego miesiąca, a rabat przypisany proporcjonalnie do kWh.
- **Oferta kompleksowa (Enea) i własny cennik:** ceny netto w strefach wybranej taryfy × kWh + opłata handlowa, z VAT, plus akcyza netto (w podstawie VAT).

### Testy

```bash
python3.14 -m venv .venv && .venv/bin/pip install -r requirements_test.txt
.venv/bin/pytest
```

Testy publiczne używają wyłącznie danych syntetycznych. Testy oznaczone `reference` wymagają prywatnych plików spoza repozytorium (baza `REF_DB` oraz JSON z oczekiwanymi kwotami `REF_EXPECTED`, domyślnie `oczekiwane_referencja.json` obok `REF_DB`) i są pomijane.

---

## English

This integration computes the electricity cost (**gross**) for a period you choose, across *seller × distribution tariff* scenarios, and helps answer two questions:

1. Is **G11**, **G12w**, **G12sezON** or **G13active** cheaper than your current tariff (e.g. G12) with unchanged consumption?
2. Is it worth going back to a seller with a comprehensive contract instead of **Pstryk** dynamic pricing, taking the **Pstryk Shield (Tarcza Pstryk)** rebate into account?

Consumption data and sales costs come from the Pstryk API. Distribution rates come from a preset (Enea Operator 2026: G11, G12, G12w, G12sezON, G13active) that you can edit in the options.

### Important caveats

Read these before trusting a result.

- **Unofficial endpoint.** The integration uses a Pstryk endpoint that is not described in Pstryk's documentation (`.../meter-data/unified-metrics/`). It may change or disappear without notice. When that happens the integration raises a Repair issue ("Pstryk endpoint rejects requests") and keeps calculating from locally stored data (no new hours).
- **The 2027 Pstryk Shield is unverified.** The 2026 preset reproduces an invoice; the 2027 preset comes from a press article, not from Pstryk's terms. The warning `tarcza_niezweryfikowana:2027` accompanies every result that uses it. Check the parameters against the terms and correct them in the options.
- **Distribution rates change every year.** The operator publishes the new tariff in December. The preset is for 2026; for readings from any other year the warning `stawki_spoza_roku:<year>` appears. Update the rates when the tariff changes.
- **Saving the "VAT and rates" or "Shield" options persists ALL values in the form.** Later preset corrections shipped in a newer version (e.g. 2027 rates or a verified 2027 Shield) will not reach you until you change those values by hand or remove and re-add the integration.
- **Consumption is assumed unchanged.** The result assumes you use electricity in the same hours after changing tariff or seller. That is often untrue: if, for example, you charge an EV at 13–15 because that pays off under G12 and dynamic prices, the best pattern under a fixed-price seller or another tariff would differ. The integration does not model this.
- **Meter zone clock.** The operator tariff (item 2.2.12) allows meters whose zone clock stays on winter time (CET) all year unless the meter adjusts itself. The integration uses wall-clock local time. If your meter keeps winter time, in summer the real zones are shifted by one hour (e.g. G12sezON 5–7 and 10–18). This applies to all zoned tariffs.
- **A single month misleads.** A tariff that is more expensive in one month can be cheaper over a year (seasonal differences). **Base a tariff decision on a period of at least 12 months** (the "Year" period or a custom range).
- This is an indicative tool. A result is neither advice nor a guarantee; compare it with your invoices.

### Requirements

- You are a **Pstryk** customer with an API key (in your Pstryk account settings, in the API section) — this is the key the integration asks for when you add it.
- Electricity meter data is available in the Pstryk API.
- Home Assistant **2026.8** or newer.
- **HACS** installed.
- The preset fits the **Enea Operator** area. In another distribution operator's area (DSO) you can override the distribution rates in the options, but the G12w, G12sezON and G13active zone definitions remain Enea's (they are not editable).

### Installation via HACS

1. In Home Assistant open **HACS**, click the **⋮** menu (top right) → **Custom repositories**.
2. Paste `https://github.com/sharezz1/ha-porownanie-taryf` as the repository, choose the type **Integration** and click **Add**.
3. Find **Porównanie taryf** in HACS, click **Download** and confirm.
4. **Restart Home Assistant** (version 2026.8 or newer is required).
5. Go to **Settings → Devices & services → Add integration**, search for **Porównanie taryf** and select it.
6. Paste your **Pstryk API key** (in your Pstryk account settings, in the API section), set the connection type (3f or 1f) and your current tariff, then confirm.
7. A **Porównanie taryf** panel appears in the sidebar. On first run the integration fetches up to 24 months of history, so results may take a moment to show up.

**Manual installation (without HACS):** copy the `custom_components/porownanie_taryf` directory from this repository to `/config/custom_components/` on your Home Assistant, restart it and add the integration as in steps 5–7.

### Configuration

| Field | Meaning |
|---|---|
| Pstryk API key | Checked with a single request for 1 day of data. Stored in the HA configuration and sent to Pstryk only. |
| Connection type | 3f or 1f; affects the fixed component of the distribution fee. |
| Preset | Only Enea Operator 2026 for now. |
| Current tariff | G11, G12, G12w, G12sezON or G13active. Every "difference vs current" is measured against Pstryk + this tariff. |
| G12 cheap hours | Hours at which a cheap hour starts (default 22–6 and 13–15). Applies to G12 only. |

G11 has a single all-day zone (all consumption counts as "cheap", "expensive" = 0). The G12w, G12sezON and G13active zones come from the preset and are not editable in the UI (G12w: peak on working days 6–21, off-peak otherwise plus Saturdays, Sundays and public holidays; G13active: zones depend on the month).

**G12sezON** has two zones: the *recommended-usage* zone (cheap) and *other hours*. The recommended zone depends on the season and is the same every day of the week, weekends and public holidays included:

| Season | Recommended-usage zone (hours from–to, wall-clock) |
|---|---|
| April–September | 4–6 and 9–17 |
| October–March | 22–6 and 11–13 |

Hours follow the wall clock (Europe/Warsaw), i.e. local civil time. G12sezON network rates in the Enea preset are the same as G12 (recommended = like G12 night); only the zone hours differ. They are separate values: overriding the G12 rates in the options does not change the G12sezON rates (and vice versa), so if your rates differ, edit both tariffs. Changing the tariff group at the operator is restricted (in general once per 12 months), so check the terms with your DSO before choosing it.

**Options** (Settings → Devices & services → Porównanie taryf → Configure); saving any step reloads the integration:

- **VAT and distribution rates:** VAT (default 0.23) and all net preset rates.
- **Pstryk Shield:** for 2026 and 2027 — average price limit, basis (gross/net), whether the trading fee counts towards the average, validity dates.
- **Own seller price list:** one price list (besides the built-in comprehensive offers, see "Comprehensive offers"): name, trading fee (PLN/month net), excise duty (PLN/kWh net, included in the VAT base; default 0.005) and net energy prices per zone for the tariffs you choose. A tariff takes part only with all of its zones filled in. An empty name removes the price list.

### Entities

All entities belong to a single device (service) named "Porównanie taryf", so their IDs start with `porownanie_taryf_` (e.g. `select.porownanie_taryf_period`).

**Period controls** (state is restored after a restart):

| Entity | Behaviour |
|---|---|
| `select` Period | Day / Month / Year / Custom range (default Month). |
| `date` Date | The day (or the month/year containing the date, or the start of the range). Defaults to the 1st day of the previous month. |
| `date` Range end | Used only in "Custom range" mode. Defaults to the Date (a one-day range). |

Changing the period recalculates from locally stored data, **without any API calls**. If the range end is before the date, the sensors show state `unknown` and the attribute `powod` = `koniec_przed_data`.

**Sensors** (PLN, gross, `device_class: monetary`, no `state_class`, rounded to 2 places):

| Entity | Meaning |
|---|---|
| `<scenario> — total` | Sales after the Shield + distribution for the scenario. |
| `<scenario> — difference vs current` | The scenario's `total` minus the current scenario's `total`. **Positive = more expensive than now**, negative = cheaper. Not created for the current scenario. |
| `kWh in cheap hours` / `kWh in expensive hours` | Consumption in the cheap and in the remaining zones of the current tariff (kWh). |

The scenarios are *Pstryk + G11*, *Pstryk + G12*, *Pstryk + G12w*, *Pstryk + G12sezON*, *Pstryk + G13active*, the built-in comprehensive offers (see "Comprehensive offers"): *Enea prawo wyboru + G11 / G12 / G12w*, *Enea EneoPewność + G11 / G12 / G12w / G12sezON / G13active*, *Enea Komfort + G11 / G12 / G12w / G12sezON / G13active*, *Enea Fachowiec + G11 / G12 / G12w / G12sezON / G13active*, *Tauron Twój Extra Elektryk 24H + G11 / G12 / G12w*, *Tauron Energia dla natury i pszczół + G11 / G12 / G12w*, *PGE cennik taryfowy + G11 / G12 / G12w*, *Energa Podstawowa 2 lata + G11 / G12 / G12w* and, if you define an own price list, `<price list name> + <tariff>` for the tariffs with a complete set of prices.

**Sensor attributes** (names are ASCII, convenient in templates):

| Attribute | Meaning |
|---|---|
| `okres_od`, `okres_do` | Period bounds (ISO). |
| `pokrycie` | Share of measured hours in the possible hours of the period (0–1). |
| `dane_z` | Time of the last successful API fetch (ISO) or `null`. |
| `scenariusz` | Scenario key, e.g. `pstryk_G12` (only the `total` and `difference` sensors). |
| `etykieta` | Readable scenario name, e.g. `Pstryk + G12` or `Enea EneoPewność + G12`. |
| `grupa` | `pstryk` (dynamic sales) or `kompleksowa` (comprehensive offer, own price list included). |
| `sprzedawca` | Seller name: `Pstryk`, `Enea` or the name of your own price list. |
| `oferta` | Offer name: `prawo wyboru`, `EneoPewność`, `Komfort` or `Fachowiec` (Enea); empty for Pstryk and an own price list. |
| `uwagi` | List of notes on the offer (conditions, price list validity); empty for Pstryk and an own price list. |
| `id_oferty` | Catalogue offer key (e.g. `enea_eneopewnosc_2026`), `cennik` for the own price list, empty for Pstryk (`total` and `difference` sensors). |
| `cena_do` | Until when the offer guarantees a fixed price (e.g. `36 mies.`, `do 09.2027`); empty for offers without a guarantee, Pstryk and an own price list. |
| `znaczniki` | List of `[label, tooltip]` pairs — short offer tags shown in the panel; empty for Pstryk and an own price list. |
| `taryfy` | Ordered list of the tariffs the integration computes (the column order of the panel table). |
| `taryfa` | The scenario's distribution tariff, e.g. `G12`. |
| `obecny` | `true` for the current tariff's scenario. |
| `sprzedaz_przed` | Gross sales before the Shield. |
| `tarcza` | Shield rebate (negative or 0). |
| `sprzedaz_po` | Sales after the Shield (`sprzedaz_przed` + `tarcza`). |
| `dystrybucja` | Gross distribution. |
| `netto` | Total excluding VAT (including excise): sales after the Shield + distribution. |
| `szacunek` | `true` when part of the hours of the month used for the Shield is missing from storage, so the rebate is an estimate. |
| `ostrzezenia` | List of warning codes (see below). |
| `kwh_na_strefe` | Consumption (kWh) per zone of the scenario's tariff. |
| `vat` | VAT rate (fraction, e.g. `0.23`). The price attributes below are on the `total` sensors only and are net amounts (zł/kWh or zł/mies.); only the rates are rounded to 4 decimal places. |
| `stawki_dystrybucji` | Distribution rate per zone: variable component + quality + renewables + cogeneration fees. |
| `oplaty_dystrybucji_mc` | Monthly distribution fees: `sieciowa` (fixed component), `abonament`, `mocowa` (capacity fee). |
| `ceny_energii` | Comprehensive offers and own price list: energy price per zone (zł/kWh). |
| `oplata_handlowa_mc` | Comprehensive offers and own price list: trading fee (zł/mies.). |
| `akcyza_kwh` | Excise PLN/kWh net (subject to VAT): 0 for the catalogue (prices include excise), from the own price list; for Pstryk the period average (`null` without readings). |
| `srednia_cena_energii` | Pstryk only: `przed_tarcza` (before the Shield) and `po_tarczy` (after), average energy price including the service fee (PLN/kWh) over the period; `null` without readings. |
| `powod` | Only when the result is unavailable: `koniec_przed_data`. |

The "kWh" sensors only have `okres_od`, `okres_do`, `pokrycie` and `dane_z`.

### Comprehensive offers

Besides the Pstryk scenarios the integration has a built-in catalogue of comprehensive offers (**Enea**, **Tauron**, **PGE**, **Energa**). This release adds offers for the **Enea Operator** area; more areas are in preparation. All prices are net **including excise duty**; VAT is added to the whole.

**0.6.1:** fix — excise duty for PGE and the own price list is part of the VAT base.

**1. "Prawo wyboru" ("right to choose", `enea_2026_wybor`)** — the tariff for a customer who switched seller and returns to Enea, 2026: trading fee 10.49 PLN/month net.

| Tariff | Energy prices (PLN/kWh net, excise included) |
|---|---|
| G11 | 0.5050 |
| G12 | day 0.5900 · night 0.3486 |
| G12w | peak 0.5050 · off-peak 0.5050 |

- **Source:** "Tariff for electricity for customers of the G tariff groups using the right to choose a seller" (Polish title: "Taryfa dla energii elektrycznej dla klientów z grup taryfowych G korzystających z prawa wyboru sprzedawcy"), Enea S.A. order no. 558/2025 of 16 Dec 2025, in force from 1 Jan 2026 (`https://www.enea.pl/media/6823/taryfa-g-tpapdf.pdf`). It is a commercial price list not approved by the regulator (URE); it has not been verified whether Enea would offer a returning customer this price list rather than the URE tariff or a market offer. Confirm with Enea.
- It covers neither G12sezON nor G13active, so there are no *prawo wyboru + G12sezON* or *+ G13active* scenarios (no entity and no error).
- Under G12w Enea's energy price is the same in peak and off-peak; the gain from G12w then comes from distribution alone.

**2. "EneoPewność" (`enea_eneopewnosc_2026`)** — Enea's market offer, a price list for contracts signed from 1 Oct to 31 Dec 2026, trading fee 15.94 PLN/month net.

| Tariff | Energy prices (PLN/kWh net, excise included) |
|---|---|
| G11 | 0.4950 |
| G12 | day 0.5736 · night 0.3365 |
| G12w | peak 0.6464 · off-peak 0.3459 |
| G12sezON | other hours 0.5841 · recommended usage 0.3465 |
| G13active | ograniczanie 0.6435 · pozostałe 0.4950 · pobór 0.2772 |

- **Fee and duration:** the energy price and the trading fee are fixed for **36 months**. The 15.94 PLN/month net fee applies to e-invoicing (a paper invoice costs more: 20.01 PLN net) and includes the "Elektryk" (electrician) service, which cannot be detached from the offer.
- **Tariff group condition:** when the contract is concluded as part of a seller change, the distribution tariff group billed immediately before the change must be the same as the group chosen in the new contract. If you have G12 today and want another group (e.g. G12sezON), change the group at the operator first; a seller change alone will not do.
- **Price list validity:** it applies to contracts signed from 1 Oct to 31 Dec 2026, with prices fixed for 36 months.
- **Source:** the EneoPewność 36-month price list (no. EP36010330_G) and the offer's terms of 1 Oct 2026, `https://www.enea.pl/eneopewnosc`. It is a market offer; confirm the terms with Enea before deciding.

**2a. "Komfort" (`enea_komfort_2026`)** — Enea's market offer, contracts signed from 2 Nov to 31 Dec 2026, trading fee 12.19 PLN/month net (e-invoice; 16.25 PLN net on paper), no "Elektryk" service.

| Tariff | Energy prices (PLN/kWh net, excise included) |
|---|---|
| G11 | 0.5000 |
| G12 | day 0.5795 · night 0.3399 |
| G12w | peak 0.6529 · off-peak 0.3494 |
| G12sezON | other hours 0.5900 · recommended usage 0.3500 |
| G13active | ograniczanie 0.6500 · pozostałe 0.5000 · pobór 0.2800 |

- The energy price is fixed for **36 months**; the tariff-group condition is the same as for EneoPewność. **Source:** `https://www.enea.pl/enea-komfort`. The PLN 100 promotional bonus is not included.

**2b. "ENERGIA+ Fachowiec" (`enea_fachowiec_2026`)** — Enea's market offer, contracts signed from 2 Nov to 31 Dec 2026. Energy prices are the same as in Komfort; the trading fee is 20.81 PLN/month net with an e-invoice (24.88 PLN net on paper) in the Komfortowy variant, which covers up to 3 handyman call-outs a year. The Rozszerzony variant (plumber, glazier) costs 1 PLN net more (21.81 PLN) at the same energy prices — the catalogue holds the Komfortowy variant.

- The energy price is fixed for **36 months**. **Source:** price lists EF36120330_G and EF36130330_G, `https://www.enea.pl/fachowiec`. The PLN 100 bonus is not included.

**3. "Twój Extra Elektryk 24H" (Extra Electrician 24H, `tauron_extra_2026`)** — a Tauron offer for customers outside the TAURON Dystrybucja area (the Enea Operator area included); the contract must be signed from 1 to **31 Oct 2026**, prices and rates are fixed until **30 Sep 2027**; trading fee 6.80 PLN/month net (8.36 PLN gross).

| Tariff | Energy prices (PLN/kWh net, excise included) |
|---|---|
| G11 | 0.5020 |
| G12 | day 0.5480 · night 0.4180 |
| G12w | peak 0.6270 · off-peak 0.4180 |

- The fee includes the price-stability guarantee and the "Elektryk 24H" service; early termination carries no fee.
- **Source:** the "Prąd z Twoim Extra Elektrykiem 24H" price list (Q4 2026), `https://www.tauron.pl/-/media/offer-documents/produkty/2026/10-2026/twoj-extra-elektryk/exp/EE-GD-GSC-B-Extra-E24D-TS-Ek-1-q4.ashx`; sales funnel: `https://www.tauron.pl/dla-domu/prad/zmiensprzedawce/lejek?offer=elektryk_extra&contract=1`.
- Excise duty is not stated explicitly in the price list; the net prices are assumed to include it (gross = net × 1.23) — to be confirmed with the seller.

**4. "Energia dla natury i pszczół" (Energy for Nature and Bees, `tauron_natura_2026`)** — a Tauron offer (with a renewable-energy-origin certificate); the contract must be signed by **31 Oct 2026**, prices and rates are fixed until **30 Sep 2029**; trading fee **0 PLN/month until 31 Dec 2026, then 25.61 PLN/month net from 1 Jan 2027**.

| Tariff | Energy prices (PLN/kWh net, excise included) |
|---|---|
| G11 | 0.4999 |
| G12 | day 0.5457 · night 0.4163 |
| G12w | peak 0.6244 · off-peak 0.4163 |

- **Important when reading a result:** the calculation uses the target fee of **25.61 PLN/month**, so for the 2026 months (fee 0 during the promotion) the panel shows this offer about 31.50 PLN/month gross more expensive than it really is.
- Early-termination fee: up to 94.50 PLN.
- **Source:** the "Energia dla natury i pszczół" price list (Q4 2026), `https://www.tauron.pl/-/media/offer-documents/produkty/2026/10-2026/energia-dla-natury-i-pszczol/exp/EE-GD-GSC-B-eCert-ule-TS-Ek-3-q4.ashx`; sales funnel: `https://www.tauron.pl/dla-domu/prad/zmiensprzedawce/lejek?offer=pszczoly_natura&contract=3`.

**5. "Cennik taryfowy" GT-PA (`pge_taryfowy_gtpa`)** — PGE Obrót's tariff price list for G-group customers using the right to choose a seller (areas: Enea Operator, Energa-Operator, TAURON Dystrybucja; in the PGE Dystrybucja area PGE has different prices), in force since 1 Aug 2025, open-ended — **no price-stability guarantee**; trading fee 9.99 PLN/month net (12.29 PLN gross).

| Tariff | Energy prices (PLN/kWh net, excise included) |
|---|---|
| G11 | 0.6220 |
| G12 | day 0.7025 · night 0.4417 |
| G12w | peak 0.7220 · off-peak 0.5077 |

- Mind the convention: the price list quotes prices without excise — 0.005 PLN/kWh was added to the table (excise is in the VAT base, e.g. G11 gross (0.6170 + 0.005) · 1.23 = 0.7651), so, as with the other catalogue offers, prices include excise. The G12N group from PGE's list has no Enea Operator counterpart and is skipped.
- **Source:** the GT-PA tariff price list (since 1 Aug 2025), `https://www.pge-obrot.pl/content/download/f9c840579ac156bf0860aefc6f0c846a/file/cennik-taryfowy-gtpa-082025.pdf`; the list of DSOs covered by the comprehensive contract: `https://www.pge-obrot.pl/content/download/f7dc6a2d2dc57624a76988b2dee26604/file/lista-operatorow-01.02.2026.pdf`.

**6. "Podstawowa 2 lata" (Basic 2 years, `energa_podstawowa_2026`)** — an Energa offer: the contract can be signed until **31 Dec 2026**, terms are fixed for **24 months**; trading fee 16.99 PLN/month net (20.90 PLN/month gross with e-invoicing; 25.90 PLN gross with a paper invoice). One price for both G12 and G12w.

| Tariff | Energy prices (PLN/kWh net, excise included) |
|---|---|
| G11 | 0.5000 |
| G12 | day 0.6080 · night 0.4037 |
| G12w | peak 0.6080 · off-peak 0.4037 |

- The terms quote gross prices only (0.6150 / 0.7478 / 0.4966 PLN/kWh); the net values are gross ÷ 1.23 (±0.0001). After the 24 months the standard price list applies.
- **Source:** the "Podstawowa 2 lata" terms (since 16 Feb 2026), `https://www.energa.pl/dam/jcr:0767b1ed-5ea1-467d-9828-4905845ffc2b/Regulamin%20naszej%20oferty%20Podstawowa%202%20lata%20obowiązujący%20od%2016%20lutego%202026%20roku.pdf`.

Other notes:

- Catalogue scenarios have `grupa` = `kompleksowa`, `sprzedawca` = the seller's name (`Enea`, `Tauron`, `PGE`, `Energa`), and the offers are told apart by the `oferta` attribute and the scenario key. An own price list has the same `grupa`, its name as `sprzedawca` and an empty `oferta`; all of them can exist at once.
- Price list validity: "prawo wyboru" — 2026; "EneoPewność" — contracts from 1 Oct to 31 Dec 2026; "Komfort" and "Fachowiec" — contracts from 2 Nov to 31 Dec 2026; "Twój Extra Elektryk 24H" and "Energia dla natury i pszczół" — contracts until 31 Oct 2026; "Podstawowa 2 lata" — contracts until 31 Dec 2026; PGE's "Cennik taryfowy" — open-ended.

**Upgrading from v0.3: the comprehensive-offer entities are renamed.** The scenario key now contains the offer id: `kompleksowa_G12` became `kompleksowa_enea_2026_wybor_G12` (likewise for G11, G12w, and for both the `razem`/total and `roznica`/difference entities). After the update the old Enea-offer entities disappear from the registry and new ones, with new IDs, are created in their place. **Update any automations, templates and cards that referenced the old entities**. Pstryk and own-price-list entities are unchanged.

### "Tariff comparison" panel

The integration adds a **Porównanie taryf** panel (always in Polish, as Pstryk and Enea operate only in Poland) to the HA sidebar by itself (scale icon, visible to all users). Layout, top to bottom:

- **Period bar:** Day / Month / Year / Range, ←/→ arrows and the date fields for a range.
- **Warnings** (e.g. incomplete data) — a short list above the table.
- **Answer line:** the cheapest offer with its tariff and how many zloty less than the current contract. When the saving requires changing the tariff at the grid operator, the panel shows the best option without a tariff change and, next to it, the result after the change. The option without a tariff change is shown first only when its own saving is at least 1%. When no option is at least 1% cheaper, it says "Twoja umowa jest najtańsza" (your contract is the cheapest), with a "różnice poniżej 1%" (differences below 1%) note when something is close.
- **Offer × tariff table:** a row is an offer (Pstryk, catalogue offers, your own price list), a column is a distribution tariff. A cell shows the difference against the current contract in PLN: green — cheaper, red — more expensive (the stronger the colour, the bigger the difference), grey with "≈" — a difference below 1%. The current contract is labelled "teraz" (now), the cheapest cell has a thick outline, the cheapest one without a tariff change a dashed outline. Hover a cell for the full cost of the period. The "cena stała" (fixed price) column shows until when the offer guarantees its price, and the pills next to an offer name (e.g. "Tarcza −134 zł", "realnie taniej") have explanatory tooltips. On a phone the table scrolls horizontally while the offer names stay in place.
- **Statistics line:** consumption, share of cheap hours and Pstryk Shield (when the rebate is above zero).
- **Collapsed "Ceny i stawki" (prices and rates) and "Uwagi do ofert" (notes on offers) sections:** in the first every number is shown gross (large) with the net value below it (small) — distribution rates per zone, fixed fees, Pstryk's average energy price before and after the Shield, and the offers' energy prices and trading fees; in the second the conditions and price list validity.

It reads everything from the integration's entities, so there is nothing to configure. The panel appears once the integration is added and disappears with the last config entry. To hide it, edit the sidebar (press and hold the sidebar title, or choose "Edit sidebar") and turn the item off.

**0.7.0 (breaking change):** the panel is now a single offer × tariff table (see "Panel"). The **Sprzedawca** (seller) `select` entity was removed — after the update its registry entry disappears, so automations, templates and cards that referenced `select.porownanie_taryf_seller` (English HA) or `select.porownanie_taryf_sprzedawca` (Polish HA) must be fixed. Sensors have new attributes `cena_do`, `znaczniki` and `taryfy`; the figures and the other entities are unchanged.

### "Photovoltaic" (PV) tab

The integration includes a photovoltaic (PV) simulator with battery storage. For the scenario **Pstryk + your current distribution tariff**, it compares up to 9 system variants (panel size: 50% / 75% / 100% of available roof area × battery capacity: 0 / 5 / 10 kWh) and displays for each: cost, yearly production, self-consumption (share of energy used on-site), change in grid draw, annual savings, payback period and 20-year balance. The nominal scenario includes: electricity price growth (a parameter, 3%/yr by default; it applies to savings only, replacement costs do not grow), panel degradation 0.5%/yr, inverter replacement in year 12 (10% of PV cost) and battery replacement in year 15 (70% of battery cost), without discounting.

#### Roof setup

1. **Address:** type an address and click „Szukaj” (Search), or „Z lokalizacji HA” (From HA location) to use the coordinates configured in HA. After the search, an aerial image of the plot appears.
2. **Roof plane proposal:** based on Geoportal's height model (NMPT), the system proposes roof planes. If the proposal is correct, click „Zgadza się” (Agree) — ⚠️ **the model may be older than your house**, so compare it with the image.
3. **Manual indication:** if the proposal is off, click „Wskaż kalenicę” (Mark the ridge), then click both ends of the ridge on the image.
4. **Parameters:** tilt (default 35°), maximum kWp per plane, shading percentage.
5. **System costs:** PLN/kWp (default 3000) and PLN/kWh of battery (default 2000) are estimates — enter the amounts from your actual quote. The collapsed „Zaawansowane” (Advanced) section holds, among others, PR — the performance ratio (a fraction, 0.5–1), panel degradation (%/year), storage efficiency and depth of discharge (%), the refund share of the unused deposit (%), and the year and cost (% of the price) of replacing the inverter and the storage; percentage values are entered as %.
6. Click **„Zapisz” (Save)**.

Below the results table a label „Z N miesięcy pomiaru, M uzupełnionych” (N months measured, M filled in) is shown (N — months with data coverage ≥ 80%, M = 12 − N), plus a collapsed list of the data coverage of each month.

#### Required data and limitations

- **Consumption:** at least 6 full months (minimum 2 in April–September, minimum 2 in October–March). Missing hours are filled from neighbouring months' profiles and flagged with `pv_miesiac_uzupelniony:<YYYY-MM>`.
- **Pstryk costs:** when hours are missing, the average for that month is used (warning `pv_koszt_szacowany`).
- **RCE prices:** energy fed into the grid is valued at RCE prices from PSE; when a price is missing, 0 PLN is used (warning `pv_brak_rce`).
- **Roof:** one ridge is supported (marked by clicks). Distribution rates from your integration settings (Enea Operator 2026 preset).

#### Data sources

- **Consumption and sales prices:** Pstryk (already used by the integration).
- **Irradiance:** Open-Meteo Archive (per roof plane).
- **Rynkowa Cena Energii (RCE, market energy price):** PSE — an approximation of the hourly day-ahead (RDN) price at which Pstryk values energy fed into the grid.
- **Geocoding, aerial images, height model (NMPT):** GUGiK / Geoportal.

**Privacy:** address and coordinates go only to GUGiK/Geoportal and Open-Meteo (Pstryk and PSE do not receive them). The „Usuń lokalizację” (Remove location) button removes them from the system.

#### Assumptions

**Net-billing** settlement (per the Polish Renewable Energy Act and Pstryk's prosumer annex, 2026; check the terms with your own supplier):

- Energy fed into the grid is valued **hourly** at the market price (RCE from PSE as an approximation of Pstryk's RDN price); a negative price = 0 PLN; the value × 1.23 goes into the prosumer deposit.
- With Pstryk, the deposit covers energy and fees, and the surplus (Pstryk's „Bonus Lojalnościowy”) also covers distribution; the deposit does not expire, so the balance is computed over the whole 12 months (the result does not depend on the month the window starts) and any remainder above the total bills is counted as 0 PLN (unless you set a refund share for the unused deposit).
- Battery charges **only** from PV surplus.
- The model balances consumption and production within each hour, so the calculated self-consumption is slightly higher than the real one.
- Weather from a single year — in another year the yield usually differs by ±10%.
- The capacity fee is calculated at your current consumption tier; after installing PV your draw may drop to a lower tier, which the model does not account for.

### Warning codes

| Code | Meaning |
|---|---|
| `pokrycie_ponizej_95` | Fewer than 95% of the period's hours were measured (e.g. a data gap or a period still in progress). The result is incomplete. |
| `okres_krotszy_niz_miesiac` | The period is shorter than 28 days. Fixed fees are prorated and the Shield is assigned proportionally to consumption; the result can mislead a tariff decision. |
| `tarcza_niezweryfikowana:<year>` | Shield parameters come from a preset not confirmed in the terms (currently 2027). |
| `brak_tarczy:<YYYY-MM>` | No Shield preset applies to that month; rebate = 0. |
| `stawki_spoza_roku:<year>` | The period contains readings from a year other than the preset's rates year; the preset rates were used. |
| `pv_miesiac_uzupelniony:<YYYY-MM>` | Month filled from neighbouring months' profiles (missing hours in the PV simulator). |
| `pv_koszt_szacowany` | Part of the month's hours are missing from Pstryk costs — month average was used. |
| `pv_brak_rce` | Part of the hours have no RCE price from PSE — export valued at 0 PLN. |

### Data, refresh and errors

- The first fetch goes back up to 24 months. After that it refreshes every 6 hours, from the last stored hour minus 48 h (corrections overwrite old values).
- Hours are stored locally in HA storage. Only the API key and a date-range request leave your instance, to Pstryk.
- 401/403: HA asks for re-authentication (a new key). 400/404: the "Pstryk endpoint rejects requests" repair, working from local data. 429: `Retry-After` is respected. Network error or 5xx: local data is kept and `dane_z` shows the last successful fetch.

### How costs are computed (short)

- **Distribution:** variable rates × kWh per zone (by Europe/Warsaw wall-clock time) + fixed fees prorated by the measured share of the month's hours, including VAT.
- **Pstryk sales:** actual costs from the API. The **Shield** is modelled by a formula: rebate = the amount by which the monthly average price exceeds the limit × consumption. For a month covered only partly by the period, the average is computed over the whole month and the rebate is assigned proportionally to kWh.
- **Comprehensive offer (Enea) and own price list:** net prices per zone of the chosen tariff × kWh + trading fee, with VAT, plus net excise duty (included in the VAT base).

### Tests

```bash
python3.14 -m venv .venv && .venv/bin/pip install -r requirements_test.txt
.venv/bin/pytest
```

Public tests use synthetic data only. Tests marked `reference` need private files kept outside the repository (the `REF_DB` database and a JSON with expected amounts, `REF_EXPECTED`, by default `oczekiwane_referencja.json` next to `REF_DB`) and are skipped.
