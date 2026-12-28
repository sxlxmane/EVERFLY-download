# Podziękowania i licencje

Kod EVERFLY: GNU GPL, wersja 2 lub nowsza (`LICENSE`). Gra jako całość (z modelem Su-57) jest rozpowszechniana na GNU GPL 3 (`LICENSE-GPL3.txt`). Rzeczy innych autorów mają własne licencje, wypisane niżej.
Licencje modeli sprawdzone u źródeł 22 grudnia 2026.

- **F-16** (kadłub, kokpit, pilot, uzbrojenie, malowania): FlightGear F-16 Viper, Erik Hofman, Nikolai V. Chr.
  i współautorzy (lista w `assets/f16c/AUTORZY.txt`), licencja GNU GPL 2.0 lub nowsza (`assets/f16c/LICENSE`)
  https://github.com/NikolaiVChr/f16, wersja c369cc2
  Przerobione dla EVERFLY w grudniu 2026: wygładzony kształt, nowe mapy powierzchni, osobno malowane
  boki, własne ekrany. Przeróbkę odtwarzają skrypty w `tools/f16`.
  Uwaga: kto dostanie grę, ma prawo dostać też jej źródła na tej samej licencji.
- **KC-135R** (tankowiec): FlightGear KC-137R, J Maverick 16, Josh Davidson, Innis Cunningham i współautorzy (lista w
  `assets/kc135/AUTORZY.txt`), licencja GNU GPL 2.0 (`assets/kc135/LICENSE`), https://github.com/JMaverick16/KC-137R, wersja 4bec312
  Zmienione wymiary i nowy wysięgnik: `tools/kc135/make.py`.
- **Inter Tight** (czcionka), The Inter Project Authors, SIL Open Font License 1.1 (`ui/fonts/OFL.txt`)
- Dane aerodynamiczne: NASA TP-1538 (Nguyen i in., 1979), w postaci z książki
  Stevens i Lewis, „Aircraft Control and Simulation".
- **Silnik F-16, kabina, podwozie, opór powietrza, deszcz, grzmoty, oddech i głos ostrzeżeń**: nagrania z tego samego projektu FlightGear F-16,
  GNU GPL 2.0 lub nowsza, oczyszczone i zapętlone skryptem `tools/f16/sounds.py`.
- **Sygnały ostrzegacza radarowego i głowicy Sidewindera**: obliczone w `tools/dzwiek/sygnaly.py`; w prawdziwym samolocie też są elektroniczne.
- **Nagrania z Freesound** (freesound.org), starsze, wszystkie CC0: huk naddźwiękowy z „Sonic Boom" (qubodup, 182050, z filmu rządu USA),
  „Breaking the sound barrier" (thenudo, 134829) i „Sonic boom from Falcon 9 rocket landing" (g0ggs, 668561), złożony w `tools/boom.py`.
  Katapulta i spadochron: „B-52 Ejection Seat” (craigsmith, 437929), „Rocket Launch” (qubodup, 182794, z filmu rządu USA; także starty rakiet APKWS, AIM-9X i AIM-120),
  „Solo Skydive Interior Plane and Freefall” (DangerLaef, 811077), „Paraglider Taking Off” (rylandbrooks, 328102) i
  „RAH Flapping Fabric 3” (_earthbound_, 57280), złożone w `tools/eject_sound.py`.
- **Nagrania z Freesound z 24 grudnia 2026**: broń, wybuchy, silniki, wiatr, grad i menu. Licencje sprawdzone na stronie każdego nagrania
  (CC0 1.0: creativecommons.org/publicdomain/zero/1.0, CC BY: creativecommons.org/licenses/by/3.0 i /4.0). Wszystkie zostały przycięte, zmieszane i przerobione
  w `tools/dzwiek` (`walka.py`, `silniki.py`, `drobne.py`). Większość to nagrania rzeczy podobnych, nie tych samych; co jest czym, mówi `combat/CZYTAJ.md`.
- „Su-57 Howl”, FighterJet_Lover, CC0 1.0, https://freesound.org/people/FighterJet_Lover/sounds/682533/ → silniki Su-57 z przodu (su57_front_full; prawdziwy Su-57)
- „Jet SU rec-2”, Zabuhailo, CC BY 4.0, https://freesound.org/people/Zabuhailo/sounds/362268/ i „Jet SU rec-1”, https://freesound.org/people/Zabuhailo/sounds/362269/
  → silniki Su-57 z tyłu, w dopalaczu, na biegu jałowym i w kabinie (su57_*; samolot Suchoja, typ niepodany). Przycięte, wyrównane i zmieszane z wysokimi tonami i trzaskiem z nagrań F-22 poniżej (104883, 147819, 322178)
<!-- dzwieki: poczatek -->
- „USAT BOMB.wav”, sandyrb, CC BY 4.0, https://freesound.org/people/sandyrb/sounds/35643/ → wybuchy bomb (big_*)
- „Nissan Maxima burnout (04-25-2009).wav”, audible-edge, CC0 1.0, https://freesound.org/people/audible-edge/sounds/71740/ → opony przy przyziemieniu (chirp)
- „Quarry blasting.wav”, juskiddink, CC BY 4.0, https://freesound.org/people/juskiddink/sounds/82682/ → wybuchy ze średniej odległości i dalekie, echo dział (…_mid, blast_far, shilka_far)
- „LightClunk1.wav”, BMacZero, CC0 1.0, https://freesound.org/people/BMacZero/sounds/94129/ → zamki belek i drzwi komór (release, bay)
- „Afterburner sound.wav”, StoneyJ, CC0 1.0, https://freesound.org/people/StoneyJ/sounds/104883/ → zapłon dopalacza (lit, lit_in), silniki F-22 z przodu i w dopalaczu (f22_front_full, f22_burner; to Phantom, nie F-22), domieszka w dopalaczu F-35 (f35_burner)
- „Bullet passbys.wav”, Audionautics, CC BY 3.0, https://freesound.org/people/Audionautics/sounds/134024/ → pocisk obok (by_shell)
- „F-18-flybys--1m3s.wav”, Ears68, CC0 1.0, https://freesound.org/people/Ears68/sounds/147819/ → silniki F-22 z tyłu (f22_back_full; to F/A-18, nie F-22)
- „120527 09 Dynamite 4.WAV”, Evan Cruder, CC0 1.0, https://freesound.org/people/Evan%20Cruder/sounds/160798/ → echo wybuchów (…_mid, blast_far)
- „Eurofighter afterburner woomph”, surrey_film, CC0 1.0, https://freesound.org/people/surrey_film/sounds/162242/ → zapłon dopalacza, dopalacz wrogów (lit, lit_in, mig_burner)
- „F-35B Jet Vertical Landing.flac”, qubodup, CC0 1.0, https://freesound.org/people/qubodup/sounds/162439/ → silnik F-35: wszystkie pętle (f35_*); to F-35B w zawisie i po lądowaniu
- „Navy MK 15 Phalanx CIWS Anti-Air Fast Burst”, qubodup, CC0 1.0, https://freesound.org/people/qubodup/sounds/163119/ → działko M61 (gun_*, m61)
- „Metal_Hit_01.wav”, dheming, CC BY 4.0, https://freesound.org/people/dheming/sounds/177781/ → metal przy zrzucie, flarach i trafieniach (release, pop, puff, struck, thud)
- „Launching Anti-Tank Missiles.flac”, qubodup, CC0 1.0, https://freesound.org/people/qubodup/sounds/184274/ → starty rakiet Maverick, HARM, Kub i Igła (mav_launch, harm_launch, sam_launch, igla_launch)
- „Tanks Shooting.flac”, qubodup, CC0 1.0, https://freesound.org/people/qubodup/sounds/189344/ → działo czołgu (dzialo)
- „Explosive.flac”, qubodup, CC0 1.0, https://freesound.org/people/qubodup/sounds/189778/ → wybuchy pojazdów, samolotów, bomb i małych głowic, trafienia, strzał w silniku (car_*, jet_*, big_*, hit_*, struck, bang)
- „Far Away Rocket Launch”, qubodup, CC0 1.0, https://freesound.org/people/qubodup/sounds/211617/ → start z daleka (launch_far)
- „ps_fast_flighby_01.wav”, laribum, CC0 1.0, https://freesound.org/people/laribum/sounds/215447/ → rakieta obok (by_missile1)
- „PracticeScramble.WAV”, daveincamas, CC BY 4.0, https://freesound.org/people/daveincamas/sounds/221667/ → silniki F-15E (f15_*)
- „Ignite Road Flare Cars Echo Sewer.wav”, captainvince, CC BY 3.0, https://freesound.org/people/captainvince/sounds/223550/ → flary (pop)
- „Tank Shots”, qubodup, CC0 1.0, https://freesound.org/people/qubodup/sounds/239135/ → działo czołgu (dzialo)
- „Dynamite explosion in the mountain”, felix.blume, CC0 1.0, https://freesound.org/people/felix.blume/sounds/251401/ → echo wybuchów (…_mid, blast_far)
- „Real explosions Real gunshots.wav”, The_Sound_Side, CC0 1.0, https://freesound.org/people/The_Sound_Side/sounds/262436/ → wybuchy bomb, pojazdów i samolotów, start rakiety Kub, rozbicie (big_*, car_*, jet_*, sam_launch, crash)
- „Road flare - lighting1”, wchrapcynski, CC BY 4.0, https://freesound.org/people/wchrapcynski/sounds/317833/ → flary (pop)
- „F16 fighter jet start up.aif”, ikbenraar, CC0 1.0, https://freesound.org/people/ikbenraar/sounds/322178/ → F-22 na jałowym (f22_front_idle, f22_back_idle; to F-16, nie F-22)
- „F15 Eagle flyover.wav”, klangfabrik, CC0 1.0, https://freesound.org/people/klangfabrik/sounds/324370/ → silniki F-15E (f15_front_full, f15_back_full)
- „ROAD FLARE.wav”, frankelmedico, CC0 1.0, https://freesound.org/people/frankelmedico/sounds/348766/ → flary (pop)
- „Wind is blowing into the grass on the top of the hill. (Venezuela, Gran Sabana)”, felix.blume, CC0 1.0, https://freesound.org/people/felix.blume/sounds/376965/ → wiatr (wind)
- „Bullet Crack.wav”, morganpurkis, CC0 1.0, https://freesound.org/people/morganpurkis/sounds/386854/ → pocisk obok (by_shell)
- „Landing Gear”, 77Pacer, CC0 1.0, https://freesound.org/people/77Pacer/sounds/425273/ → drzwi komór uzbrojenia (bay)
- „F35 Jet Low-Flyby.mp3”, johnnythesalesman, CC BY 3.0, https://freesound.org/people/johnnythesalesman/sounds/431473/ → wzór barwy dopalacza F-35 (f35_burner)
- „F/A18 Hornet flyover”, johnaudiotech, CC0 1.0, https://freesound.org/people/johnaudiotech/sounds/434058/ → silniki wrogich samolotów (mig_*)
- „G08-04-F100 Jet Passes.wav”, craigsmith, CC0 1.0, https://freesound.org/people/craigsmith/sounds/437867/ → rakieta obok (by_missile3)
- „Big dynamite explosion in an open mine (Chile)”, felix.blume, CC0 1.0, https://freesound.org/people/felix.blume/sounds/475780/ → niski pomruk wybuchów, dział i startów (big_*, blast_far, dzialo, sam_launch, crash)
- „Wood and metal clanking.wav”, bouncyballblue, CC0 1.0, https://freesound.org/people/bouncyballblue/sounds/529393/ → zamki belek (release)
- „Lighting a Fire”, plasterbrain, CC0 1.0, https://freesound.org/people/plasterbrain/sounds/534702/ → ogień (car_*, jet_*, crash)
- „Large metal sheet hitting.”, SoundsnapFX, CC BY 3.0, https://freesound.org/people/SoundsnapFX/sounds/583955/ → blacha przy trafieniach i strzale w silniku (struck, bang)
- „Explosive works.wav”, tosha73, CC BY 4.0, https://freesound.org/people/tosha73/sounds/584594/ → wybuchy bomb i dalekie (big_*, blast_far)
- „M61A2 Minigun”, Seidhepriest, CC0 1.0, https://freesound.org/people/Seidhepriest/sounds/611449/ → działko 25 mm samolotu F-35 (gun25_*)
- „C-RAM - Firing (+ Echo).mp3”, gurkenjaeger13, CC0 1.0, https://freesound.org/people/gurkenjaeger13/sounds/621817/ → działko M61 (gun_*)
- „Eurofighter Typhoon Flyby 005 – Close Proximity”, TimoSchmied, CC BY 4.0, https://freesound.org/people/TimoSchmied/sounds/640505/ → rakieta obok (by_missile2)
- „S18-12 Shells overhead with explosions.wav”, craigsmith, CC0 1.0, https://freesound.org/people/craigsmith/sounds/675586/ → świst bomby (whistle)
- „S09-15 Falling rock & dirt debris.wav”, craigsmith, CC0 1.0, https://freesound.org/people/craigsmith/sounds/675728/ → spadająca ziemia, folia dipoli (big_*, car_*, puff, thud, crash)
- „S37-27 Various side swipes and metallic crashes; fire or steam.wav”, craigsmith, CC0 1.0, https://freesound.org/people/craigsmith/sounds/675850/ → gnący się metal (car_*, crash)
- „S31-15 Shooting gallery; hitting metal targets.wav”, craigsmith, CC0 1.0, https://freesound.org/people/craigsmith/sounds/675951/ → trafienia w samolot (struck)
- „Big falling debris (crash)”, xkeril, CC0 1.0, https://freesound.org/people/xkeril/sounds/703247/ → odłamki (car_*, jet_*, hit_*, crash)
- „Fall debris (crash)”, xkeril, CC0 1.0, https://freesound.org/people/xkeril/sounds/703248/ → odłamki (car_*, jet_*, hit_*, crash)
- „flyover”, cognito perceptu, CC0 1.0, https://freesound.org/people/cognito%20perceptu/sounds/723183/ → silniki F-15E z przodu (f15_front_full)
- „Gunshot 500m Pine Forest High Quality”, modusmogulus, CC0 1.0, https://freesound.org/people/modusmogulus/sounds/734093/ → trzask wybuchów, zrzut, flary, start AIM-9X (…_near, release, pop, puff, struck, fox9)
- „Explosion Pine Forest 200m”, modusmogulus, CC0 1.0, https://freesound.org/people/modusmogulus/sounds/734094/ → wybuchy ze średniej odległości (…_mid)
- „Real explosion recording (new year's eve, no effects)”, modusmogulus, CC0 1.0, https://freesound.org/people/modusmogulus/sounds/784163/ → trzask wybuchów, zrzut, flary, start AIM-120 (…_near, release, pop, puff, struck, fox120)
- „F15 Eagles”, cognito perceptu, CC0 1.0, https://freesound.org/people/cognito%20perceptu/sounds/817465/ → silniki F-15E i dopalacz (f15_back_full, f15_burner)
- „M142 Himars”, Longclaw999, CC0 1.0, https://freesound.org/people/Longclaw999/sounds/844126/ → starty rakiet HARM i Kub, start z daleka (harm_launch, sam_launch, launch_far)
- „Hail_car_indoor”, nicotep, CC0 1.0, https://freesound.org/people/nicotep/sounds/849019/ → grad (hail)
- „Autocannon Three Shot Burst”, qubodup, CC0 1.0, https://freesound.org/people/qubodup/sounds/854186/ → działka Szyłki, MiG-a, Su i wozów (shilka, gsh, auto30)
- „M142 HIMARS Rocket Launch 8”, qubodup, CC0 1.0, https://freesound.org/people/qubodup/sounds/854476/ → starty rakiet AIM-9X, AIM-120, Maverick, HARM i Kub
- „Mine Clearing Line Charge Launch”, qubodup, CC0 1.0, https://freesound.org/people/qubodup/sounds/854511/ → starty rakiet AIM-9X, AIM-120, HARM i Igła
- „Real Bullet Flyby Sound”, qubodup, CC0 1.0, https://freesound.org/people/qubodup/sounds/855248/ → pocisk obok (by_shell)
- „EOD Explosion”, qubodup, CC0 1.0, https://freesound.org/people/qubodup/sounds/855798/ → wybuchy z bliska, zrzut, flary, trafienia, strzał w silniku (big_*, car_*, hit_*, release, pop, puff, struck, bang, thud)
<!-- dzwieki: koniec -->
- **Głosy i sygnały ostrzeżeń F-22 i F-35** (f22_v_*, f35_v_*): z projektów FlightGear, z których są modele tych samolotów
  (racerretrocoder/Flightgear-F-22A-Raptor, PaoloAmoroso/F-35A), GNU GPL 2.0, przycięte i wyrównane w `tools/dzwiek/glosy.py`.
  Projekty nie podają, skąd mają te nagrania.
- „Interface Sounds”, Kenney (www.kenney.nl), CC0 1.0, https://opengameart.org/content/interface-sounds → kliknięcia w menu (tick z tick_001, open z toggle_002)
- **Muzyka** w menu i na szkoleniu: „Incursion” i „Superwave”, 1000 Handz (1000handz.com), CC BY 4.0, https://creativecommons.org/licenses/by/4.0/ ,
  https://freemusicarchive.org/music/1000-handz/cc-by-free-to-use-drum-bass-instrumentals/incursion/ i …/superwave/ . Bez zmian, tylko ściszone.
- **Walka**: obrazy strzałów, wybuchów, dymu i śladów wygenerowane w `tools/fx.py`; pojazdy, drony i poligon zbudowane
  w kodzie (`combat/vehicles.gd`). Nic z zewnątrz.
- **Su-57**: FlightGear, https://github.com/ShFsn/Su-57, GNU GPL 3.0 (`assets/su57/AUTORZY.txt`). Przerobiony w grudniu 2026 skryptami z `tools/su57`:
  kształt, wloty, dysze, komory, podwozie, kabina, malowania numerów 054, 052 i 509 według zdjęć z Wikimedia Commons (na 509 układ kratek na skrzydłach jest przybliżony). Uzbrojenie Su-57 narysowane w `combat/ordnance.gd`.
- **F-22A**: FlightGear, https://github.com/racerretrocoder/Flightgear-F-22A-Raptor, GNU GPL 2.0 (`assets/f22/AUTORZY.txt`).
- **F-35A**: https://github.com/PaoloAmoroso/F-35A, strona podaje GNU GPL 2.0, pochodzenie kształtu niepotwierdzone (`assets/f35/AUTORZY.txt`).
- **MiG-29**: FlightGear, https://github.com/FGMEMBERS/MiG-29, GNU GPL 2.0 (tak podaje jego README). **Su-27, R-27R i R-73**: yanes19
  i współautorzy, https://github.com/yanes19/SU-27SK, © Yanes Bechir 2016.
  README tego projektu mówi o GPL 3 lub nowszej, a dołączony plik licencji to GPL 2, dlatego są tu oba teksty
  (`assets/wrogowie/LICENSE`, `LICENSE-GPL3`, `AUTORZY.txt`). Przed publicznym wydaniem gry warto zapytać autora, która obowiązuje.
  Przerobione skryptem `tools/samoloty.py`.
- **Mapa Warszawy**: wysokości terenu, zdjęcia lotnicze, budynki 3D i BDOT10k: Główny Urząd Geodezji i Kartografii
  (geoportal.gov.pl, otwarte dane). Kolory i części budynków, lotnisko, mapa w grze, woda i lasy wokół miasta, domy, drogi i latarnie poza Warszawą: © autorzy OpenStreetMap, licencja ODbL
  (openstreetmap.org/copyright). Teren dalej od miasta: Copernicus DEM GLO-30, © DLR i Airbus, dostarczone przez
  Unię Europejską i ESA.
- **Powierzchnie z bliska** (trawa, asfalt, beton, tynk, cegła, kamień): Poly Haven (polyhaven.com) i ambientCG
  (ambientcg.com), CC0.
- **Godot Engine**, © autorzy Godota, licencja MIT; jego licencja i licencje części, z których się składa: `docs/LICENCJA-GODOT.txt`.
- **bin/everfly-music.exe** (tytuł granej piosenki): własny kod w `tools/music`, z biblioteką `windows` Microsoftu (MIT lub Apache 2.0).
- **bin/everfly-pad.exe** (spusty, drgania, światła i głośniczek DualSense): własny kod w `tools/pad`, z biblioteką `windows` Microsoftu (MIT lub Apache 2.0). Układ danych pada według sterownika Linuksa `hid-playstation`, kody oporu spustów według opisu Johna „Nielk1” Kleina (MIT).

F-16, MiG-29, Su-27 i inne nazwy należą do swoich właścicieli. EVERFLY nie jest z nimi związane.
