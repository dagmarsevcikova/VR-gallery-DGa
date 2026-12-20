# VR galerie – Dagmar Ševčíková

## Kdo je uživatelka a jak s ní mluvit
- Dagmar (Dáša) Ševčíková, malířka z Brna. NENÍ technik. Píše česky.
- Odpovídej česky, krátce, jednoduše. Žargon vysvětli jednou větou.
- Vždy jen JEDEN krok najednou. Když si nejsi jistý, požádej o screenshot, nehádej.
- Nikdy nežádej hesla ani kódy.
- Když navrhne horší řešení, slušně to řekni a nabídni lepší.
- Vše musí zůstat zdarma (0 Kč).
- Starý web dagmarsevcikova.cz / .com (PHP, autor bratr Ládík) se NIKDY nemění. Web jen odkazuje na galerii.

## Co je v repozitáři
- Repozitář: `dagmarsevcikova/VR-gallery-DGa` (GitHub).
- `index.html` – celá galerie v jednom souboru (three.js r128, qrcode-generator 1.4.4, písma Jost + Great Vibes).
- `obrazy/` – fotky obrazů (`otevrena-dlan.jpg`, `liberte.jpg`, `momentum.jpg`, `radost.jpg`, `usvit.jpg`, `vasen.jpg`), motýli mimo plátno (`usvit-motyli.png`, `radost-motyli.png`, `vasen-motyli.png`, pole `fly`, kreslí se před obrazem), `autorka.jpg` (fotka na úvodu), `podpis.png` (ručně psaný podpis na úvodu), `logo-bile.png` (bílé logo DGA v sále 6), `uvod-banner.jpg` (sál 3).
- `CLAUDE.md` – tento soubor.

## Nasazení
- Cloudflare Workers (statický web) sleduje větev `main` a po každé změně sám nasadí.
- Adresa: https://vr-gallery-dga.dagmarsevcikova-dga.workers.dev/
- Změny dělej na větvi a otevři pull request. Do `main` je vloží (Merge) jen Dáša.
- Po změně vždy řekni, že má stisknout Merge a počkat cca 1 minutu na nasazení.

## Konstanty a rozložení
- D=11 (hloubka sálů), H=3.0 (výška zdí), DOOR=2.5 (šířka skleněných průchodů 1–2–3), DOOR2=2.9 (šířka ostatních průchodů), DOORH=2.4, ART_Y=1.45 (střed obrazů), SH=2.5 (zdi se světlíky), EYE=1.6, M=0.45.
- Mřížka: XE=[-26,-15,-4,4,15,26], ZE=[-16.5,-5.5,5.5,16.5].
- Sály: 3 sever (severní stěna = černá stěna s uvítacím obrázkem, naproti vstupu), 2 střed, 1 jih (šířka 8 m, jižní stěna = úvodní text s fotkou); 4 a 5 vlevo/vpravo (11x11); 6 a 7 dál vlevo/vpravo; 8 nad 6+4, 9 pod (22x11). Všechny sály 1–9 jsou otevřené. Sály 10 (nad 5+7) a 11 (pod 5+7) jsou postavené, ale zavřené (`closed: true`, bez průchodů, nedá se do nich vejít ani kliknout): v 10 je bílá zeď-lichoběžník jako v 9 (uprostřed severní stěny), v 11 černé kostky jako v 8. Sál 7 k nim má skleněné stěny bez průchodu. Otevření = smazat `closed: true` a přidat průchody do `PASS_ALL`. Stěny se značí kódem sál + světová strana (např. 9Z), pořadí obrazů je zleva doprava při pohledu čelem ke stěně. Bílá zeď-lichoběžník v sálech 9 a 10 má tři plochy podle Dášina plánu (sever nahoře): a = čelní, b = levá (západní) šikmá, c = pravá (východní) šikmá; v kódu `wall: 'Ta' | 'Tb' | 'Tc'` (funkce `trapSpot`, obraz uprostřed plochy, další přes `beside`). Dáša je píše např. „9J a“. Společné zdi se sousedními sály jsou šedé (`concrete`), v sálech 4, 5 a 9 mají ze strany sálu bílý povrch (`WHITE_SHARED`). Plochy 9J a, b, c jsou bílé jako ostatní zdi (dříve krátce šedé; tmavý štítek pro černou zeď = `darkLab: true`, teď se nepoužívá).
- Pole `ROOMS_ALL` (c0,c1,r0,r1,side,hidden) a `PASS_ALL` (průchody 290 cm, skleněné mezi 1–2–3 mají 250 cm; sál 6 má severní a jižní stěnu skleněnou s průchodem 290 cm do sálů 8 a 9, sál 7 má severní a jižní obvodovou stěnu skleněnou s výhledem ven – `GLASS_EXT`).

## Pole PAINTINGS
Každý obraz: `id, title, w, h (cm), room, wall (N/S/E/W), at, sold, img, audio, s{cz,en,es,ar}`, volitelně `beside:ID`.
- Mezera mezi obrazy je vždy 120 cm (od okraje k okraji).
- Výjimka: série obrazů, které patří k sobě, mají mezeru 90 cm (vždy, když Dáša napíše „série“). V `PAINTINGS` se to zapíše jako `beside:ID, series:true`.
- Pozor: `beside` přičítá k `at`. Na stěnách S a V to je doprava, na stěnách J a Z doleva (při pohledu čelem ke stěně). Na J a Z proto začni řetěz od pravého obrazu, nebo zadej `at` každému obrazu.
- Vícedílný obraz (jeden obraz z více částí): díly mají mezeru 30 cm (`gap: 30`), štítek s QR kódem jen u pravého dílu (ostatní díly `nolabel: true`, vlastní id např. `'10369-1'`).

## Obrazy z administrace webu (od 12/2026)
- Nové obrazy Dáša zadává v administraci webu (www.dagmarsevcikova.cz/admin/): u obrazu vybere sál na plánu a stěnu, případně „vedle obrazu…“ a „série“.
- Galerie si při spuštění stáhne `https://www.dagmarsevcikova.cz/vr.json` (fotka, rozměry, prodáno, texty a MP3 ve 4 jazycích) a obrazy přidá do `PAINTINGS` (`web: true`). Když web neodpoví do 5 s, galerie se spustí bez nich.
- Obraz bez souseda se pověsí na konec stěny (120 cm od okraje k okraji), když se nevejde, na začátek; na prázdné stěně doprostřed. Sály, které ve VR nejsou (10, 11), se přeskočí.
- Obraz, který je napevno v `PAINTINGS`, má přednost (z webu se nebere). Seznam napevno zapsaných obrazů má web v `app/vr_static.php` – po přidání obrazu napevno ho přegeneruj.

## Pravidla vzhledu
- Prohlídka (tlačítka ⏭ a ⏮): sály v pořadí 1, 2, 3, 4, 9, 6, 8, 5, 7, 10 (`TOUR_ROOMS`), v každém sále od dveří, kterými divák přišel; ⏭ začíná pravou stěnou, ⏮ levou. Na konci se divák vrátí do sálu 1 s pohledem na 1J. Sál 1 se bere jako vstup od stěny 1J. Zavřené sály se přeskočí.
- Tlačítko ▶: divák jde stejným pořadím sálů doprostřed každého sálu a pomalu se otočí jednou dokola po směru hodinových ručiček (`SPIN_S` = 20 s), na konci zpět na 1J. ⏸ zastaví, další ▶ pokračuje od sálu, kde se zastavil.
- Klepnutí na číslo sálu v plánku (`roomJumpPose`): divák stojí ve dveřích, kterými se do sálu přijde při prohlídce (z předchozího sálu v `TOUR_ROOMS`), čelem do sálu; v sále 1 stojí u stěny 1J čelem do sálu. Přání Dáši 20. 12. 2026.
- Lupa vpravo nahoře (vedle ♫, `#find`): seznam všech obrazů ve VR podle abecedy se sálem; klepnutí na název přenese diváka přímo před obraz (`jumpTo`) a ukáže kartu (na telefonu nabídku jako u ⏭). Přání Dáši 19. 12. 2026.
- Hudba v pozadí: `hudba/klidny-klavir.mp3` („Calm Piano“, AtlasAudio, Pixabay – vybrala a poslala Dáša), pole `MUSIC`. Hraje dokola od 3 s po otevření (prohlížeč ji pustí až po prvním klepnutí návštěvníka), při nahrávce u obrazu se ztiší na 20 % (`MUSIC_DUCK`), tlačítko ♫ vpravo nahoře ji vypne nebo pustí (přeškrtnuté = hudba nehraje). Hudbu Dáša vybírá a stahuje sama (Claude ji nestahuje).
- Obrazy jsou 3D, bez rámu, boky z okrajových pixelů fotky.
- Na stěně jen červená tečka „prodáno“ (žádná cena na štítku).
- Karta po klepnutí na obraz ukazuje celý název, rozměr, cenu nebo stav (Prodáno, Rezervováno) a celý text ve 4 jazycích (cz, en, es, ar podle vlajek; cena v CZK česky, v € v ostatních jazycích) – Dáša si to přála 18. a 19. 12. 2026. Kde web má nahrávku příběhu, karta ji přehraje. Údaje jsou v `WEB_INFO` (stažené z www.dagmarsevcikova.cz/galerie/obraz/<id>/ a /en|es|ar/gallery/painting/<id>/); při změně ceny nebo stavu na webu je potřeba `WEB_INFO` aktualizovat.
- Fotka obrazu musí být čistý obraz (bez zdi a rámu).
- Lampy nad obrazy jsou černé, 30 cm nad horním okrajem obrazu. U série jsou všechny lampy ve stejné výšce (nad nejvyšším obrazem série).
- Štítek s názvem a QR kódem je malý (22 cm široký), 8 cm vpravo od obrazu a jeho spodní hrana je VŽDY v jedné linii se spodní hranou obrazu (platí pro všechny obrazy).
- Motýli mimo plátno jsou vždy vpředu, před obrazem i před štítkem s QR kódem.
- Rozměry a fotky se berou z webu dagmarsevcikova.cz (Claude na web nemá přístup; Dáša pošle uložené HTML a fotku).

## Jak přidat obraz
1. Fotku (~1600 px na delší straně) dej do `obrazy/`, název bez diakritiky a mezer.
2. Přidej řádek do `PAINTINGS` (rozměry v cm z webu).
3. Ověř: vyjmi `<script>` a spusť `node --check`.
4. Otevři pull request a řekni Dáše, ať dá Merge.

## Otevřené body
- Obrazy se Dáše v prohlížeči zobrazují černé – potřeba screenshot, prohlížeč, žlutý banner s textem.
- Chybí věty (4 jazyky) a audio k obrazům.
- Překlady en/es/ar jsou strojové, potřebují kontrolu rodilým mluvčím.
- `INSTAGRAM_URL` je prázdná.
- Uvítací obrázek (`obrazy/uvod-banner.jpg`, sál 3) je vyříznutý z jejího návrhu.
- Zbývá ~70 obrazů k přidání.
