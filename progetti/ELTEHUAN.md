# Progetto: mappa Eltehüan, la foresta dei Thalren

Terza mappa di Smokestack Symphony (dopo Valley of Bridges e Illumina). Progetto iniziato il 29 novembre 2026; qui ci sono i prompt PixelLab dei disegni da fare e le decisioni prese finora. Stato (13 dicembre 2026): **la mappa è nel gioco** dalla **v100** (2 dicembre), sorteggiata a ogni partita con le altre mappe (all'inizio 1 su 3 con Valley of Bridges e Illumina; dalla v107 c'è anche Grundholm); i suoi mostri sono arrivati con la **v106** (11 dicembre). I disegni delle sezioni 1, 3 e 4 sono stati fatti e sono nel gioco; quello che resta è nella sezione 5.

**Decisioni prese finora**
- Tanta foresta, con zone bruciate dal magma dei Nani (i Thalren sono arrabbiati con loro).
- Solo acqua, ai lati e non nel mezzo.
- I gruppi di alberi (boschi) fermano le unità; gli alberi singoli sono solo decorazione.
- Forma della mappa (approvata dall'utente il 1 dicembre, 16:10): vedi sezione 5.
- Mostri (sorteggio scelto dall'utente il 9 dicembre, nel gioco dall'11): vedi sezione 5.

L'utente: terza mappa, **Eltehüan**, la foresta dei Thalren. Tanta foresta, con zone **bruciate** (i Thalren sono arrabbiati coi Nani per il loro continuo uso di magma: le bruciature sono i segni del magma nanico). Solo **acqua** (niente lava, niente fanghi), **non nel mezzo**: acqua ai lati, il centro resta foresta. Forma della mappa e regole (cosa ferma le unità, mostri) ancora da decidere. Cartelle `pixellab/eltehuan/<cartella>`. **Niente rosso puro** negli oggetti (colore della squadra); base piatta senza ombra disegnata (l'ombra la mette il gioco).

## 1. Tileset del terreno
PixelLab "top-down tileset", tessere **64×64** come i set di Valley of Bridges (`pixellab/terreno/`, foglio 320×256). **Il "sotto" è lo stesso in tutti e 4 i set** (lezione di Illumina: se il sotto cambia, dove due set si toccano il terreno cambia colore). Se PixelLab permette di riusare il terreno base di un set già fatto, partire da quello del set 1; altrimenti lo uniforma Claude come per Illumina (`tools/illumina/sotto_comune.py`).

Sotto comune (S): `dark damp forest floor of black soil covered with fallen brown and ochre leaves, small twigs and thin roots`

1. `foresta_muschio` (il terreno principale): sotto S; sopra `thick soft forest moss and short wild undergrowth in dark olive and sage green, tiny ferns and clover, a few small mossy stones`; passaggio `uneven edge of moss with exposed roots and scattered fallen leaves`.
2. `sentiero_elfico` (strade e piazze delle basi): sotto S; sopra `old elven forest path of flat grey stones set in packed earth, pale green moss in the seams, a few fallen leaves`; passaggio `small roots, ferns and loose stones along the edge of the path`.
3. `foresta_bruciata` (zone del magma nanico): sotto S; sopra `burnt forest ground of black charcoal soil and grey ash, charred twigs and leaves, a few very faint dim orange embers`; passaggio `scorched edge of half-burnt brown grass and curled singed leaves fading into ash`.
4. `riva_acqua` (laghi e ruscelli ai lati): sotto S; sopra `clear calm dark teal forest water, soft ripples, a few floating leaves`; passaggio `muddy bank with reeds, mossy stones and tree roots dipping into the water`. (L'acqua dentro può prenderla il gioco, che la fa già scorrere con increspature e riflessi come il fiume.)

Controlli di Claude all'arrivo: tessere 64, tileset completo (16 combinazioni d'angolo), tessere piene senza cuciture, stesso sotto nei 4 set (colori confrontati), braci del set bruciato tenui (niente rosso).

## 2. Oggetti già pronti da riusare
- Foresta viva: `albero_verde` 01-04, `albero_lanterna`, `albero_antico1-2`, `albgig` (albero gigante animato, ferma le unità), `tronco`, `ceppi`, `funghi`, `fungo_grande`, `cespuglio`, `cespuglio_fiori`, `siepe` (`siepe_recinto` poco), `ciuffi`, `fiori`, `rocce_grigie`; pareti delle alture `pareti/radici` e `pareti/sassi`.
- Zone bruciate: `albero_bruciato` 01-04, `albero_secco` (ai margini), `crateri`, `ossa` (pochi), chiazze di `roccia_lava` (crosta nera con crepe: il magma raffreddato) dentro le bruciature; tracce dei Nani SOLO nelle bruciature: `carro_rotto`, `barili`, `ingranaggio`, `tubi` (pochi: raccontano chi ha bruciato).
- Non usare: lampioni, panchina, bancarelle, pompe, casse, filo spinato, gomme, tutto Illumina e il mare dei Submariner.

## 3. Oggetti nuovi
Coda comune (E): `, enchanted elven forest of the Thalren, pixel art, HD-2D style, low top-down view, muted natural colors, crisp dark outline, transparent background, no pure red`
1 direzione, nessuna animazione salvo dove scritto.

| # | Cartella | Misura, varianti | Prompt (+ coda E) |
|---|---|---|---|
| 1 | `albero_mezzo_bruciato` | 128, 4 | `single old broadleaf tree half burnt: one side of the trunk charred black and cracked with bare burnt branches, the other side still alive with dark olive green leaves, grey ash at the roots, full tree from roots to top` |
| 2 | `tronco_bruciato` | 128, 4 | `big fallen charred tree log lying on the ground, black cracked bark, a few very faint orange embers in the cracks, grey ash around, wider than tall` |
| 3 | `ceppo_bruciato` | 64, 4 | `charred broken tree stump, black cracked wood, a thin wisp of grey smoke, grey ash at the base` |
| 4 | `germogli_cenere` | 64, 4 | `a few small fresh green sprouts and tiny ferns growing out of black ash and charcoal, new life after a forest fire` |
| 5 | `felci` | 64, 4 | `dense clump of wild forest ferns, dark green and olive fronds, a few curled young fronds` |
| 6 | `pietra_runica` | 128, 4 | `tall ancient elven standing stone of grey rock covered in moss and ivy, carved leaf-shaped runes glowing faint pale green, small ferns at the base, taller than wide` |
| 7 | `trivella_nanica` | 128, 2 | `abandoned dwarven magma drilling rig sunk into burnt forest ground, blackened riveted iron frame, a broken drill bit, cracked magma pipes with cold black lava crust, scorched ground and charred stumps around, dieselpunk, abandoned` |
| 8 | `colata_spenta` | 128, 4 | `flat tongue of cooled black lava crust flowing over burnt forest ground, thin dim orange cracks, charred twigs trapped in the crust, flat on the ground, wider than tall` |
| 9 | `canneto` | 64, 4 | `small clump of tall reeds and cattails growing from shallow water, a thin ring of ripples at the waterline` |
| 10 | `ninfee` | 64, 4, vista dall'alto | `a few round lily pads and one pale flower floating on water, seen from directly above, no water drawn, flat, no shadow` |
| 11 | `masso_riva` | 64, 4 | `mossy grey boulder half in shallow water with roots wrapped around it, a thin ring of ripples at the waterline` |

Facoltativi (VFX Creator, ciclo): `lucciole` (`a few tiny glowing pale green fireflies drifting slowly in the air, seamless loop, pixel art, transparent background, no ground`) per la notte; `fumo_brace` (`a thin wisp of grey smoke rising from a smoldering ember, seamless loop, pixel art, transparent background`) sulle bruciature.
Acqua: niente oggetti del mare (no `mare_*`) e niente oggetti di terra nell'acqua.

Controlli di Claude all'arrivo: misure e cornice, 0 rosso puro, varianti della stessa grandezza, vista giusta (ninfee dall'alto), canneto/massi con il solo anello d'acqua (l'acqua la fa il gioco).
## 4. Gruppi di alberi (foreste) (29 novembre, 22:50)
L'utente: mancavano le foreste, cioè gruppi di alberi in un disegno solo (chiome che si toccano, più naturali di alberi singoli messi vicini). Oggetto **256×256** (se PixelLab non lo permette, 192×192: il gioco lo ingrandisce), 1 direzione, nessuna animazione, **4 varianti per tipo**. Il gruppo è **più largo che alto**, tronchi in basso, alberi grandi più o meno come quelli singoli (`albero_verde`), niente terreno disegnato intorno alle radici. Coda comune: coda E della sezione 3 + `, the whole group stays fully inside the frame`.

| # | Cartella | Prompt (+ coda) |
|---|---|---|
| 1 | `bosco_fitto` | `dense group of four or five old broadleaf trees growing close together, overlapping rounded crowns of dark olive and sage green leaves, gnarled trunks and roots, a few ferns and bushes between the trunks, wider than tall` |
| 2 | `boschetto` | `small group of two or three broadleaf trees growing together, overlapping dark olive green crowns, a small bush and ferns at their feet, wider than tall` |
| 3 | `bosco_antico` | `group of three huge ancient elven forest trees with very thick twisted trunks covered in moss and ivy, big exposed roots, wide dark green crowns, faint pale green glow among the roots, wider than tall` |
| 4 | `bosco_margine_bruciato` | `group of four broadleaf trees at the edge of a forest fire: the trees on the left still green and alive, the trees on the right charred black with bare burnt branches, grey ash and half-burnt bushes at their feet, wider than tall` |
| 5 | `bosco_bruciato` | `group of four or five dead charred trees standing close together, blackened cracked trunks, bare broken branches, a few very faint dim orange embers in the cracks, grey ash and burnt stumps at their feet, wider than tall` |
| 6 | `bosco_riva` | `group of three willow-like trees with drooping dark green leaves leaning over the water's edge, roots reaching into shallow water, reeds at their feet, a thin ring of ripples at the waterline, wider than tall` |

Per il bordo bruciato (n. 4) servono anche varianti specchiate: le fa il gioco (verde a destra), non serve disegnarle.
Controlli di Claude all'arrivo: misure e cornice (chiome mai tagliate), 0 rosso puro, varianti della stessa grandezza, alberi in scala con quelli singoli (confronto con `albero_verde`). **Decisione dell'utente (29 nov, 22:52): i gruppi di alberi FERMANO le unità** ("Ovvio che fermeranno le unità"): impronta = solo la zona dei tronchi, non le chiome (calcolata dalla sagoma come `ILLFOOT` di Illumina); mappe tutte percorribili da unità piccole e grandi, nessun incastro, giacimenti raggiungibili. **Decisione dell'utente (30 nov, 14:36): gli alberi singoli di Eltehüan restano solo decorazione** (non fermano le unità, come in Valley of Bridges): "Decorazione vanno benissimo".

## 5. Com'è nel gioco (v100 e v106) e cosa resta

**Forma della mappa (v100, 2 dicembre)**
- Campo 140×104, tutto in piano (niente altipiani), basi negli stessi posti delle altre mappe.
- Al posto del fiume una **cintura di boschi** (i gruppi di alberi della sezione 4, fermano le unità) lungo la stessa linea del fiume; serpeggia un po' e ha il bordo frastagliato (richiesta dell'utente del 1 dicembre sera: "cintura troppo dritta").
- **Quattro corridoi** attraversano la cintura: i 2 vicini al centro (al posto dei ponti) sono chiusi all'inizio da un **tronco bruciato** da rompere, come i blocchi della Valley; i 2 verso i bordi sono aperti.
- **Quanto è bruciato**: una fascia di circa 13 caselle lungo tutto il bordo, con il margine irregolare. Le basi stanno nella fascia bruciata, su uno spiazzo di sentiero elfico. Al centro c'è la foresta viva.
- **Acqua**: un lago grande (a volte un secondo più piccolo, a volte un ruscello verso il bordo) sui lati lunghi, mai nel mezzo.
- Giacimenti lontani dalla cintura; boschi sparsi, trivelle naniche e pietre runiche messi a caso (quelli che chiuderebbero una sacca vengono tolti).

**Disegni usati**: i 4 tileset della sezione 1 (muschio, bruciato, riva d'acqua, sentiero elfico) sopra il terreno di foglie; tutti gli 11 oggetti nuovi della sezione 3; i boschi della sezione 4 `bosco_fitto`, `boschetto`, `bosco_antico`, `bosco_margine_bruciato`, `bosco_bruciato`. Al posto delle `lucciole` ci sono i **fuochi fatui** (VFX dell'utente, 1 dicembre sera), più luminosi di notte.

**Mostri (v106, 11 dicembre)**: sorteggiati dal seme della mappa a ogni partita, uguali nelle due zone (una per lato, tra la cintura di boschi e la base). Di giorno il **Colosso fossile** o il **Cavaliere di madreperla**; di notte la **Mietitrice di cenere** o la **Dama dei fuochi fatui** (fluttua e rallenta chi colpisce).

**Ancora da fare**
- `bosco_riva` (sezione 4, n. 6) è disegnato e nel file, ma non viene ancora messo sulla mappa: si potrebbe usare intorno ai laghi.
- `fumo_brace` (VFX facoltativo della sezione 3) non è stato fatto.
- Nessun'altra decisione aperta: forma, mostri e parte bruciata sono decisi.
