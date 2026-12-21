# Passi da iPhone a Nyx: comando rapido + automazioni

Un comando rapido legge da **Salute** i passi di oggi e li manda a Nyx sul PC.
Tre automazioni lo fanno partire da solo (13:00, 19:00, 23:30). Ogni invio **sostituisce** il totale del giorno,
quindi se uno salta (PC spento) quello dopo recupera.

## Prima di iniziare (una volta)

1. **La chiave.** La crea Nyx sul PC, nel file `D:\games\assistente\chiave_salute.txt`. Aprilo con Blocco note e tienilo
   aperto: la copi nel comando al passo 4. È solo tua: non metterla in chat e non darla a nessuno.
2. **Tailscale sempre attivo.** Sull'iPhone apri l'app **Tailscale** → impostazioni → attiva **"VPN su richiesta"**
   (VPN On Demand). Senza Tailscale l'iPhone non raggiunge il PC.
3. **Permesso a Salute.** La prima volta che il comando parte, iPhone chiede se Comandi può leggere i **Passi**:
   rispondi **Consenti**.

## Il comando "Invia passi a Nyx" (circa 5 minuti)

Apri l'app **Comandi** → tab **Comandi** → **+** in alto a destra → in alto tocca il nome e scrivi **Invia passi a Nyx**.
Aggiungi queste azioni in ordine (usa la barra "Cerca azioni" in basso):

**1. Trova campioni di Salute**
- tocca "Tipo" → **Passi**
- tocca "Aggiungi filtro" → **Data di inizio** · **è oggi**
- **Raggruppa per:** Giorno

**2. Ottieni dettagli dei campioni di Salute**
- dettaglio: **Valore**

**3. Calcola statistiche**
- **Somma** dei Dettagli dei campioni di Salute

**4. Data corrente**, poi **Formatta data**
- Formato data: **Personalizzato** → scrivi `yyyy-MM-dd`
- Formato ora: **Nessuno**

**5. Ottieni contenuti dell'URL**
- URL: `https://pc-sofia.tail2759ef.ts.net/api/salute`
- tocca la freccia **>** per aprire le opzioni:
  - **Metodo:** POST
  - **Intestazioni** → Aggiungi nuova intestazione:
    chiave `X-Nyx-Chiave` · valore: **incolla la chiave** da `chiave_salute.txt`
  - **Corpo della richiesta:** JSON → aggiungi 3 campi:
    | Chiave | Tipo | Valore |
    |---|---|---|
    | `data` | Testo | variabile **Data formattata** |
    | `passi` | Numero | variabile **Statistiche** |
    | `fonte` | Testo | `iphone` |

Tocca **Fine**, poi prova il comando toccandolo una volta: su Nyx il riquadro **Passi** deve mostrare il numero di oggi.

## Le 3 automazioni

Comandi → tab **Automazione** → **+** → **Ora del giorno**:
- ora **13:00**, **Ogni giorno**
- scegli **Esegui immediatamente** e **spegni "Notifica all'esecuzione"**
- Avanti → scegli **Invia passi a Nyx**

Ripeti uguale per le **19:00** e le **23:30** (il PC va in sospensione a mezzanotte).

## Se non funziona

| Cosa vedi | Cosa fare |
|---|---|
| Errore di connessione / timeout | PC spento o Tailscale spento sull'iPhone. Il prossimo invio recupera |
| Errore 401 o 403 | Chiave sbagliata: ricopiala da `chiave_salute.txt` nell'intestazione |
| Passi = 0 | Controlla in Impostazioni → Salute → Accesso ai dati → Comandi che "Passi" sia attivo |
