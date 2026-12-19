# Stile delle dashboard (regola per tutte, dal 19 dicembre 2026)

Riferimento: reel Instagram di @notanotheragency.ai, "Claude asked who I want to be in 2027".

## Cosa rende bello quel riferimento

- **Fondo scuro con luce colorata** che filtra da dietro, come una lampada sul vetro.
- **Riquadri in vetro smerigliato**: semitrasparenti, angoli molto arrotondati, bordo sottile chiaro, ombra morbida.
- **Un solo colore protagonista che brilla** (nel riferimento: verde neon) usato per ciò che è attivo, completato, importante.
- **Tanti riquadri piccoli e diversi** a mosaico: anello di progresso, barre, contatore, lista con spunte, mini-grafico.
- **Tutto si tocca**: tocchi il bicchiere e si riempie, spunti un'abitudine e si illumina, trascini un blocco nel calendario.
- **Numeri grandi e leggibili** (3/8, 4.5h, DEC 17) con etichette piccole in maiuscolo.
- **Elementi "speciali"**: mappa degli obiettivi con nodi luminosi collegati, grafico a ragnatela per le aree della vita, calendario settimanale con blocchi luminosi.

## Regole

1. **Interattive dove si può**: almeno una cosa per riquadro deve rispondere al tocco o al clic (spuntare, riempire, espandere, trascinare). Animazioni brevi (150–300 ms), mai invadenti.
2. **Non sempre uguali**: ogni dashboard ha la sua palette e il suo carattere. Il verde del riferimento è solo una delle opzioni.
3. **Calde, non fredde**: luce che sfuma (gradienti radiali), testi che salutano ("Buongiorno, oggi turno 6-14"), piccole celebrazioni quando completi qualcosa, emoji o icone dove aiutano.
4. **Mobile prima di tutto**: devono funzionare bene sul telefono (si usano lì), poi su tablet e PC.
5. **Leggibili**: contrasto sufficiente, testo mai sotto i 12 px, colore mai come unica informazione (rosso/verde dei trading accompagnati da + e −).
6. **Dati veri o dichiarati finti**: se un dato è di esempio, si vede.

## Palette disponibili (si sceglie una per dashboard)

| Nome | Fondo | Colore che brilla | Adatta a |
|---|---|---|---|
| Aurora boreale | #07130f → #0d2a20 | verde #4dff9a | vita personale, abitudini (il riferimento) |
| Tramonto | #1a0f14 → #2e1520 | corallo #ff7a59 + oro #ffc65c | famiglia, Grace, spesa |
| Mezzanotte | #0a0d1f → #141a3a | blu elettrico #5b8cff + viola #b07cff | studio, università, inglese |
| Ambra | #140f06 → #2a1d0a | oro #ffb547 | trading e bot (gain verde e loss rosso restano chiari) |
| Rosa neon | #150a14 → #2a0f26 | rosa #ff5fd2 + ciano #4de1ff | Aurora e social |

## Ingredienti tecnici (per chi le costruisce)

- `backdrop-filter: blur(20px)` + sfondo `rgba(255,255,255,0.06)` + bordo `1px solid rgba(255,255,255,0.12)`
- luce: `radial-gradient` grande e sfocato dietro la griglia, colore della palette al 25–40%
- bagliore sugli elementi attivi: `box-shadow: 0 0 24px <colore>66`
- griglia: CSS grid a mosaico, riquadri di misure diverse
- grafici: SVG semplici (anelli, barre, ragnatela) disegnati a mano o con una libreria leggera
- font: uno moderno e arrotondato per i numeri grandi (es. Inter, Geist, Space Grotesk)
- rispettare `prefers-reduced-motion`
