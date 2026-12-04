# Osteria dei Rossi: website copy deck (version 3, 2026-11-26)

Client: osteria-dei-rossi. Date: 2026-11-26. Author: copywriter. Languages: Italian (voi) and British English.
Version 3 edits the version 2 deck in place: no price and no dish row on the home page; the food blocks explain the dish and name it. Prices live on the menu page only.
Sources: profile.md (including "Welcome, food and wine (website version 2, 2026-11-25)" and "Website rules (version 3, 2026-11-26)"), sources/founder-website-feedback-2026-11-26.md, sources/menu-live-2026-11-24.md (dish names only), sources/photos-2026-11-24.md and photos-2026-11-25.md, sources/wine-list-2026-11-25.json, design-v3.md, audit/copy.md, audit/creative.md section 4, audit/seo.md section 2, audit/marketing.md section 3. Italic completions are written between asterisks.

## GLOBAL

### global-nav
**IT**
- nav_storia: La storia
- nav_tavola: La tavola
- nav_menu: Il menù
- nav_vini: I vini
- nav_dove: Dove siamo
- nav_prenota: Prenota
- lang_it: IT
- lang_en: EN
- lang_switch_label: Cambia lingua
- skip_link: Vai al contenuto
- menu_open_label: Apri il menù di navigazione
- menu_close_label: Chiudi il menù di navigazione
- home_link_label: Osteria dei Rossi, vai alla pagina iniziale
- whatsapp_text: Buongiorno, vorrei prenotare un tavolo per ___ persone, il giorno ___ alle ore ___. Grazie!

**EN**
- nav_storia: The story
- nav_tavola: The table
- nav_menu: Menu
- nav_vini: Wine list
- nav_dove: Find us
- nav_prenota: Book a table
- lang_it: IT
- lang_en: EN
- lang_switch_label: Change language
- skip_link: Skip to content
- menu_open_label: Open the navigation menu
- menu_close_label: Close the navigation menu
- home_link_label: Osteria dei Rossi, go to the home page
- whatsapp_text: Hello, I would like to book a table for ___ people on ___ at ___. Thank you!

**Facts used:** public name "Osteria dei Rossi" (profile.md, Identity); booking by phone and WhatsApp through the "Prenota" button (profile.md, Offer, booking channel); page names from design-v3.md section 2. `whatsapp_text` is a request with blanks for the guest; it promises nothing about replies (no approved fact on who answers WhatsApp).

### global-intro
**IT**
- intro_label: Porta Ovile, la porta del Bruco
- intro_skip: Entrate

**EN**
- intro_label: Porta Ovile, the Bruco's gate
- intro_skip: Enter

**Facts used:** Porta Ovile is the only city gate in the Bruco's territory (profile.md, Place and story, researched lines approved 2026-11-24).

### global-cta-bar
**IT**
- call_label: Prenota: chiama
- whatsapp_label: Prenota su WhatsApp
- call_aria: Prenota: chiama l'osteria al numero +39 0577 287592
- whatsapp_aria: Prenota su WhatsApp al numero +39 388 758 7145

**EN**
- call_label: Book: call
- whatsapp_label: Book on WhatsApp
- call_aria: Book: call the osteria on +39 0577 287592
- whatsapp_aria: Book on WhatsApp, number +39 388 758 7145

**Facts used:** phone +39 0577 287592; WhatsApp on its own mobile number, +39 388 758 7145 (profile.md, Identity; Offer, booking channel). By the lead's decision that number appears only in the WhatsApp link and in that link's accessible name, never as visible text or as a number to call (`clients/osteria-dei-rossi/context.md`; the founder is asked to confirm).

### global-rail
**IT**
- stop_1: La Porta
- stop_2: La Casa
- stop_3: La Contrada
- stop_4: La Tavola
- stop_5: I Pici
- stop_6: La Dispensa
- stop_7: Il Dolce
- stop_8: La Cantina
- stop_9: Prenota

**EN**
- stop_1: The Gate
- stop_2: The House
- stop_3: The Contrada
- stop_4: The Table
- stop_5: The Pici
- stop_6: The Larder
- stop_7: The Sweet
- stop_8: The Cellar
- stop_9: Book

**Facts used:** the nine stops of the Home (design-v3.md section 3); no profile fact beyond the section names.

### global-footer
**IT**
- positioning_line: Un'osteria nella Contrada del Bruco, in Via dei Rossi, nel cuore di Siena.
- address_label: Indirizzo
- phone_label: Telefono
- hours_label: Orari
- follow_label: Seguiteci
- hours_compact: Martedì–sabato 12:30–15:00 · 19:00–22:30 / Domenica 12:30–15:00 · chiuso domenica sera e lunedì
- hours_note: Orari soggetti a variazioni: telefonate per conferma.
- legal_line: ML SNC DI LANARO E FRESI · P. IVA IT00354250524
- privacy_link: Privacy
- menu_link: Il menù
- vini_link: La carta dei vini
- dove_link: Dove siamo
- back_to_top: Torna su

**EN**
- positioning_line: An osteria in the Bruco contrada, on Via dei Rossi, in the heart of Siena.
- address_label: Address
- phone_label: Telephone
- hours_label: Opening hours
- follow_label: Follow us
- hours_compact: Tuesday–Saturday 12:30–15:00 · 19:00–22:30 / Sunday 12:30–15:00 · closed Sunday evening and Monday
- hours_note: Hours are subject to change: please call to confirm.
- legal_line: ML SNC DI LANARO E FRESI · VAT no. IT00354250524
- privacy_link: Privacy
- menu_link: Menu
- vini_link: Wine list
- dove_link: Find us
- back_to_top: Back to top

**Facts used:** Contrada del Bruco (profile.md, Place and story, photo captions); in the heart of Siena (Place and story, founder's brief); opening hours and the call-to-confirm rule (Offer, opening hours); legal name and VAT number (Identity); the wine list and "Dove siamo" pages (design-v3.md section 2).

### global-alt-logo
**IT**
- logo_alt: Osteria dei Rossi

**EN**
- logo_alt: Osteria dei Rossi

**Facts used:** public name (profile.md, Identity); logo description (sources/photos-2026-11-24.md, logo files).

## HOME

### porta
**IT**
- kicker: Osteria dei Rossi · Via dei Rossi, Siena
- h1_line1: Osteria a Siena
- h1_em: *dentro le mura*
- lead: Una tavola apparecchiata per voi, tra travi e lanterne di ferro battuto: cucina senese, pici, cinghiale in dolceforte, tartufo fresco, fiorentina e i vini della cantina.
- address_line: Via dei Rossi 79/81, Siena · circa 5 minuti a piedi da Piazza del Campo
- directions_link: Come arrivare
- phone_line: Per prenotare: +39 0577 287592
- cta_primary: Prenota un tavolo
- cta_secondary: Guarda il menù
- opening_short: Da martedì a sabato, pranzo e cena; domenica solo a pranzo
- scroll_cue: La storia comincia qui

**EN**
- kicker: Osteria dei Rossi · Via dei Rossi, Siena
- h1_line1: An osteria in Siena
- h1_em: *inside the walls*
- lead: A table laid for you, under beams and wrought-iron lanterns: Sienese cooking, pici, cinghiale in dolceforte, fresh truffle, fiorentina and the wines of the cellar.
- address_line: Via dei Rossi 79/81, Siena · about 5 minutes' walk from Piazza del Campo
- directions_link: Get directions
- phone_line: To book: +39 0577 287592
- cta_primary: Book a table
- cta_secondary: See the menu
- opening_short: Tuesday to Saturday, lunch and dinner; Sunday lunch only
- scroll_cue: The story starts here

**Facts used:** public name; address Via dei Rossi 79/81, 53100 Siena; phone +39 0577 287592; Google Maps link for "Come arrivare" (profile.md, Identity); inside the city walls, Piazza del Campo about 5 minutes on foot (Place and story, founder's brief and researched lines approved 2026-11-24); the dishes the founder names: pici, cinghiale, fresh Tuscan truffles, fiorentina, and the wines (Place and story, founder's brief); typical Sienese cooking (same, "dishes come from the Middle Ages", and the home heading of version 2); cinghiale in dolceforte and the cellar with the wines of the list (Place and story, photo captions); beamed ceilings and wrought-iron lanterns (Place and story, what the photos show); opening days, lunch and dinner Tuesday to Saturday, Sunday lunch only (Offer, opening hours).

### perche
**IT**
- kicker: Perché venire da noi
- fact_1: Aperta nel 1992. Siamo nella Contrada del Bruco, a Siena.
- fact_2: Dentro le mura, circa 5 minuti a piedi da Piazza del Campo.
- fact_3: Una sala di travi, volte di mattoni e pavimenti in cotto.
- fact_4: Inserita da Gambero Rosso tra i ristoranti di Siena per la carne.

**EN**
- kicker: Why come here
- fact_1: Opened in 1992. We are in the Contrada del Bruco, in Siena.
- fact_2: Inside the walls, about 5 minutes' walk from Piazza del Campo.
- fact_3: A room of beams, brick vaults and terracotta floors.
- fact_4: Listed by Gambero Rosso among Siena's restaurants for meat.

**Facts used:** opened in 1992 (profile.md, Place and story, researched lines approved 2026-11-24); the osteria is in the Contrada del Bruco, in Siena (Place and story, photo captions; Identity, address). The profile does not say the osteria has been on Via dei Rossi since 1992, so the year belongs to the opening only and the street is not named in `fact_1`; inside the city walls (Place and story, founder's brief); Piazza del Campo about 5 minutes on foot (Place and story, researched lines); beamed ceilings, brick arches and vaults, terracotta floors (Place and story, what the photos show; photo captions); "Listed by Gambero Rosso among Siena's restaurants for meat" (IT "Inserita da Gambero Rosso…"), neutral verb, the profile's meaning (Place and story, researched lines approved 2026-11-24). This is the only place on the home page where the Gambero Rosso line appears. The English no longer glosses "contrada", so IT and EN say the same.

### casa
**IT**
- kicker: I · La casa
- quote: Mettetevi comodi: qui si mangia come a casa, con la ciccia buona e il vino giusto.
- quote_it: Mettetevi comodi: qui si mangia come a casa, con la ciccia buona e il vino giusto.
- quote_source: Così apre il menù
- h2_line1: Qui vi sentite
- h2_em: *a casa*
- body_1: Osteria dei Rossi è un posto caldo e il servizio è molto cordiale: appena entrate, c'è qualcuno che vi dà il benvenuto.
- body_2: Sopra di voi le travi, alle pareti il legno, sotto i piedi il cotto. Archi di mattoni, lanterne di ferro battuto, tovaglioli a quadretti verdi e bianchi. Dal bancone si guarda la cucina; in cucina c'è Luca.
- gallery_kicker: Guardatevi intorno
- gallery_caption_1: Il bancone, con vista sulla cucina
- gallery_caption_2: Una lanterna di ferro battuto, nella sala in stile toscano
- gallery_caption_3: Fotografie di Siena, in bianco e nero, alle pareti
- gallery_caption_4: Una scelta di amari e liquori al bancone
- gallery_progress: Foto {n} di {total}
- gallery_exit: Proseguite: la contrada

**EN**
- kicker: I · The house
- quote: Make yourselves comfortable: here you eat as you would at home, with good meat and the right wine.
- quote_it: Mettetevi comodi: qui si mangia come a casa, con la ciccia buona e il vino giusto.
- quote_source: How our menu opens
- h2_line1: Here you feel
- h2_em: *at home*
- body_1: Osteria dei Rossi is a warm place and the service is very friendly: when you walk in, someone is there to welcome you.
- body_2: Beams overhead, wood on the walls, terracotta underfoot. Brick arches, wrought-iron lanterns, green-and-white check napkins. From the counter you look into the kitchen; in the kitchen is Luca.
- gallery_kicker: Look around
- gallery_caption_1: The counter, with a view of the kitchen
- gallery_caption_2: A wrought-iron lantern, in the Tuscan-style dining room
- gallery_caption_3: Black-and-white photographs of Siena on the walls
- gallery_caption_4: A choice of amari and liqueurs at the counter
- gallery_progress: Photo {n} of {total}
- gallery_exit: Next: the contrada

**Facts used:** a warm place where you feel at home; the service is very friendly (`body_1` adds only that a table and a welcome await on entering, which is what a friendly service in a dining room means; no further fact); the welcome line of the menu, verbatim, approved as the opening of the story (profile.md, Welcome, food and wine, v2; sources/menu-live-2026-11-24.md, opening line); beamed ceilings, wood-panelled walls, terracotta floors, brick arches, green-and-white check napkins, wrought-iron lanterns, black-and-white photographs of Siena (Place and story, what the photos show); the counter gives a view into the kitchen, the dining room is in traditional Tuscan style with traditional lights, photographs of Siena on the walls, a choice of liqueurs and amari (Place and story, photo captions); Luca is in the kitchen (Place and story, researched lines approved 2026-11-24). The four gallery photos, in order: sala-bancone-vista-cucina, lanterna-ferro-battuto, fotografie-storiche-siena-contrada, amaro-al-bancone (design-v3.md section 4).

### contrada
**IT**
- kicker: II · La contrada
- h2_line1: Dal 1992
- h2_em: *in Contrada del Bruco*
- body_1: L'osteria è nella Contrada del Bruco, in Via dei Rossi, a Siena. La contrada ha una sola porta nelle mura: Porta Ovile. L'osteria l'ha aperta Giuseppe «Beppe» Carrieri, brucaiolo. Alle pareti, le fotografie della contrada e di Siena, come ispirazione.
- body_2: Dall'inizio del 2024 la guidano Luca e Max, con Luca in cucina.
- step_1_year: 1992
- step_1_text: Un brucaiolo apre l'osteria
- step_2_year: 2024
- step_2_text: La guida passa a nuove mani
- step_3_year: Oggi
- step_3_text: La tavola è apparecchiata: venite a trovarci
- palio_line: Il Palio si corre il 2 luglio e il 16 agosto.
- caption_ball: Una palla di legno dipinta sui tappi
- caption_sign: L'insegna di ferro con la freccia
- link_dove: Dove siamo e come arrivare

**EN**
- kicker: II · The contrada
- h2_line1: Since 1992
- h2_em: *in the Bruco contrada*
- body_1: The osteria is in the Contrada del Bruco, on Via dei Rossi in Siena. The contrada's only city gate is Porta Ovile. Giuseppe "Beppe" Carrieri, a brucaiolo (a man of the Bruco contrada), opened the osteria. On the walls hang photographs of the contrada and of Siena, as inspiration.
- body_2: Since early 2024 it has been run by Luca and Max, with Luca in the kitchen.
- step_1_year: 1992
- step_1_text: A brucaiolo opens the osteria
- step_2_year: 2024
- step_2_text: The osteria changes hands
- step_3_year: Today
- step_3_text: The table is laid: come and see us
- palio_line: The Palio is run on 2 July and 16 August.
- caption_ball: A painted wooden ball on corks
- caption_sign: The iron sign and its arrow
- link_dove: Where we are and how to get here

**Facts used:** Contrada del Bruco, the iron sign with its arrow and the ball on corks (profile.md, Place and story, photo captions; sources/photos-2026-11-24.md, photos 3, 14, 19); Porta Ovile is the only city gate in the Bruco's territory (Place and story, researched lines); opened in 1992 by Giuseppe "Beppe" Carrieri, a brucaiolo; run since early 2024 by Luca and Max, Luca in the kitchen (same lines, approved 2026-11-24); photographs of Siena and the contrada on the walls as inspiration (Place and story, photo captions: "as inspiration", no more); Via dei Rossi, Siena (Identity); Palio on 2 July and 16 August (Place and story, researched lines). "A man of the Bruco contrada" glosses the word "brucaiolo" and is not a profile line. The street-name story and the position of the door are left to the Dove siamo page. By the lead's decision "1992" appears in the h2, in the timeline (`step_1_year`) and in `perche`; "Luca e Max" appears in `body_2`. `step_1_text` no longer names Via dei Rossi: the profile does not say the osteria opened there.

### tavola
**IT**
- kicker: III · La tavola
- h2_line1: Cucina tipica senese
- h2_em: *con radici medievali*
- body: Stufati a cottura lenta, una salsa agrodolce, la polenta accanto: cucina di una volta. Gli stufati arrivano a tavola nel coccio. Per cominciare, i crostini neri senesi, un antipasto che porta il nome della città.
- index_label: Le specialità
- index_cinghiale: Cinghiale
- index_pici: Pici
- index_cinta: Cinta
- index_tartufo: Tartufo
- index_porcini: Porcini
- index_fiorentina: Fiorentina
- index_cantucci: Cantucci
- dolceforte_h3_line1: Il cinghiale
- dolceforte_h3_em: *in dolceforte*
- dolceforte_body: Il cinghiale in dolceforte arriva nel coccio a due manici, scuro e lucido, con una foglia d'alloro. Il dolceforte è una salsa agrodolce che risale alla cucina medievale; il cioccolato della ricetta di oggi è arrivato nei secoli successivi.
- link_secondi: Il cinghiale in dolceforte, nel menù
- coccio_h3_line1: Il cinghiale
- coccio_h3_em: *al coccio*
- coccio_body: Il cinghiale al coccio è il cinghiale in umido servito nel suo coccio, con la polenta accanto. Un piatto ricco: se volete i contorni, si ordinano a parte.
- caption_umido: Cinghiale in umido nel coccio
- caption_contorni: Piatti ricchi, con i contorni

**EN**
- kicker: III · The table
- h2_line1: Typical Sienese cooking
- h2_em: *with medieval roots*
- body: Slow-cooked stews, a sweet-and-sour sauce, polenta alongside: cooking from another age. The stews come to the table in a terracotta bowl, the coccio. To begin, crostini neri senesi, a starter that carries the name of the city.
- index_label: The specialities
- index_cinghiale: Wild boar
- index_pici: Pici
- index_cinta: Cinta
- index_tartufo: Truffle
- index_porcini: Porcini
- index_fiorentina: Fiorentina
- index_cantucci: Cantucci
- dolceforte_h3_line1: Wild boar
- dolceforte_h3_em: *in dolceforte*
- dolceforte_body: Wild boar in dolceforte comes in a two-handled terracotta bowl, dark and glossy, with a bay leaf. Dolceforte is a sweet-and-sour sauce that goes back to medieval cooking; the chocolate in today's recipe came in later centuries.
- link_secondi: Wild boar in dolceforte, on the menu
- coccio_h3_line1: Wild boar
- coccio_h3_em: *in the coccio*
- coccio_body: Cinghiale al coccio is wild boar in umido, served in its own coccio, with polenta alongside. A rich plate: if you want side dishes, you order them separately.
- caption_umido: Cinghiale in umido, in a terracotta bowl
- caption_contorni: Rich dishes with side dishes

**Facts used:** its dishes come from the Middle Ages (profile.md, Place and story, founder's brief); stews are served in terracotta bowls; dolceforte is sweet-and-sour, goes back to medieval cooking, chocolate added in later centuries (Place and story, what the photos show; researched lines approved 2026-11-24); the two-handled terracotta bowl, the dark glossy stew and the bay leaf (sources/photos-2026-11-24.md, photos 16 and 17); cinghiale in dolceforte and cinghiale in umido; rich dishes with side dishes (Place and story, photo captions; photo 15); Cinghiale al Coccio con Polenta as the cinghiale in umido served in a terracotta bowl with polenta, side dishes ordered apart (profile.md, Place and story, photo captions "cinghiale in umido", "rich dishes with side dishes", and what the photos show, stews in terracotta bowls; menu: dish name and the Contorni section only; no menu wording is reused); crostini neri senesi named as a starter, "senesi" read from the dish name (menu: Antipasti, dish name only); polenta and the dishes the index icons name: cinghiale, pici, Cinta Senese, fresh truffle, porcini, fiorentina, cantucci (profile.md, Welcome, food and wine, v2; Place and story). "The coccio" is glossed once in English as the terracotta bowl. No price, no allergens.

### pici
**IT**
- kicker: IV · I pici
- h2_line1: Pici a Siena
- h2_em: *una pasta del Senese*
- body_1: I pici sono fili spessi di pasta, solo farina e acqua, arrotolati a mano e tipici della zona di Siena.
- body_2: Da noi arrivano con il ragù bianco di Cinta Senese, senza pomodoro, o con il ragù d'anatra: i due che l'Oste consiglia. Poi cacio e pepe, o ragù di cinghiale. Quattro modi, una visita per ciascuno.
- caption_cinghiale: Pici al ragù di cinghiale
- caption_cacio: Pici cacio e pepe
- link_primi: Tutti i primi nel menù

**EN**
- kicker: IV · The pici
- h2_line1: Pici in Siena
- h2_em: *a pasta of the Siena area*
- body_1: Pici are thick strands of pasta, just flour and water, rolled by hand and typical of the Siena area.
- body_2: Here they come with the white Cinta Senese ragù, which has no tomato, or with duck ragù: the two the Oste recommends. Then cacio e pepe, or wild boar ragù. Four ways, one visit for each.
- caption_cinghiale: Pici al ragù di cinghiale
- caption_cacio: Pici cacio e pepe
- link_primi: All the first courses on the menu

**Facts used:** pici are thick, hand-rolled strands of pasta made from flour and water, typical of the Siena area; at the osteria they come with white Cinta Senese ragù, duck ragù, cacio e pepe and wild boar ragù (profile.md, Welcome, food and wine, v2); "senza pomodoro" for the white ragù and the "Consigliato dall'Oste" flag on the Cinta and duck pici, said in words (sources/menu-live-2026-11-24.md, Primi); pici al ragù di cinghiale is named by the founder and photographed, not on the live menu: named without a promise of availability (profile.md, v2, second photo set; sources/photos-2026-11-25.md, photo 24); photos 24 and 25. "Hand-made" is not claimed for the osteria: the rolling by hand is in the definition of pici only. No price, no allergens.

### dispensa
**IT**
- kicker: V · La dispensa
- h2_line1: Cinta Senese, tartufo, porcini
- h2_em: *dalla dispensa dell'osteria*
- cinta_h3_line1: La Cinta Senese
- cinta_h3_em: *dalla fascia bianca*
- cinta_body: La Cinta Senese è il maiale nativo delle colline senesi: scuro, con una fascia bianca, la «cinta», intorno alle spalle. Lo dipinse Ambrogio Lorenzetti nel 1338–39 a Palazzo Pubblico, ed è DOP. Da noi diventa Tegamata, stufato lento senza pomodoro consigliato dall'Oste, o Tagliere del Cacciatore.
- cinta_link: La Tegamata di Cinta, nel menù
- caption_cinta_tagliatelle: Tagliatelle al ragù di Cinta
- tartufo_h3_line1: Il tartufo
- tartufo_h3_em: *fresco, tutto l'anno*
- tartufo_body: Quando il piatto arriva, il profumo vi ha già avvisato. Il tartufo fresco si affetta a lamelle sottili sulle tagliatelle e sul filetto alla griglia, e arriva anche sui crostoni con il gorgonzola.
- tartufo_link: Il filetto al tartufo, nel menù
- caption_tartufo_tagliatelle: Tagliatelle al tartufo fresco
- caption_filetto: Filetto al tartufo fresco
- caption_tartufo: Tartufo fresco, tutto l'anno
- porcini_h3_line1: I funghi porcini
- porcini_h3_em: *freschi, in tre modi*
- porcini_body: Tre modi, un solo fungo. I porcini freschi arrivano sulle tagliatelle, alla griglia, oppure fritti, come contorno.
- porcini_link: Le tagliatelle ai porcini, nel menù
- caption_porcini: Porcini freschi
- caption_grigliati: Porcini freschi grigliati
- caption_fritti: Porcini fritti, come contorno
- caption_tagliatelle_porcini: Tagliatelle ai porcini freschi
- spaghetti_h3_line1: Gli spaghetti
- spaghetti_h3_em: *alla chitarra*
- spaghetti_body: Gli spaghetti alla chitarra con il sugo dell'osteria sono conditi con pomodoro, gorgonzola e peperoncino: un sapore deciso, rosso e piccante. Se è la vostra prima volta da noi, potete cominciare da qui.
- spaghetti_link: Gli spaghetti alla chitarra, nel menù
- caption_spaghetti: Gli spaghetti dell'osteria, con sugo e gorgonzola
- taglieri_h3_line1: I taglieri
- taglieri_h3_em: *e i crostoni*
- taglieri_body: I taglieri arrivano su tavole di legno: il gran tagliere di salumi, o il Tagliere del Contadino, con miele e confetture accanto ai formaggi toscani. Poi il Bis di crostoni: gorgonzola e tartufo, oppure cacio, pere e miele. Accanto, un bicchiere di vino locale.
- taglieri_link: I taglieri, nel menù
- caption_tagliere: Il gran tagliere di salumi
- caption_formaggi: Formaggi, miele e noci
- caption_lardo: Crostone con lardo toscano
- caption_crostoni: Crostoni al tartufo e al formaggio, pere e miele

**EN**
- kicker: V · The larder
- h2_line1: Cinta Senese, truffle, porcini
- h2_em: *from the osteria's larder*
- cinta_h3_line1: The Cinta Senese
- cinta_h3_em: *with the white band*
- cinta_body: The Cinta Senese is the native pig breed of the Siena hills: dark, with a white band, the "cinta", around its shoulders. Ambrogio Lorenzetti painted it in his fresco of 1338–39 in the Palazzo Pubblico, and it has DOP (protected-origin) status. Here it becomes Tegamata, a slow stew with no tomato that the Oste recommends, or the Tagliere del Cacciatore.
- cinta_link: The Tegamata di Cinta, on the menu
- caption_cinta_tagliatelle: Tagliatelle al ragù di Cinta
- tartufo_h3_line1: The truffle
- tartufo_h3_em: *fresh, all year round*
- tartufo_body: By the time the plate arrives, the scent has already warned you. Fresh truffle is sliced in thin shavings over the tagliatelle and the grilled fillet, and it also comes on crostoni with gorgonzola.
- tartufo_link: Fillet with truffle, on the menu
- caption_tartufo_tagliatelle: Tagliatelle with fresh truffle
- caption_filetto: Fillet with fresh truffle
- caption_tartufo: Fresh truffle, all year round
- porcini_h3_line1: Porcini mushrooms
- porcini_h3_em: *fresh, in three ways*
- porcini_body: Three ways, one mushroom. Fresh porcini come on tagliatelle, grilled, or fried, as a side dish.
- porcini_link: Tagliatelle with porcini, on the menu
- caption_porcini: Fresh porcini
- caption_grigliati: Grilled fresh porcini
- caption_fritti: Fried porcini, as a side dish
- caption_tagliatelle_porcini: Tagliatelle with fresh porcini
- spaghetti_h3_line1: The spaghetti
- spaghetti_h3_em: *alla chitarra*
- spaghetti_body: Spaghetti alla chitarra with the osteria's sauce are dressed with tomato, gorgonzola and chilli: a bold flavour, red and spicy. If it is your first visit, you can begin here.
- spaghetti_link: Spaghetti alla chitarra, on the menu
- caption_spaghetti: The osteria's spaghetti, with tomato sauce and gorgonzola
- taglieri_h3_line1: The boards
- taglieri_h3_em: *and the crostoni*
- taglieri_body: The boards come on slabs of wood: the gran tagliere of cured meats, or the Tagliere del Contadino, with honey and preserves beside the Tuscan cheeses. Then the Bis di crostoni: gorgonzola and truffle, or cheese, pears and honey. Beside it, a glass of local wine.
- taglieri_link: The boards, on the menu
- caption_tagliere: The gran tagliere of cured meats
- caption_formaggi: Cheese, honey and walnuts
- caption_lardo: Crostone with Tuscan lardo
- caption_crostoni: Crostoni with truffle and with cheese, pears and honey

**Facts used:** Cinta Senese: native pig breed of the Siena hills, dark with a white band (the "cinta") around its shoulders, painted in Ambrogio Lorenzetti's fresco of 1338–39 in the Palazzo Pubblico, DOP status (profile.md, Welcome, food and wine, v2); Tegamata di Cinta Senese as a slow stew without tomato with the "Consigliato dall'Oste" flag, said in words; Tagliere del Cacciatore with Cinta Senese cured meats and game (sources/menu-live-2026-11-24.md, Antipasti, Secondi); tagliatelle al ragù di Cinta named and photographed by the founder, not on the live menu, used only as a caption (profile.md, v2, second photo set; sources/photos-2026-11-25.md, photo 32); fresh truffle all year round (Place and story, photo captions); truffle on tagliatelle, on the grilled fillet and on crostoni with gorgonzola (menu-live-2026-11-24.md, Primi, Filetto di manzo, Antipasti; profile.md, v2, second photo set; photos-2026-11-25.md, photos 21, 22, 34); porcini in three ways: on tagliatelle (profile.md, v2, second photo set "tagliatelle ai porcini freschi"; menu: Tagliatelle ai Funghi Porcini, dish name only), grilled, and fried as a side dish (profile.md, v2; photos-2026-11-25.md, photos 26 to 31), the grilled and fried ones not on the live menu: named without a promise of availability; no menu phrase, no "stem", no season is used; spaghetti alla chitarra with the osteria's sauce, tomato, gorgonzola and chilli (menu-live-2026-11-24.md, Primi); boards are slices of wood; the gran tagliere di salumi, tagliere of salumi and cheeses with local wines, lardo toscano (profile.md, Place and story, what the photos show, photo captions; sources/photos-2026-11-24.md, photos 8 and 18); Tagliere del Contadino with Tuscan cheeses, honey and preserves, and the Bis di crostoni (menu-live-2026-11-24.md, Antipasti). "1992" is not repeated here (it stands once in `contrada`). The menu's "esclusiva" is not used. The gran tagliere photo is now in the boards block, not the Cinta block. No price, no allergens.

### fiorentina
**IT**
- h3_line1: La fiorentina
- h3_em: *al peso*
- body: Ogni settimana Alessio, il nostro macellaio di fiducia, sceglie la selezione: tagli diversi, di razze diverse. La bistecca alla fiorentina va alla griglia e si paga al peso, che scegliete voi. È uno dei piatti consigliati dall'Oste. Il prezzo per 100 g è nel menù.
- link: La fiorentina, nel menù

**EN**
- h3_line1: The fiorentina
- h3_em: *by weight*
- body: Every week Alessio, our trusted butcher, chooses the selection: different cuts, from different breeds. The bistecca alla fiorentina is cooked on the grill and priced by the weight you choose. It is one of the dishes the Oste recommends. The price per 100 g is on the menu.
- link: The fiorentina, on the menu

**Facts used:** weekly selection by Alessio, the trusted butcher; Griglia section; "Consigliato dall'Oste" on Bistecca alla Fiorentina (sources/menu-live-2026-11-24.md, Griglia; profile.md, Offer, key products); different cuts and different breeds (Place and story, photo captions); weight items priced per 100 g, the waiter enters the weight the guest asks for, so the guest chooses the weight, not the cut (Offer, dishes priced by weight). The price itself is on the menu page only. The Gambero Rosso line is now in `perche` only.

### dolce
**IT**
- kicker: VI · Il dolce
- h2_line1: Cantucci
- h2_em: *e Vin Santo*
- body_1: Per finire il pasto, la tradizione toscana vuole i cantucci, biscotti alle mandorle, inzuppati nel Vin Santo, il vino dolce toscano.
- body_2: Un cantuccio, un tuffo nel bicchiere, un morso: senza fretta. Da noi arrivano su un piatto, con un bicchierino di Vin Santo.
- caption: Cantucci e Vin Santo
- link_dolci: Tutti i dolci nel menù

**EN**
- kicker: VI · The sweet
- h2_line1: Cantucci
- h2_em: *and Vin Santo*
- body_1: To end the meal, Tuscan tradition calls for cantucci, almond biscuits, dipped in Vin Santo, the sweet Tuscan wine.
- body_2: A cantuccio, a dip in the glass, a bite: no hurry. Here they come on a plate, with a small glass of Vin Santo.
- caption: Cantucci and Vin Santo
- link_dolci: All the desserts on the menu

**Facts used:** cantucci are Tuscan almond biscuits; the tradition is to dip them in Vin Santo, the sweet Tuscan dessert wine, to end the meal; the osteria serves cantucci e Vin Santo (profile.md, Welcome, food and wine, v2); a hand dipping a cantuccio into a small glass of Vin Santo, more cantucci on the plate (sources/photos-2026-11-25.md, photo 23). The menu's dish name "Cantuccini e Vin Santo" is on the menu page only. Allergens not used.

### cantina
**IT**
- kicker: VII · La cantina
- h2_line1: Vini toscani
- h2_em: *in cantina, oltre la grotta*
- body: Una grotta di archi successivi e volte in mattoni conduce alla cantina, dove stanno i vini della carta. Ci sono i grandi rossi del Senese, e poi Bolgheri, altri rossi toscani, bianchi e bollicine. Non sapete cosa scegliere? Chiedete a noi.
- wines_label: I grandi rossi del Senese
- wines_list: Chianti Classico · Vino Nobile di Montepulciano · Brunello di Montalcino
- glass_line: Al calice: rosso Chianti Classico Gallo Nero, IGT Toscano, Maremma DOC; bianco Vernaccia di San Gimignano, Vermentino Toscano
- amari_line: Per chiudere, amari e grappe, come l'Amaro di Siena.
- caption_door: La porta della cantina
- caption_grotto: La grotta di mattoni che porta alla cantina
- caption_pour: Un rosso versato a tavola
- cta: Apri la carta dei vini

**EN**
- kicker: VII · The cellar
- h2_line1: Tuscan wines
- h2_em: *in the cellar, past the grotto*
- body: A grotto of successive brick arches and vaults leads to the cellar, where the wines of the list are kept. There are the great reds of the Siena area, and then Bolgheri, other Tuscan reds, whites and sparkling wines. Not sure what to choose? Ask us.
- wines_label: The great reds of the Siena area
- wines_list: Chianti Classico · Vino Nobile di Montepulciano · Brunello di Montalcino
- glass_line: By the glass: red Chianti Classico Gallo Nero, IGT Toscano, Maremma DOC; white Vernaccia di San Gimignano, Vermentino Toscano
- amari_line: To close, amari and grappas, such as Amaro di Siena.
- caption_door: The cellar door
- caption_grotto: The brick grotto that leads to the cellar
- caption_pour: Red wine poured at the table
- cta: Open the wine list

**Facts used:** a brick-vaulted grotto leads to the cellar, the cellar holds the wines of the wine list, a choice of liqueurs and amari (profile.md, Place and story, photo captions); Chianti Classico, Vino Nobile di Montepulciano and Brunello di Montalcino are the great reds of the Siena area; the list carries all three, plus Bolgheri, other Tuscan reds, whites and sparkling wines (Welcome, food and wine, v2); wines by the glass; Amaro di Siena (sources/menu-live-2026-11-24.md, Bevande); photos 5, 6, 7, 11 (sources/photos-2026-11-24.md); "ask us" rests on the very friendly service (profile.md, Welcome, food and wine, v2). The amaro photo now lives in the `casa` gallery.

### strip
**IT**
- title: Prenota un tavolo
- call_label: Chiama +39 0577 287592
- whatsapp_label: Scrivi su WhatsApp

**EN**
- title: Book a table
- call_label: Call +39 0577 287592
- whatsapp_label: Message on WhatsApp

**Facts used:** booking by phone +39 0577 287592, by WhatsApp on its own mobile number (in the link only) and on the online booking page (profile.md, Offer, booking channel; online booking page). The online button uses `prenota.btn_online`.

### prenota
**IT**
- h2_line1: Prenota un tavolo
- h2_em: *per telefono, WhatsApp o online*
- lead: Scegliete come preferite: parlarci, scriverci o prenotare online.
- btn_call: Chiama +39 0577 287592
- btn_whatsapp: Scrivi su WhatsApp
- btn_online: Prenota online
- hours_title: Orari
- hours_row_1: Martedì–sabato · 12:30–15:00 e 19:00–22:30
- hours_row_2: Domenica · 12:30–15:00, solo pranzo
- hours_row_3: Domenica sera e lunedì · chiuso
- hours_note: Gli orari possono cambiare: chiamateci per conferma.
- link_dove: Dove siamo e come arrivare

**EN**
- h2_line1: Book a table
- h2_em: *by phone, WhatsApp or online*
- lead: Choose whichever suits you: talk to us, write to us or book online.
- btn_call: Call +39 0577 287592
- btn_whatsapp: Message on WhatsApp
- btn_online: Book online
- hours_title: Opening hours
- hours_row_1: Tuesday to Saturday · 12:30–15:00 and 19:00–22:30
- hours_row_2: Sunday · 12:30–15:00, lunch only
- hours_row_3: Sunday evening and Monday · closed
- hours_note: Hours may change: please call to confirm.
- link_dove: Where we are and how to get here

**Facts used:** booking by phone +39 0577 287592, by WhatsApp on its own mobile number (in the link only) and on the online booking page, live since 2026-11-27 (profile.md, Offer, booking channel; online booking page); hours and the call-to-confirm rule (Offer, opening hours). The full hours stand here once on the home page.

## MENU PAGE

### menu-intro
**IT**
- cover_name: Osteria dei Rossi
- cover_title: Il menù
- cover_sub: Siena · dal 1992
- skip: Salta
- label: Un libro con il nome dell'osteria si apre davanti al profilo di Siena e della Torre del Mangia

**EN**
- cover_name: Osteria dei Rossi
- cover_title: Menu
- cover_sub: Siena · since 1992
- skip: Skip
- label: A book with the osteria's name opens in front of the skyline of Siena and the Torre del Mangia

**Facts used:** public name (profile.md, Identity); opened in 1992 (Place and story, researched lines approved 2026-11-24); the book, the Torre del Mangia skyline and the quick hand-over to the menu (sources/founder-website-feedback-2026-11-25.md, founder's message and Instructions for version 2). In EN the cover title is "Menu"; the Italian "Il menù" may be kept if the builder prefers a single cover.

### menu-page
**IT**
- kicker: Osteria dei Rossi · Siena
- h1_line1: Il menù dell'osteria
- h1_em: *a Siena*
- intro: I piatti e le bevande dell'osteria di Via dei Rossi, dall'antipasto al dolce, con tutti i prezzi. Aggiornato al 24 novembre 2026.
- section_antipasti: Antipasti
- section_primi: Primi
- section_secondi: Secondi
- section_griglia: Griglia
- section_contorni: Contorni
- section_dolci: Dolci
- section_bevande: Bevande
- badge_oste: Consigliato dall'Oste
- badge_stagione: Piatto di stagione
- note_weight: Bistecche e tagli all'etto: il prezzo è per 100 g, voi scegliete il peso e noi lo segniamo in comanda.
- note_cover: Coperto 2,50 € a persona.
- note_season: I piatti contrassegnati come «Piatto di stagione» sono quelli stagionali.
- note_allergens: Per allergie e intolleranze chiedete al personale prima di ordinare: l'elenco degli allergeni è in corso di conferma con la cucina.
- wine_link: Guardate la carta dei vini
- faq_h2_line1: Domande sul menù
- faq_h2_em: *e sui piatti*
- faq_pici_link: I pici spiegati
- closing_h2_line1: Un tavolo
- closing_h2_em: *per voi*
- closing_btn_call: Chiama +39 0577 287592
- closing_btn_whatsapp: Scrivi su WhatsApp
- back_home_link: Torna alla pagina iniziale

**EN**
- kicker: Osteria dei Rossi · Siena
- h1_line1: The osteria's menu
- h1_em: *in Siena*
- intro: The dishes and drinks of our osteria in Via dei Rossi, from starter to dessert, with every price. Updated on 24 November 2026.
- section_antipasti: Starters
- section_primi: First courses
- section_secondi: Main courses
- section_griglia: From the grill
- section_contorni: Side dishes
- section_dolci: Desserts
- section_bevande: Drinks
- badge_oste: Consigliato dall'Oste
- badge_stagione: Seasonal dish
- note_weight: Dishes priced all'etto: the price is per 100 g, you choose the weight and we note it on your order.
- note_cover: Cover charge 2.50 € per person.
- note_season: The dishes marked "Seasonal dish" are the seasonal ones.
- note_allergens: Please ask our staff about allergens and intolerances before you order: the allergen list is being confirmed with the kitchen.
- wine_link: See the wine list
- faq_h2_line1: Questions about the menu
- faq_h2_em: *and the dishes*
- faq_pici_link: Pici explained
- closing_h2_line1: A table
- closing_h2_em: *for you*
- closing_btn_call: Call +39 0577 287592
- closing_btn_whatsapp: Message on WhatsApp
- back_home_link: Back to the home page

**Facts used:** section names and flags "Consigliato dall'Oste" and "Piatto di stagione" (sources/menu-live-2026-11-24.md); menu captured and approved on 2026-11-24 (same file, header); cover charge 2,50 € a persona, written 2.50 € in English (profile.md, Offer, live menu approved); the dishes flagged "Piatto di stagione" are the seasonal ones (menu-live-2026-11-24.md, flags); weight items priced per 100 g, the waiter enters the weight the guest asks for (Offer, dishes priced by weight); allergens not approved, list to be confirmed with the chef (Offer, live menu approved); phone and WhatsApp (Offer, booking channel); the wine list page (design-v3.md section 2). Prices are allowed here: this is the menu page.

## WINE-LIST PAGE

### vini-intro
**IT**
- card_title: Carta dei vini
- card_sub: Osteria dei Rossi · Siena
- skip: Salta
- label: Una mano versa il vino in un calice, poi si apre la carta dei vini

**EN**
- card_title: Wine list
- card_sub: Osteria dei Rossi · Siena
- skip: Skip
- label: A hand pours wine into a glass, then the wine list opens

**Facts used:** public name (profile.md, Identity); the pouring hand and the opening of the carta dei vini (sources/founder-website-feedback-2026-11-25.md, founder's message and Instructions for version 2).

### vini-page
**IT**
- kicker: Osteria dei Rossi · Siena
- h1_line1: La carta dei vini
- h1_em: *dell'osteria a Siena*
- intro: Dalla grotta di mattoni si va alla cantina, dove stanno i vini di questa carta. Tre sono i grandi rossi del Senese: il Chianti Classico del Gallo Nero; il Vino Nobile di Montepulciano; il Brunello di Montalcino. Ci sono poi Bolgheri, altri rossi toscani, bianchi e bollicine. Non sapete cosa scegliere? Chiedeteci: vi consigliamo con piacere.
- note_chianti: Il Chianti Classico è il vino del Gallo Nero: uno dei grandi rossi del Senese.
- note_montepulciano: Il Vino Nobile di Montepulciano è uno dei grandi rossi del Senese; accanto, il Rosso di Montepulciano.
- note_montalcino: Il Brunello di Montalcino, il terzo dei grandi rossi del Senese, accanto al Rosso di Montalcino.
- note_prices: I prezzi sono sulla carta dei vini dell'osteria: chiedetela al personale.
- note_glass: Al calice, dal menù: rosso Chianti Classico Gallo Nero, IGT Toscano, Maremma DOC; bianco Vernaccia di San Gimignano, Vermentino Toscano.
- note_names: Vini e produttori sono riportati come nella carta stampata dell'osteria.
- faq_h2_line1: Domande sui vini
- faq_h2_em: *e sulla cantina*
- drinks_link: Vini al calice e altre bevande
- closing_h2_line1: Un tavolo
- closing_h2_em: *e il vino giusto*
- closing_btn_call: Chiama +39 0577 287592
- closing_btn_whatsapp: Scrivi su WhatsApp
- back_menu_link: Torna al menù

**EN**
- kicker: Osteria dei Rossi · Siena
- h1_line1: The wine list
- h1_em: *of our osteria in Siena*
- intro: From the brick grotto you go on to the cellar, where the wines of this list are kept. Three are the great reds of the Siena area: Chianti Classico with its Gallo Nero, the black rooster; Vino Nobile di Montepulciano; Brunello di Montalcino. Then Bolgheri, other Tuscan reds, whites and sparkling wines. Not sure what to choose? Ask us: we are glad to help.
- note_chianti: Chianti Classico carries the Gallo Nero, the black rooster: it is one of the great reds of the Siena area.
- note_montepulciano: Vino Nobile di Montepulciano is one of the great reds of the Siena area; beside it, Rosso di Montepulciano.
- note_montalcino: Brunello di Montalcino, the third of the great reds of the Siena area, beside Rosso di Montalcino.
- note_prices: Prices are on the osteria's printed wine list: ask our staff for it.
- note_glass: By the glass, from the menu: red Chianti Classico Gallo Nero, IGT Toscano, Maremma DOC; white Vernaccia di San Gimignano, Vermentino Toscano.
- note_names: Wines and producers are given as on the osteria's printed list.
- faq_h2_line1: Questions about the wines
- faq_h2_em: *and the cellar*
- drinks_link: Wines by the glass and other drinks
- closing_h2_line1: A table
- closing_h2_em: *and the right wine*
- closing_btn_call: Call +39 0577 287592
- closing_btn_whatsapp: Message on WhatsApp
- back_menu_link: Back to the menu

**Facts used:** Chianti Classico (the Gallo Nero, the black rooster), Vino Nobile di Montepulciano and Brunello di Montalcino are the great reds of the Siena area; the list carries all three, plus Bolgheri, other Tuscan reds, whites and sparkling wines; the wine list is published without prices (profile.md, Welcome, food and wine, v2); Rosso di Montepulciano and Rosso di Montalcino are on the printed list (sources/wine-list-2026-11-25.json, Montepulciano and Montalcino sections); the cellar and the brick-vaulted grotto (profile.md, Place and story, photo captions); wines by the glass: red Chianti Classico Gallo Nero, IGT Toscano, Maremma DOC; white Vernaccia di San Gimignano, Vermentino Toscano (sources/menu-live-2026-11-24.md, Bevande); "ask us" rests on the very friendly service (profile.md, Welcome, food and wine, v2); "il vino giusto" from the menu's welcome line (same section); phone and WhatsApp (Offer, booking channel). The printed prices are not used anywhere.

## DOVE SIAMO PAGE

### dove-page
**IT**
- kicker: Osteria dei Rossi · Siena
- h1_line1: Dove siamo
- h1_em: *a Siena, in Via dei Rossi*
- lead: Siamo in Via dei Rossi 79/81, dentro le mura di Siena, a circa 5 minuti a piedi da Piazza del Campo.
- hero_hours: Da martedì a sabato, pranzo e cena; domenica solo a pranzo
- hero_hours_note: Gli orari possono cambiare: chiamateci per conferma.
- btn_maps: Come arrivare
- btn_call: Chiama +39 0577 287592
- foot_title: A piedi
- car_title: In auto
- hours_h2_line1: Orari
- hours_h2_em: *e come prenotare*
- closing_link_story: La storia di Osteria dei Rossi
- closing_link_menu: Il menù con i prezzi
- closing_link_wine: La carta dei vini

**EN**
- kicker: Osteria dei Rossi · Siena
- h1_line1: Find us
- h1_em: *in Siena, on Via dei Rossi*
- lead: We are at Via dei Rossi 79/81, inside the walls of Siena, about 5 minutes on foot from Piazza del Campo.
- hero_hours: Tuesday to Saturday, lunch and dinner; Sunday lunch only
- hero_hours_note: Hours may change: please call to confirm.
- btn_maps: Directions
- btn_call: Call +39 0577 287592
- foot_title: On foot
- car_title: By car
- hours_h2_line1: Opening hours
- hours_h2_em: *and booking*
- closing_link_story: The story of Osteria dei Rossi
- closing_link_menu: The menu with prices
- closing_link_wine: The wine list

**Facts used:** address Via dei Rossi, 79/81 · 53100 Siena; Google Maps link; phone (profile.md, Identity); inside the city walls (Place and story, founder's brief); Piazza del Campo about 5 minutes on foot (Place and story, researched lines approved 2026-11-24); booking channel, hours (lunch and dinner Tuesday to Saturday, Sunday lunch only) and the call-to-confirm rule (Offer, opening hours).

### via
**IT**
- kicker: La via
- h2_line1: Seguite la freccia
- h2_em: *in Via dei Rossi*
- body: Via dei Rossi scende da Banchi di Sopra a Piazza San Francesco e prende il nome dal castellare duecentesco della famiglia Rossi. La targa di marmo e l'insegna di ferro con la freccia segnano la strada fino alla nostra porta.
- fact_1: Circa 5 minuti a piedi dal Campo
- fact_2: In fondo, la Basilica di San Francesco
- fact_3: Contrada del Bruco
- caption_plate: La targa di marmo
- caption_sign: L'insegna di ferro con la freccia
- link_maps: Come arrivare

**EN**
- kicker: The street
- h2_line1: Follow the arrow
- h2_em: *down Via dei Rossi*
- body: Via dei Rossi runs from Banchi di Sopra to Piazza San Francesco and takes its name from the Rossi family's 13th-century castellare. The marble street plate and the iron sign with its arrow mark the way to our door.
- fact_1: About 5 minutes' walk from the Campo
- fact_2: Basilica di San Francesco at the end
- fact_3: Contrada del Bruco
- caption_plate: The marble street plate
- caption_sign: The iron sign and its arrow
- link_maps: Directions

**Facts used:** the street from Banchi di Sopra to Piazza San Francesco and the 13th-century castellare of the Rossi family (profile.md, Place and story, researched lines approved 2026-11-24); the historic "Osteria" sign and the Via dei Rossi street plate mark the way to the door (Place and story, photo captions); marble plate and iron sign with an arrow (sources/photos-2026-11-24.md, photos 3 and 19); the Basilica at the end of the street, Piazza del Campo about 5 minutes on foot (Place and story, researched lines); Contrada del Bruco (Place and story, photo captions); Google Maps link (Identity). Text unchanged from version 2.

### dove-siamo
**IT**
- h3_line1: Come arrivare
- h3_em: *a piedi o in auto*
- address_block: Via dei Rossi, 79/81 // 53100 Siena
- walk_line: Da Piazza del Campo si arriva a piedi in circa 5 minuti. In fondo alla via c'è la Basilica di San Francesco.
- parking_line: In auto, il parcheggio San Francesco, in Via Baldassarre Peruzzi, è collegato al centro dalle scale mobili.
- ztl_line: Il centro dentro le mura è ZTL, zona a traffico limitato: verificate le regole prima di entrare in auto.
- link_maps: Come arrivare
- map_caption: Disegno schematico, non in scala
- map_labels: Porta Camollia | Porta Ovile | Basilica di San Francesco | Osteria dei Rossi | Piazza del Campo | Duomo | Porta Romana

**EN**
- h3_line1: Getting here
- h3_em: *on foot or by car*
- address_block: Via dei Rossi, 79/81 // 53100 Siena
- walk_line: From Piazza del Campo it is about 5 minutes on foot. The Basilica di San Francesco stands at the end of the street.
- parking_line: By car, use the San Francesco car park in Via Baldassarre Peruzzi; escalators connect it to the centre.
- ztl_line: The centre inside the walls is a limited-traffic zone (ZTL): check the rules before driving in.
- link_maps: Directions
- map_caption: A sketch, not to scale
- map_labels: Porta Camollia | Porta Ovile | Basilica di San Francesco | Osteria dei Rossi | Piazza del Campo | Duomo | Porta Romana

**Facts used:** address Via dei Rossi, 79/81 · 53100 Siena (profile.md, Identity); Piazza del Campo about 5 minutes on foot, Basilica di San Francesco at the end of the street (Place and story, researched lines approved 2026-11-24); San Francesco car park in Via Baldassarre Peruzzi, escalators to the centre, the whole walled centre is a ZTL (the copy says only that and "check the rules"), no tariff shown (Place and story, researched lines); Google Maps link (Identity); map labels as in version 1. Unchanged from version 2.

### domande
**IT**
- h2_line1: Domande e risposte
- h2_em: *per la vostra visita*

**EN**
- h2_line1: Questions and answers
- h2_em: *for your visit*

**Facts used:** none; the questions and answers come from the SEO file.

## SMALL PAGES

### privacy
**IT**
- h1: Informativa sulla privacy
- p1_title: Chi pubblica il sito
- p1_text: Il sito è pubblicato da ML SNC DI LANARO E FRESI, che gestisce l'Osteria dei Rossi. Sede: Via dei Rossi 79/81, 53100 Siena (SI). Partita IVA: IT00354250524.
- p2_title: Cookie e strumenti di analisi
- p2_text: Il sito non imposta cookie e non ha tracciamento né strumenti di analisi. Non ha moduli da compilare e non incorpora nulla da terzi. Conserva una sola voce tecnica nella session storage del browser, perché le animazioni di apertura (il cancello, il libro del menù e la mescita della carta dei vini) si vedano una volta per visita; il browser la cancella alla chiusura della scheda.
- p3_title: Caratteri, script e immagini
- p3_text: I caratteri, gli script e le immagini sono forniti dal sito stesso.
- p4_title: Link ad altri servizi
- p4_text: I link a Google Maps, WhatsApp, Instagram e Facebook aprono quei servizi, che hanno le proprie informative sulla privacy.
- p5_title: Come contattarci
- p5_text: Potete scrivere per posta a ML SNC DI LANARO E FRESI, Via dei Rossi 79/81, 53100 Siena (SI), oppure telefonare al +39 0577 287592.
- p6_title: Data
- p6_text: Questa informativa è del 25 novembre 2026.

**EN**
- h1: Privacy notice
- p1_title: Who publishes the site
- p1_text: The site is published by ML SNC DI LANARO E FRESI, which runs Osteria dei Rossi. Registered address: Via dei Rossi 79/81, 53100 Siena (SI), Italy. VAT number: IT00354250524.
- p2_title: Cookies and analytics
- p2_text: The site sets no cookies and has no tracking or analytics. It has no forms and embeds nothing from third parties. It keeps one technical entry in the browser's session storage so that the opening animations (the gate, the menu book and the pouring of the wine list) play once per visit; the browser deletes it when the tab is closed.
- p3_title: Fonts, scripts and images
- p3_text: Fonts, scripts and images are served by the site itself.
- p4_title: Links to other services
- p4_text: The links to Google Maps, WhatsApp, Instagram and Facebook open those services, which have their own privacy policies.
- p5_title: How to contact us
- p5_text: You can write by post to ML SNC DI LANARO E FRESI, Via dei Rossi 79/81, 53100 Siena (SI), Italy, or call +39 0577 287592.
- p6_title: Date
- p6_text: This notice is dated 25 November 2026.

**Facts used:** legal name, VAT number and registered address (profile.md, Identity); no cookies, tracking, analytics, forms or third-party embeds; fonts, scripts and images served from the site itself; map, WhatsApp, Instagram and Facebook are plain links (Tracking & legal); one technical session-storage entry (`odr-intro`) shared by the three opening animations, the gate, the menu book and the wine-list pour, removed by the browser when the tab closes (design-v3.md, section 6; unchanged from version 2); phone +39 0577 287592, no public email (Identity); notice date 25 November 2026 (as in version 2).

### 404
**IT**
- h1_line1: Nessuna porta
- h1_em: *in questa via*
- body: Questa pagina non esiste, ma la freccia dell'insegna vi riporta all'osteria.
- link_home: Alla pagina iniziale
- link_menu: Guarda il menù

**EN**
- h1_line1: No door
- h1_em: *on this street*
- body: This page does not exist, but the arrow on the sign points you back to the osteria.
- link_home: To the home page
- link_menu: See the menu

**Facts used:** the historic "Osteria" sign with its arrow (profile.md, Place and story, photo captions; sources/photos-2026-11-24.md, photo 19).

## Removed in version 3

Slots of version 2 that no longer exist. The builder must not render them on the home page.

- `tavola`: `dolceforte_row`, `coccio_row`, `crostini_row`.
- `pici`: `way_1`, `way_2`, `way_3`, `way_4`; `cta` (renamed `link_primi`).
- `dispensa`: `intro`; `cinta_row_1`, `cinta_row_2`, `cinta_row_3`; `tartufo_row_1`, `tartufo_row_2`, `tartufo_row_3`; `porcini_row_1`, `porcini_row_2`, `porcini_row_3`; `spaghetti_row_1`; `taglieri_row_1`, `taglieri_row_2`, `taglieri_row_3`. `caption_tagliere` is not removed: it moved from the Cinta block to the taglieri block.
- `fiorentina`: `price_line`, `gambero_line` (the sentence now lives in `perche.fact_4`), `cta` (renamed `link`).
- `dolce`: `row`.
- `casa`: `caption_counter`, `caption_lantern`, `caption_photos` (replaced by `gallery_caption_1` to `gallery_caption_4`; the three-tile strip goes).
- `cantina`: `caption_amaro` (the amaro photo is now the fourth photo of the `casa` gallery); `caption_pour` (not used: the built pages do not use it).
- `dispensa`: `caption_formaggi`, `caption_lardo`, `caption_crostoni` (kept above as lines, but the built pages do not use them).
- Sentences gone with them: "dice il menù" (Cinta, porcini), "Sul menù si chiamano «Cantuccini e Vin Santo»" (dolce), the Tegamata line about the Crete Senesi farm, the "1992" of `spaghetti` and of the contrada timeline, the street-name and "la nostra porta è lungo la discesa" sentence of `contrada` (it stays on the Dove siamo page, block `via`), the "Il resto viene da sé" line of `casa`.
- No price, no "€" and no amount stands in any home-page slot. The menu page slots (`note_cover`) keep theirs.

## Left out for lack of an approved fact

- Any email address: none is approved.
- Surnames of Luca and Max, Max's role, who "l'Oste" is (the deck only says that the Oste recommends a dish, as the menu flag does), and any quote from them.
- A walking time from the San Francesco car park to the door, and any parking tariff.
- Where the door sits on the street (the profile does not locate no. 79/81 on the slope).
- Whether the osteria opens on Palio days or public holidays, and any holiday hours.
- Allergens for every dish.
- Whether the osteria makes its pici itself, how the dough is worked, and any ingredient beyond flour and water in the pici definition.
- Where the truffle and the porcini come from, their species and seasons (the founder says fresh truffle all year round; the menu flags the porcini dish as seasonal and the truffle dish as "di stagione"; the copy repeats each statement only where it is made, never both in one block, and does not reconcile them).
- Any tradition of truffle, porcini, cheese boards, lardo or spaghetti alla chitarra beyond the approved lines; any history of Vin Santo or cantucci beyond "Tuscan almond biscuits dipped in the sweet Tuscan dessert wine to end the meal"; where the osteria's cantucci and Vin Santo come from.
- That the spaghetti have been on the menu since the day the osteria opened (the menu says "in menù dal 1992", the profile says the osteria opened in 1992; the link is not stated).
- Tasting notes, grape varieties, ageing, vintages and food pairings for any wine; which Chianti or Montalcino is poured by the glass; wine prices.
- The three readings still waiting for the founder's proofreading ("Chianti Domasco DOC", "Bolgheri Bianco Papero", producer "Poggio Canzano"), and the lead's group heading "Rosé e bollicine": they come only from the JSON and are not quoted in this deck.
- Whether the "gran tagliere di salumi" of the photos is the same dish as the menu's Tagliere del Cacciatore: the deck names them as two boards.
- Who answers WhatsApp and how fast, so no reply-time promise is written.
- Dates of the building or its vaults, and any claim that the dolceforte recipe is unchanged or that the menu's "antica ricetta medievale" line holds for today's dish.
- The uniqueness claims ("esclusiva", "gli unici a Siena e provincia"), the "migliori carni" wording and the Ravioli con Zucca Gialla description: none is used.
- Dogs, children, accessibility, vegetarian options: no approved fact.
- Any rating, review, ranking or award other than the single meat-guide line in `perche`, which uses the profile's verb "listed".
- A profile definition of "contrada" and "brucaiolo": the English glosses ("a district of Siena", "a man of the Bruco contrada") are plain-language help, not profile lines; the founder may strike them.
- The REA number: not confirmed.

## Notes for the page builder

- Home order and ids: `porta`, `perche` (new, no numeral), `casa` (I), `contrada` (II), `tavola` (III), `pici` (IV), `dispensa` (V, with the `fiorentina` band at its end), `strip` (desktop only, after the fiorentina band), `dolce` (VI), `cantina` (VII), `prenota`. Kickers number the seven chapters I to VII. The rail has nine stops (`global-rail`). Anchors are in design-v3.md section 2.
- Headings: each h1/h2/h3 is two slots, line 1 upright and the `*italic*` completion on its own line. No full stop in any heading, kicker, label, caption or button. Sentence slots (body, lead, intro, notes, hours_note, positioning_line, the `perche` facts, `address_line`) keep their full stops where written. In `tavola` and `dispensa` the h3 slots are `<block>_h3_line1` and `<block>_h3_em`.
- The home page has no dish row, no price and no menu quote. The dish row format (`name | line | price | badge`) is gone from the home page; the menu page is generated from the menu source, not from this deck.
- English prices are written "2.50 €" (menu page only). Italian dish names stay in Italian in both languages.
- `global-nav` `whatsapp_text`: the message that opens prefilled in WhatsApp (`https://wa.me/393887587145?text=` plus the URL-encoded text of the page's language). Every WhatsApp link on the site uses it. The `___` blanks are for the guest to fill in.
- `global-cta-bar` `call_label` and `whatsapp_label` are the new phone-bar labels ("Prenota: chiama" 15 characters, "Prenota su WhatsApp" 19; EN "Book: call" and "Book on WhatsApp" 16). The two `*_aria` slots now start with the visible label (WCAG 2.5.3, label in name) and then add the number: IT "Prenota: chiama l'osteria al numero +39 0577 287592" and "Prenota su WhatsApp al numero +39 388 758 7145"; EN "Book: call the osteria on +39 0577 287592" and "Book on WhatsApp, number +39 388 758 7145". The call names carry the landline; the WhatsApp names carry the WhatsApp number, which is the mobile since 2026-12-04.
- `porta` new slots: `address_line` (text under the lead, with the "Piazza del Campo" walk), `directions_link` (text link beside it to the Maps URL), `phone_line` (the number as a `tel:+390577287592` link with its lead-in). The h1 is unchanged. `cta_primary` is now "Prenota un tavolo" in Italian; `opening_short` now names lunch and dinner.
- `perche` (new section): `kicker` over four lines, `fact_1` to `fact_4`, one icon each: `fact_1` icon-porta, `fact_2` icon-torre, `fact_3` icon-volta, `fact_4` the fiorentina icon (as built; design-v3.md section 5 named icon-tagliere). This is the only place with the Gambero Rosso line. On phones two by two.
- `casa`: `quote`, `quote_it`, `quote_source`, `h2_*`, `body_*` as before (the large Bodoni quote; on the English pages `quote_it` shows the verbatim Italian line). Pinned gallery: `gallery_kicker` (small line above the caption, with the lantern icon), `gallery_caption_1` to `gallery_caption_4` for the photos `sala-bancone-vista-cucina`, `lanterna-ferro-battuto`, `fotografie-storiche-siena-contrada`, `amaro-al-bancone` in that order (also the `figure` captions of the no-JavaScript state), `gallery_progress` (pattern for the four arch buttons, `{n}` and `{total}` are replaced; use it as the button's accessible name), `gallery_exit` (link to `#contrada`). The three old strip captions are gone.
- `contrada`: no `caption_photos`; `caption_sign` and `link_dove` as before. `link_dove` goes to `/dove-siamo/` (EN `/en/find-us/`); `prenota` has the same slot. The three timeline steps keep their three slots, without names. By the lead's decision the year 1992 appears in the h2, in the timeline (`step_1_year: 1992`) and in `perche`; "Luca e Max" appears only in `body_2`.
- `tavola`: `index_label` is the accessible name (aria-label) of the row of seven line icons; `index_cinghiale` to `index_cantucci` are the visible one-word labels and link to `#dolceforte`, `#pici`, `#cinta`, `#tartufo`, `#porcini`, `#fiorentina`, `#dolce` in this order, with icons icon-cinghiale, icon-pici, icon-cinta, icon-tartufo, icon-porcino, icon-fiorentina, icon-tuffo. `caption_umido` and `caption_contorni` belong to the two tiles of the cinghiale al coccio block (`cinghiale-in-umido-coccio`, `piatti-con-contorni-tavola`).
- Menu links on the home page use two wordings only: "{dish}, nel menù" / "{dish}, on the menu" for one dish, and "Tutti i {section} nel menù" / "All the {section} on the menu" for a section. At most one per block. Destinations: `tavola.link_secondi` to the dish `#cinghiale-in-dolce-forte` of the menu page (`/menu/#cinghiale-in-dolce-forte`, EN `/en/menu/#cinghiale-in-dolce-forte`), under the dolceforte paragraph; `pici.link_primi` to `/menu/#primi`; `dispensa.cinta_link` to the Tegamata di Cinta Senese entry of the menu page (dish id, section `#secondi`); `dispensa.tartufo_link` to the Medaglione di Filetto alla Griglia con Tartufo entry (dish id, section `#griglia`: on the built menu the medaglione is in the Griglia section); `dispensa.porcini_link` to the Tagliatelle ai Funghi Porcini entry (dish id, `#primi`); `dispensa.spaghetti_link` to the Spaghetti alla Chitarra entry (dish id, `#primi`); `dispensa.taglieri_link` to `/menu/#antipasti`; `fiorentina.link` to the Bistecca alla Fiorentina entry (dish id, `#griglia`); `dolce.link_dolci` to `/menu/#dolci`. Same paths under `/en/menu/`. The hero `cta_secondary` ("Guarda il menù") goes to `/menu/`.
- `dispensa`: five larders, each with its own id; the `intro` is gone. `caption_tagliere` is now the photo of the taglieri block (`gran tagliere di salumi`). `caption_cinta_tagliatelle` stays in the Cinta block. `caption_tartufo` is the whole-truffle photo. `caption_formaggi`, `caption_lardo` and `caption_crostoni` are removed in version 3 (the pages do not use them).
- `fiorentina`: `h3_line1`, `h3_em`, `body`, `link` (renamed from `cta`; goes to the fiorentina entry of `/menu/#griglia`). In the place of the price line goes the steelyard drawing. There is no price and no meat-guide line here.
- `dolce`: no row; `link_dolci` sits beside the dipping-cantuccio drawing.
- `cantina`: `caption_door` and `caption_grotto` are the two large tiles of design-v3.md section 3; `caption_pour` is removed in version 3 (the pages do not use it). `wines_list` uses " · " between the three names. `cta` goes to `/vini/` (EN `/en/wine-list/`). The `menu-page` `wine_link` goes to the same page.
- `strip` (new, desktop only, after the fiorentina band): `title` ("Prenota un tavolo" / "Book a table"), `call_label` (link `tel:+390577287592`), `whatsapp_label` (link to WhatsApp with the prefilled `whatsapp_text`), then the online booking button (`prenota.btn_online`). Phones keep the fixed bar.
- `prenota`: heading "Prenota un tavolo / *per telefono, WhatsApp o online*"; `btn_online` ("Prenota online" / "Book online") is the third button, to the online booking page, and the same slot is used in the strip, in the Dove siamo first screen and in the booking blocks of the menu and the wine list; `lead` no longer says the number is the same (WhatsApp has its own number since 2026-12-04); the hours stand once in this block (`hours_title`, three rows, `hours_note`); `hours_note` is kept.
- `dove-page`: `hero_hours` is one line with the days and the two services, `hero_hours_note` the call-to-confirm line beside it; the first screen shows address (`lead`), `btn_maps`, `btn_call`, a WhatsApp link, the online booking button and these two. `address_block`, `walk_line`, `parking_line`, `ztl_line` as before; `foot_title` and `car_title` are the two small titles of the "A piedi" and "In auto" blocks. The green hours band uses `hours_h2_line1` and `hours_h2_em` and the `prenota` slots (`link_dove` can be hidden there). `dove-page` h1: "Dove siamo / *a Siena, in Via dei Rossi*" and "Find us / *in Siena, on Via dei Rossi*". `address_block` uses " // " as the line break. `hours_compact` uses " / ". `map_labels` uses " | " between the seven labels.
- Headings changed in version 3 (Italian old to new): pici "I pici / *una pasta del Senese*" to "Pici a Siena / *una pasta del Senese*"; dispensa "Cinta, tartufo, porcini / *e il resto della dispensa*" to "Cinta Senese, tartufo, porcini / *dalla dispensa dell'osteria*"; cantina "La grotta / *verso la cantina*" to "Vini toscani / *in cantina, oltre la grotta*"; prenota "Prenota / *per telefono o WhatsApp*" to "Prenota un tavolo / *per telefono o WhatsApp*", and then to "Prenota un tavolo / *per telefono, WhatsApp o online*" when the online booking button went live (2026-11-27). Unchanged: `porta` h1, casa, contrada, tavola, dolce.
- `casa` `quote`/`quote_it`: show once on the Italian pages.
- `vini-page`: the three `note_*` lines sit under the "Chianti", "Montepulciano" and "Montalcino" headings of the list; the rest of the list, wines and producers are generated from `sources/wine-list-2026-11-25.json`, never typed in a template, and carry no prices. `note_prices`, `note_glass`, `note_names` go in the notes block at the end of the list. `h1` carries "carta dei vini" and "Siena" (IT) and "wine list" and "Siena" (EN).
- Menu page h1: "Il menù dell'osteria / *a Siena*" and "The osteria's menu / *in Siena*". The menu page and the wine-list page each end with a food or wine questions heading (`faq_h2_*`), whose questions come from the SEO file.
- Intros: `menu-intro` and `vini-intro` slots are overlay text only; `skip` is the visible button, `label` the aria-label of the animation. `global-intro` is still the gate. All three share the session-storage entry described in `privacy`.
- Privacy: slots `h1`, then `p1_title`/`p1_text` to `p6_title`/`p6_text`; `p6_text` is dated 25 November 2026. Flag the page for the founder's legal check before launch.
- Link destinations: Prenota leads to `#prenota`, with `tel:+390577287592`, `https://wa.me/393887587145` and the online booking page `https://app.digialto.com/prenota/osteria-dei-rossi`; `link_maps`, `btn_maps` and `directions_link` go to `https://maps.google.com/?cid=5066073290586870112`; footer social links are `https://www.instagram.com/osteriadeirossi/` and `https://www.facebook.com/osteriadeirossi`; `intro_skip` skips the gate animation; the 404 `link_home` goes to `/`.
- `menu-page` `faq_pici_link`: a line under the FAQ block; it goes to the home page's pici chapter, `/#pici` (EN `/en/#pici`).
- `vini-page` `drinks_link`: a text link in the notes block at the end of the list, after `note_glass`; it goes to `/menu/#bevande` (EN `/en/menu/#bevande`).
- `dove-page` `closing_link_story`, `closing_link_menu`, `closing_link_wine`: three text links in the closing block of the Dove siamo page; they go to `/` (EN `/en/`), `/menu/` (EN `/en/menu/`) and `/vini/` (EN `/en/wine-list/`).
- The meat-guide line appears once per language, in `perche` only. Do not repeat it in titles, meta, schema or alt text beyond what the SEO file decides.
- Approved facts deliberately not used on the home page: the UNESCO listing since 1995, the Bruco's side of the street, the 13th-century description of Porta Ovile, the Crete Senesi farm of the Tegamata. They may serve the SEO file or the journal.
- The hero `opening_short` and `hours_compact` are short forms; the full hours are in `prenota`.
