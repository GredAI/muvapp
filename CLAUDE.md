# Muvapp — Documentazione per Claude

## Cos'è Muvapp
PWA (Progressive Web App) che guida l'utente negli esercizi delle sue schede di allenamento, esercizio per esercizio e serie per serie, con timer di recupero e un timer a fasi configurabile per allenamenti "a tempo". Include anche il palinsesto dei corsi della palestra (FitActive Castenaso) e un piano settimanale. App single-file: tutto il codice (HTML, CSS, JS) è in `index.html`. Nessun framework esterno.

Nata come costola di Vivenda ma tenuta volutamente **separata** (progetto/repo a parte) per non appesantire Vivenda con la logica di timer/allenamento.

## URL produzione
**https://gredai.github.io/muvapp/** (lo slash finale conta, vedi sezione bug risolti)
Repository: https://github.com/GredAI/muvapp

## File principali
- `index.html` — l'intera app
- `sw.js` — Service Worker (cache name `muvapp-vN`, incrementare a ogni modifica rilevante)
- `manifest.json` — configurazione PWA (**usa URL assolute**, vedi sotto)
- `icon-192.png`, `icon-512.png` — icone PWA generate via script (dumbbell stilizzato arancione su sfondo scuro)

## Come aggiornare l'app
```bash
cd ~/Documents/Muvapp
git add .
git commit -m "descrizione"
git push
```
Poi su iPhone: chiudere del tutto l'app (swipe su dall'app switcher, non solo tornare alla home) e riaprirla con rete attiva — il SW è network-first per l'HTML quindi prende sempre l'ultima versione.

**Branch:** `main` (non `master` come Vivenda — qui non serve il remapping).

## Architettura

### Storage
Tutto in **localStorage** del dispositivo, nessun backend/cloud. Chiavi usate:
- `ac_settings` — `{sound, restDefault, voice, textScale (100-200, %), landscapeExtra (0-100, % aggiunta in orizzontale, default 20)}`: dimensione testo via `-webkit-text-size-adjust` su `<html>` (`applyTextScale()`, ricalcolata a resize/orientationchange)
- `ac_history` — array di date ISO delle sessioni di allenamento completate
- `gym_calories` — oggetto `{nomeCorso: kcal}`, inserito manualmente dall'utente
- `gym_my_week` — oggetto `{"Giorno|NomeCorso|OraInizio": true}`, selezione personale dei corsi che l'utente intende fare
- `ex_notes` — `{"routineId|nomeEsercizio": [{d:'AAAA-MM-GG', w:'peso kg', n:'nota'}]}`: peso e note per esercizio, solo schede Ego (una voce per giorno; compare "Ultima volta"). Incluso in backup/import. Dati personali: il file di backup NON va messo nel repo (pubblico).

- `ac_log` — `[{d:'AAAA-MM-GG', t:ISO, id, title, done, ex, tot}]`: registro degli allenamenti (completati `done:true`, o parziali se si esce con "Termina qui"); alimenta il 🗓 Calendario (`#view-cal`, `openCal()`); le voci vecchie di `ac_history` senza dettagli compaiono come "Allenamento (dettagli non registrati)". Incluso nel backup.
- Corsi FitActive fatti: voci di `ac_log` con `type:'course'` (`id`=`gymKey`, `start`, `end`), segnate con "Segna fatto" dalla card Oggi (`todayCoursesHTML`) o dalla settimana (`renderWeekPlan`, ora basata sui corsi selezionati in "La mia settimana" e non più su `WEEKLY_PLAN`, che resta nel codice ma inutilizzato). Nel calendario sono pallini blu.
- `home_notes` — testo libero delle 📝 Note in home (salvataggio automatico a ogni digitazione). Incluso nel backup.
- `ac_archived` — array di id scheda archiviate (🗄 sulla card, filtro "Archiviate" con "↩ Ripristina"). Incluso nel backup.
- Uscita dalla sessione (✕): modal con "Esci e riprendi dopo" (mantiene `ac_active_session`, in home card ▶️ Riprendi, valida 24 h), "Termina qui" (logga parziale se almeno una serie fatta) o "Continua".
- `body_checks` — `[{d:'AAAA-MM-GG', kg, bf, bw, mm, kcal, bm, bmi}]`: misurazioni corporee inserite a mano da "📏 Misurazioni" (variazione assoluta e % rispetto alla rilevazione precedente). Solo sul telefono, incluso nel backup; NESSUN valore nel codice (repo pubblico).

Backup/ripristino in Impostazioni (⚙️ in home): **Salva backup** scarica un JSON con tutte le chiavi sopra; **Importa backup** le ripristina da file.

**Nota importante:** come per Vivenda, il profilo Home Screen (icona installata) e Safari hanno storage **isolati** su iOS. Svuotare la cache/dati di Safari non cancella i dati della app installata. Per cancellarli davvero serve Impostazioni → Generali → Spazio iPhone → Muvapp → Elimina App.

### Service Worker
- **Network-first per navigazioni/HTML**, **cache-first per il resto** (icone, manifest).
- Tutti i percorsi in `ASSETS` sono relativi (`./index.html` ecc.), mai assoluti — vedi bug risolti.
- Cache name `muvapp-vN`: incrementare la `N` a ogni deploy per invalidare la cache vecchia.

## Modello dati

### ROUTINES (schede di allenamento)
Array di schede, ciascuna con `id`, `title`, `subtitle`, `category` (Petto/Upper Body/Collo/Braccia/Palestra/Riabilitazione), `duration`, `frequency`, `restSeconds` (default recupero), `notes` (array di avvertenze/consigli mostrate col pulsante ℹ️ in sessione), `suggestedDays` (opzionale), `exercises[]`.

Ogni esercizio: `name`, `muscles[]` (nomi muscolo, vedi `MUSCLE_COLORS` per i colori dei pallini), `equip`, `instr`, `sets`, `reps`, `rest` (override opzionale del recupero di default), `load` (carico consigliato, es. "40-60 kg"), `section` (etichetta per raggruppare visivamente, es. "Workout A"), `warmup` (bool, badge "Riscaldamento"), `detail` (opzionale: array `[titolo, testo]`; se presente compare il pulsante "📖 Spiegazione completa" che apre `#detail-sheet`, mentre `instr` resta il testo breve nella schermata; per ora "Pulley basso", "Lat triangolo", "Leg Curl in piedi", "Hack Squat", "Lat machine (alternativa alla Vertical)", "Triceps al cavo (alto, un braccio)", "Curl alla panca Scott" e "Pulley basso" con sezione sedile/gambe).

Schede attuali (9): `pettorali-elastici`, `upper-body-elastico`, `programma-collo`, `braccia-elastici`, `sala-pesi-domenica`, `accessori-spalla`, `lassita-lunedi`, `lassita-giovedi`, `lassita-venerdi`.

**Nota sulla scheda `lassita-lunedi`:** l'esercizio "Rotazioni Esterne con Elastico/Cavo" ha ripetizioni stimate (10-12) perché la scheda originale non le riportava — da confermare con l'utente se serve precisione.

### WEEKLY_PLAN (piano settimanale)
7 giorni, ciascuno con `classLabel` (corso FitActive del giorno), `extra` (note/priorità), `routineId` (scheda collegata, opzionale), `cardio`. Mostrato in home come card "Oggi" + pulsante "Vedi la settimana intera".

### GYM_SCHEDULE (palinsesto corsi FitActive Castenaso)
Array di corsi `{day, name, tag, start, end, uncertain?}` per Lun-Sab. Sezione "🏋️ Corsi in Palestra" in home, con tab per giorno, campo kcal editabile per corso (salvato per nome corso, condiviso tra le occorrenze dello stesso corso in giorni diversi), e un cerchietto per aggiungere il corso a "La mia settimana in palestra" (vista separata, raggiungibile col pulsante 📋).

**Attenzione:** molte voci serali (dopo le ~17) sono marcate `uncertain:true` perché trascritte da screenshot con testo piccolo/stilizzato — vanno verificate con l'utente prima di fidarsene del tutto. Il palinsesto reale cambia periodicamente (è già stato aggiornato una volta in questa conversazione): quando l'utente manda uno screenshot nuovo, sostituire l'intero array `GYM_SCHEDULE`.

## Motore sessione allenamento
Flusso a due fasi per ogni serie (per evitare che un tap segni erroneamente una serie come fatta):
1. Bottone mostra **"Inizia Serie N"** → tap → diventa **"Segna Serie N completata"** con un pulsante "Annulla" sotto per tornare indietro senza segnare nulla.
2. Secondo tap → la serie si segna fatta (pallino verde), parte il recupero.

`session.progress` è un array (una voce per esercizio) così navigare avanti/indietro tra esercizi **non** azzera il progresso già fatto (bug risolto, vedi sotto). Pulsante "↺ Reset" per azzerare manualmente il conteggio dell'esercizio corrente.

Timer di recupero: pausa, ±15s, salta. Timer a tempo (⏱️ in sessione): fasi configurabili (spinta/pausa/ritorno/pausa) per ripetizione, utilizzabile su qualsiasi esercizio anche non preconfigurato.

## Problemi risolti (storico)

- **404 su GitHub Pages dall'icona Home Screen**: `manifest.json` aveva `start_url`/`scope` assoluti (`"/"`), che puntavano alla radice del dominio invece che a `/muvapp/` (repo di progetto, non root). Prima tentata la correzione con percorsi relativi (`"./"`), non sufficiente/affidabile su iOS → risolto con **URL assolute complete** (`https://gredai.github.io/muvapp/`) per `start_url`, `scope` e `icons[].src`.
- **Icona Home Screen rimasta "incastrata" sulla versione rotta**: su iOS le app installate hanno uno storage/WebClip isolato che non si pulisce rimuovendo solo l'icona. Soluzione definitiva: Impostazioni → Generali → Spazio iPhone → Muvapp → Elimina App (non solo togliere l'icona), poi riavviare il telefono, poi reinstallare.
- **Icona generica "M" invece del disegno arancione**: causata da `"purpose": "any maskable"` sulle icone del manifest — iOS non gestiva bene il mascheramento con questo disegno (bordi non in "safe zone") e ripiegava su una lettera generica. Rimosso `maskable`, lasciato solo `"purpose": "any"`.
- **Tornando all'esercizio precedente si perdeva il progresso delle serie**: `nextExercise`/`prevExercise` resettavano uno `setIndex` scalare condiviso. Risolto passando a `session.progress[]` (un contatore per esercizio).
- **Tap su "Serie completata" segnava la serie fatta senza conferma**: introdotto il flusso a due fasi (Inizia → Segna completata) descritto sopra.

### Piano coach (EGO Wellness & Fitness, dal 05/11/2026, 7 settimane)
- Schede `coach-w1` (Gambe/Glutei/Tricipiti), `coach-w2` (Dorsali/Femorali), `coach-w3` (Spalle/Bicipiti), categoria "Ego", recupero 50-70", addominali 3×1 min a fine seduta. Il giorno di ogni workout NON è specificato (non collegati a WEEKLY_PLAN).
- `DIET_PLAN` + `openDiet()` / `#view-diet`: schermata "🥗 Piano alimentare" in home (sola lettura): norme, pasti, integrazione, pasto libero.
- `ILLUS` (inline SVG, chiave = nome esercizio): disegno stilizzato macchina/postura sopra le istruzioni (`#ex-illus`) per i 25 esercizi Ego. Ogni SVG ha due pose (`<g class="pa">` partenza, `<g class="pb">` arrivo) che si alternano con animazione CSS (`poseA/poseB`). Le zone muscolari che lavorano sono evidenziate in rosso (`#FF3B5C`) sul corpo, in entrambe le pose, e descritte sotto il disegno da `ILLUS_MUSCLES[nomeEsercizio]` (principali + secondari). Gli altri esercizi non hanno ancora disegni.
- **Sessione**: swipe orizzontale sulla schermata esercizio = avanti/indietro. Lo stato dell'allenamento in corso è salvato in `ac_active_session` (esercizio, serie, fine recupero) e ripreso all'avvio (`tryResumeSession`, max 6 h). Fine recupero: `alarm()` forte + voce "Recupero finito" (impostazione `voice`) + flash; se il recupero scade mentre l'app è in background (iOS sospende i timer) all'ingresso compare solo un avviso. iOS non permette allarmi in background senza server push.
- **Piano del giorno** (`#view-plan`, `planForDay(day)`, `COURSE_RULES`): `COURSE_RULES` dà a ogni corso un peso 0-1 per gruppo muscolare (legs, back, shoulders, biceps, triceps; es. Upper Body = back/biceps/triceps 0.5, spalle 0.2 con i carichi leggeri usati; GAG legs 0.8; Pump/TBW ~0.4-0.5). Sceglie il workout Ego con meno sovrapposizione pesata (serie × peso), penalizza quello fatto ieri/oggi (+50) e 2 giorni fa (+10) usando `ac_log`, preferisce quello fatto meno di recente, a parità rotazione per giorno. Riduce 1 serie per esercizio se il peso del gruppo è ≥0.4, 2 se ≥0.75; suggerisce cosa saltare (cardio se HIIT/Tabata/Circuit…, addominali se ABS/SixPack/GAG). Mostra il perché (`why`). Consiglio: Ego subito dopo i corsi, in continuità. Sono solo consigli: le schede non cambiano.
- **Bilancio settimanale** (`#view-balance`, `openBalance()`, `weeklyVolumes()`): serie/settimana per gruppo (legs, chest, back, shoulders, biceps, triceps) = serie Ego dei workout attivati (escluse cardio e addominali finali) + corsi selezionati in "La mia settimana" (peso `COURSE_RULES` × 10 serie equivalenti). Fasce `BAL_RANGE` (poco/ok/tanto) e consigli. Stima indicativa. Nota: nelle schede Ego non c'è lavoro diretto sul petto.
- Scheda extra petto: `pettorali-elastici` (categoria Petto) non è nel piano Ego; nel Bilancio si imposta quante volte a settimana la fai (`balExtra`, 0-3, ogni serie vale 0.5 per gli elastici) e il Piano del giorno mostra "➕ Extra petto" se il petto settimanale è sotto soglia.
- `SUBS` + `openSubs()` / `#view-subs`: schermata "🔄 Cibi sostitutivi" (alimenti equivalenti e grammi per categoria del piano alimentare; scambi indicativi ±10-15%, da confermare col coach).
- Misure corporee: solo l'app (campi in `#view-misure`), nessun valore nel codice: il repo è pubblico.

- **Audio in background (sperimentale, `settings.bg`, default on)**: mentre un cronometro è attivo `bgStart()` riproduce un WAV quasi silenzioso in loop (`kaEl`, elemento `<audio>`) per evitare la sospensione iOS; l'allarme di fine serie/recupero usa un secondo `<audio>` (`alEl`, beep generato in JS) invece del Web Audio (che il tasto silenzioso muta e che in background è sospeso); fallback `webAlarm()`. `bgStop()` ritarda di 3,5 s. NON verificato su iPhone reale: se non funziona, il limite resta quello di iOS (nessun allarme in background senza push server).
- **Esercizi a tempo (`dur` in secondi, es. Addominali `dur:60`)**: "Inizia Serie N" avvia il cronometro di esecuzione (overlay `#overlay-rest` con `restState.kind='work'`, pulsanti "Fine serie" / "Annulla serie"); allo scadere suona `alarm()`, la serie si segna fatta (`completeSet()`) e parte in automatico il cronometro di recupero. Ripresa sessione salva `restKind`.

## Da fare / in sospeso
- Collegare Workout 1/2/3 ai giorni della settimana (da chiedere all'utente); eventuale check ogni 2 settimane.
- **Immagini illustrative per esercizio** (richiesta dall'utente, non ancora implementata): l'utente vorrebbe un'immagine/disegno che mostri l'esecuzione di ogni esercizio (come nelle schede PNG originali). In questa sessione non è stato possibile generare immagini fotorealistiche (nessun tool di image-gen disponibile) né ricevere le foto originali come file (arrivano solo incollate in chat, non allegate). Opzioni discusse con l'utente: (a) icone/pittogrammi generici per tipo di movimento creati da zero, (b) foto vere fornite dall'utente e collegate una per una, (c) entrambe. Nessuna scelta finale presa — riprendere da qui.
- Verificare con l'utente gli orari del palinsesto corsi marcati `uncertain:true`.
- Valutare se aggiungere un editor in-app per creare/modificare schede (finora rifiutato esplicitamente dall'utente: "solo caricamento", le schede le trascrive Claude da screenshot su richiesta).

## Note importanti
- L'utente lavora da Cowork (sessioni "attività su questo computer") ma queste sono in dismissione dal 6 ottobre 2026 per nuove sessioni — per nuovo lavoro su questo Mac userà Claude Code. Questo file serve come contesto di continuità tra i due strumenti.
- Repository pubblico su GitHub Free: per usare GitHub Pages il repo deve restare **pubblico** (nessun piano gratuito supporta Pages su repo privati). Il codice è visibile, i dati restano solo sul dispositivo.
- Nome del progetto cambiato più volte durante lo sviluppo (AllenaCoach → Movenda → **Muvapp**, definitivo). Se in futuro cambia ancora, aggiornare: `<title>`, `apple-mobile-web-app-title`, `manifest.json` (name/short_name/start_url/scope/icons), `sw.js` (cache name), e questo file.
- **Hack Squat / Lat machine**: Hack Squat con testo breve + pagina completa centrata sulla sicurezza (maniglie di blocco, fermi bassi, slitta già pesante) e disegno rifatto. "Vertical (trazioni alla macchina)" è stato **rinominato** "Lat machine (alternativa alla Vertical)": FitActive Castenaso non ha la Technogym Vertical, ma la torre Matrix a cavi con lat machine. `loadExNotes()` migra al volo le vecchie note `…|Vertical (trazioni alla macchina)` al nuovo nome (le note già salvate non si perdono, anche dopo un import backup). SW `muvapp-v51`.
- **Triceps e Scott (dicembre 2026)**: "Triceps Machine" è stato rinominato **"Triceps al cavo (alto, un braccio)"** (di spalle alla torre Matrix, pulley alta con corda singola, gomito fermo vicino al fianco, un braccio alla volta); `loadExNotes()` migra le vecchie note con la mappa `REN` (aggiungere qui eventuali altri rinomini). "Curl alla panca Scott": la panca Matrix della palestra non ha sedile, si fa **in piedi** dal lato del cuscino dritto; testo, disegno e sezione "Carico" (parti con il bilanciere EZ scarico) rifatti.
- **Foto vere con omino (in preparazione)**: le foto delle macchine stanno in `Muvapp/Foto` (HEIC, cartella in `.gitignore`: repo pubblico, niente persone riconoscibili). Idea: ritagliare e comprimere in WebP (~20 KB, ~700 px), metterle in `img/` (aggiungere a `ASSETS` di `sw.js`) e sovrapporre l'omino SVG con le due pose `pa`/`pb`. Prova fatta con la Pressa orizzontale (foto 7765, ritagliata); da rifare con foto laterali senza persone di: leg curl in piedi/sdraiata/seduta, hack squat, pulley basso, leg extension, lat machine/triangolo (stessa macchina, cambia l'attacco), tapis roulant. Foto già buone: pressa 45°, pressa orizzontale, panca Scott, torre cavi. Machine in foto 8246: probabile macchina per i polpacci in piedi (non hack squat).
