# Piano generale: checklist dei progetti

Ultimo aggiornamento: 19 dicembre 2026

Legenda: `[x]` fatto · `[ ]` da fare · `[?]` mi serve un'informazione da te

L'ordine non è di priorità. Le priorità si decidono dopo, quando ogni punto ha "dove siamo" e "dove arrivare".

---

## 0. Calendario (la base di tutto)

**Dove siamo:** Google Calendar è collegato (calendari: personale, Lavoro, Famiglia, Festività).
I calendari personale, Lavoro e Famiglia sono **vuoti** da qui a metà gennaio.

**Dove arrivare:** ogni settimana nel calendario ci sono turni, lezioni, esami, palestra, inglese,
bot e Aurora, con gli spazi liberi già assegnati.

- [x] Collegamento Google Calendar verificato
- [?] Schema dei turni di lavoro (es. 6-14, 14-22, riposi: fissi o a rotazione?)
- [?] Orario delle lezioni e date degli esami
- [x] Palestra: 3 allenamenti da 1h30 a settimana, mai il mercoledì, da coordinare con Sofia (scheda in `assistente/palestra.md`)
- [x] Sofia: mai mercoledì, mai lun-ven 6:00-14:30, niente notte. Programmazione automatica affidata a Nyx (19/12)
- [x] Impegni di famiglia: li inserite tu o Grace a mano; l'assistente segnala "creato da Grace"
- [ ] Inserire gli eventi ricorrenti nel calendario
- [ ] Inserire le scadenze (esami, project work, inglese entro aprile)

---

## 1. Università

**Dove siamo:** c'è una chat sul PC ("Animazione partita doppia", progetto "assistente" con Nyx)
che fa pensare a un esame di ragioneria o economia aziendale. Mi mancano i dettagli.

**Dove arrivare:** ogni esame ha data, materiale e un piano di studio inserito nel calendario.

- [?] Corso di laurea e anno
- [?] Esami da preparare, con le date
- [?] Project work: tema, scadenza, a che punto è
- [?] Lezioni da recuperare o finite (per materia)
- [ ] Piano di studio per esame, a blocchi nel calendario

---

## 2. Bot di trading

**Dove siamo** (dalle chat sul PC):
- bot su MT5 con strategia breakout/Fibonacci, cartella `D:\games\trading-agent`;
- challenge vera in uso: **Fintokei** (FundedNext era solo una demo, 19/12); rischio 0,25% per operazione;
  **niente VPS: Fintokei non li accetta (21/12)**. Il bot gira solo sul PC di casa, quindi il PC deve restare acceso
  (in sospensione dalle 00:00 alle 07:00 il bot è fermo);
- ultimi interventi: messaggio "TP1 debole" e tunnel Cloudflare per la dashboard;
- in sospeso: cambiare la password della dashboard nel file `.env`, riga 121.

**Dove arrivare:** bot stabile con regole chiare, risultati misurati e un tempo fisso
a settimana per controllarlo, invece di interventi a ogni ora.

- [x] Bot funzionante su conto di prova; al momento gira da solo, si valuta strada facendo
- [ ] Cambiare la password della dashboard (in sospeso dalla chat del bot)
- [?] Obiettivo: superare la challenge? Con quali regole (drawdown massimo, target)?
- [ ] Registro settimanale dei risultati (operazioni, profitto, drawdown)
- [ ] Fascia fissa a settimana per la revisione del bot

---

## 3. Inglese (placement test entro marzo)

**Dove siamo:** partenza da zero. C'è un'app di inglese costruita da te (`D:\games\app inglese`, online
su Cloudflare con accesso via email) che va dall'A0 al B1, con test e simulazioni da 90 punti.
La chat si era fermata alla proposta di salvare i progressi online (database D1 e pagina /admin).

**Dove arrivare:** livello B1 e placement test superato **entro marzo** (lettura, scrittura,
comprensione scritta e orale).

- [x] Obiettivo: B1, placement test entro marzo
- [?] Di quale università o ente è il placement test? (serve per verificare formato e punteggio minimo)
- [ ] Scegliere un solo metodo (l'app della chat sul PC oppure un'app pronta) e smettere di cercare
- [ ] 25 minuti al giorno nel calendario, all'orario più costante della giornata
- [ ] Test di livello ogni 4 settimane

---

## 4. Dashboard (da vendere)

**Dove siamo:**
- su questo repo: dashboard di mercato con widget TradingView (`index.html`);
- sul PC: "Sniper Dashboard", collegata al bot.

**Dove arrivare:** un prodotto chiaro, con un cliente tipo, un prezzo e una pagina di vendita.

- [x] Stile scelto dal reel: `design/stile-dashboard.md` (vetro, bagliori, interattiva, 5 palette)
- [x] Dashboard dei mercati (`index.html`) eliminata su richiesta (20/12): non serve
- [ ] Sniper Dashboard nel nuovo stile (affidata alla sua chat sul PC, 19/12: parte quando riaccendi il PC)
- [ ] Sniper Dashboard e Nyx si scambiano: con Nyx chiusa funziona, quindi probabile stesso indirizzo. Spostare Nyx (26/12)
- [ ] Sniper Dashboard: pagina Budget mensile, con i dati 2026 conservati e confrontabili col 2027 (26/12)
- [ ] Dashboard dell'assistente e app di Grace nel nuovo stile (affidate a Nyx, 19/12)
- [?] A chi venderla (trader principianti, prop trader, community)?
- [ ] Definire cosa fa in una frase
- [ ] Verificare che i widget TradingView si possano usare in un prodotto a pagamento (condizioni d'uso)
- [ ] Pagina di vendita e prezzo

---

## 5. Fintokei: affiliazione e Aurora

**Dove siamo:**
- Aurora nasce per portare iscritti a Fintokei tramite affiliazione;
- **TikTok @auroraAifx collegato a vidIQ** (19/12), può pubblicare;
- **Instagram @antofxai = canale dell'affiliazione**: video di spiegazione di finanza con Aurora, più foto e video di lei per attirare attenzione;
- Higgsfield: piano gratuito, 10 crediti + 3 generazioni "cameo" gratuite;
- video pronto sul PC: `aurora_stivale_business_v2.mp4`, didascalia ancora da scrivere;
- Higgsfield: va completato il login dal PC (Impostazioni → Connettori);


**Dove arrivare:** un canale con una nicchia chiara che porta clic al link di affiliazione,
con i risultati misurati.

- [?] Programma di affiliazione Fintokei già attivo? Link e commissioni?
- [x] Instagram dell'affiliazione: @antofxai
- [x] TikTok di Aurora collegato a vidIQ
- [ ] Completare il login Higgsfield dal PC
- [ ] Didascalia per il video pronto, poi pubblicazione
- [x] Pulizia PC: circa 815 MB di video già pubblicati spostati nel Cestino (19/12). **Da fare tu: svuotare il Cestino.** Tenuti: reel stivale non pubblicato, immagini di riferimento di Aurora, script
- [ ] Produzione video affidata alla chat Fintokei (ha Gemini): genera lei, tu scarichi e controlli prima di pubblicare (19/12)
- [x] Analisi trend con vidIQ (20 crediti, 19/12) e piano di 90 giorni: `aurora/piano-90-giorni.md`
- [x] La challenge raccontata da Aurora è quella vera su Fintokei (19/12)
- [x] TikTok @auroraAifx: solo lifestyle e Aurora (19/12)
- [x] **Per ora nessun nome di prop firm, né su TikTok né su Instagram**: non siamo ancora affiliati. Prima i follower, poi l'affiliazione (19/12)
- [ ] Video A (diario della challenge): fermo finché il conto non recupera; gli screenshot li dai tu quando decidi
- [ ] Regole: etichetta "contenuto generato con AI" e indicazione chiara dei contenuti sponsorizzati
      o in affiliazione (#adv), più l'avvertenza sui rischi del trading
- [ ] Calendario dei contenuti: 3–4 video a settimana prodotti in un unico blocco

---

## 6. Assistente perfetto

**Dove siamo:**
- sul PC esiste un progetto "assistente" (`D:\games\assistente`, Nyx);
- questa chat può già leggere il calendario, le altre chat e i profili social collegati.

**Dove arrivare:** ogni mattina un piano della giornata basato sul calendario.
Esempio: "Lunedì turno 6-14 → 15:30 palestra, 17:00 inglese 25 min, 17:30 studio 1 ora, 21:00 controllo bot 15 min".

- [x] Inventario degli strumenti collegati (calendario, social, altre chat)
- [ ] Calendario completo (punto 0): senza quello l'assistente non può suggerire niente di sensato
- [ ] Regole di pianificazione (es. niente studio pesante dopo il turno di notte, un giorno libero a settimana)
- [ ] Attività programmata: piano del giorno ogni mattina e riepilogo della settimana ogni domenica
- [x] Foto degli orari: dal telefono (pulsante "📷 Orari") o copiate in `D:\games\assistente\orari`; Nyx le legge da sola e le mette in Outlook, senza doppioni (19/12)
- [x] Turni dal 20/12 al 3/1 in Outlook (9 turni, Filiale 77)
- [ ] Lezioni sincrone e tutoraggi nel calendario
- [ ] **Grace non vuole app (21/12).** I suoi eventi arrivano dal suo Google Calendar tramite l'"indirizzo segreto in
      formato iCal" (solo lettura): Nyx li copia nel nostro Outlook con la categoria "Grace", senza promemoria,
      e ne tiene conto quando pianifica palestra e studio. Il link segreto si salva solo sul PC e non si mostra mai.
- [ ] Avvisi solo per te, tramite Outlook (Google Calendar resta fuori), affidati a Nyx (19/12)
- [~] App per Grace "Casa": **sospesa il 21/12, Grace non la vuole.** Non si cancella senza chiedere; Tailscale sul suo telefono non serve più
- [x] Scheda palestra leggibile dall'assistente ("palestra giorno 1" → un esercizio alla volta)
