# AdBlocker Audio
## Sistema automatico di silenziamento pubblicitario per impianti HiFi

---

## 1. Introduzione e concetto

AdBlocker Audio è un sistema software/hardware che rileva automaticamente la trasmissione di contenuti pubblicitari su un impianto HiFi e interviene sul volume della sorgente, silenziandola per tutta la durata del blocco pubblicitario e ripristinando il volume al termine.

Il sistema nasce da un'osservazione semplice: la pubblicità radiofonica e televisiva ha caratteristiche acustiche statisticamente distinte dal contenuto normale — loudness più elevato, parlato compresso e veloce, jingle con firma spettrale ripetitiva, ritmo di montaggio molto diverso da musica, film o telegiornale. Un essere umano riconosce la pubblicità anche ascoltando da un'altra stanza, senza vedere lo schermo. Il classificatore fa lo stesso.

Il principio architetturale fondamentale è il **disaccoppiamento totale** tra i componenti: il modulo di rilevamento non sa nulla dell'hardware, il modulo di attuazione non sa nulla di come viene presa la decisione. I due comunicano esclusivamente tramite eventi semantici astratti (`ADV_ON` / `ADV_OFF`), il che rende il sistema modulare, estendibile e indipendente dalla specifica configurazione hardware.

---

## 2. Architettura generale

Il sistema si articola in due entità logiche indipendenti.

**Entità 1 — Classifier**

Riceve in ingresso il segnale audio, lo analizza in tempo reale, applica logica di filtraggio per evitare falsi positivi e produce eventi semantici quando raggiunge sufficiente confidenza che un blocco pubblicitario sia iniziato o terminato.

**Entità 2 — Actuator**

Riceve gli eventi `ADV_ON` e `ADV_OFF` e li traduce in azioni concrete verso i dispositivi configurati. Non conosce né gli importa come sia stata presa la decisione.

```
[Sorgente audio] ──── [Classifier] ──── ADV_ON / ADV_OFF ──── [Actuator]
                                                                    │
                                                          ┌─────────┼─────────┐
                                                          ▼         ▼         ▼
                                                       Yamaha      HA      Notifica
```

Il contratto tra le due entità è minimo e stabile: due eventi, una direzione. Questo consente di modificare indipendentemente la logica di rilevamento o la logica di attuazione senza toccare l'altro modulo.

---

## 3. Sorgente audio per il Classifier

### 3.1 Principio di acquisizione

Il Classifier acquisisce il segnale audio **direttamente dalla sorgente**, in modo indipendente dal volume degli altoparlanti. Questo è un requisito architetturale fondamentale: se il Classifier ascoltasse dagli altoparlanti, una volta silenziato il volume non potrebbe più rilevare la fine della pubblicità.

La soluzione adottata è un **cavo passivo** che preleva il segnale dall'uscita cuffie dell'amplificatore e lo porta all'ingresso microfono di un telefono Android dedicato.

### 3.2 Perché l'uscita cuffie

L'uscita cuffie opera a livello di segnale di linea/cuffie — tensioni basse, correnti trascurabili, nessun problema di potenza. È completamente indipendente dal volume degli altoparlanti su molti modelli. È presente su quasi tutti gli amplificatori HiFi. Sul Yamaha R-N2000A è una presa da 6.35mm sul pannello frontale.

### 3.3 Il problema dei livelli

L'uscita cuffie del Yamaha R-N2000A è specifica a 25mW su 32Ω, il che corrisponde a circa **0.9V RMS** a volume massimo, con picchi attorno a 1.2-1.5V. L'ingresso microfono di un telefono Android è sensibile a segnali nell'ordine di **1-10mV RMS** e va in sovraccarico già attorno a 100mV.

È quindi necessario un partitore resistivo che attenui il segnale di circa 20-40 volte prima di portarlo all'ingresso del telefono.

---

## 4. Interfaccia hardware — il cavo adattatore

### 4.1 Schema elettrico

```
YAMAHA (TRS 3.5mm o 6.35mm)
                                        TELEFONO (TRRS 3.5mm CTIA)
Tip   (L) ──── R1a 47kΩ ────┬──────── Sleeve (Mic in)
Ring  (R) ──── R1b 47kΩ ────┤
                             C  100nF
                             │
                            R2  1kΩ
                             │
Sleeve (GND) ───────────────GND ────── Ring2 (GND)

                                        Tip   (L out) ── non connesso
                                        Ring1 (R out) ── non connesso
```

### 4.2 Componenti

| Componente | Valore | Funzione |
|---|---|---|
| R1a, R1b | 47 kΩ | Resistenze serie su canale L e R, formano il partitore e sommano i due canali |
| R2 | 1 kΩ | Resistenza verso GND, definisce l'attenuazione |
| C | 100 nF | Condensatore di disaccoppiamento DC, blocca eventuali componenti continue |

### 4.3 Attenuazione risultante

```
Attenuazione = R2 / (R1 + R2) = 1000 / 48000 ≈ 0.021 → circa −34 dB
```

A volume normale di ascolto (tipicamente 100-300mV RMS sull'uscita cuffie) il segnale all'ingresso mic sarà nell'ordine di 2-6mV RMS — range ideale per l'ingresso microfono del telefono.

### 4.4 Note costruttive

Il connettore lato telefono deve essere **TRRS standard CTIA** (il più diffuso su Android): Tip = Left out, Ring1 = Right out, Ring2 = GND, Sleeve = Mic in. I poli Tip e Ring1 restano non connessi.

I componenti passivi possono essere alloggiati direttamente nel corpo del connettore TRRS o in una piccola scatolina inline sul cavo.

Tenere il volume Yamaha entro il 60% durante l'utilizzo — non per problemi di sicurezza del circuito, ma per mantenere la qualità del segnale analizzato entro il range ottimale dell'ingresso mic.

---

## 5. Il dispositivo target — Yamaha R-N2000A

### 5.1 Perché è il target ideale

Il Yamaha R-N2000A espone le **Yamaha Extended Control API (YXC)** sulla rete locale — un'interfaccia HTTP REST completa, documentata e pubblica, sulla porta 80. Tutte le funzioni disponibili nell'app MusicCast ufficiale sono accessibili tramite semplici chiamate GET/POST HTTP, senza autenticazione, senza SDK, senza dipendenze esterne.

### 5.2 Le chiamate rilevanti

```
# Mute on
GET http://[ip]/YamahaExtendedControl/v1/main/setMute?enable=true

# Mute off  
GET http://[ip]/YamahaExtendedControl/v1/main/setMute?enable=false

# Imposta volume diretto
GET http://[ip]/YamahaExtendedControl/v1/main/setVolume?volume=0

# Leggi stato corrente (include volume attuale)
GET http://[ip]/YamahaExtendedControl/v1/main/getStatus
```

### 5.3 Flusso di attuazione

Prima di ogni `ADV_ON` il sistema esegue `getStatus`, salva il volume corrente, poi esegue `setMute true` o `setVolume 0`. Al ricevimento di `ADV_OFF` ripristina il volume salvato. Questo garantisce che il volume venga sempre riportato esattamente al livello precedente, indipendentemente da eventuali variazioni manuali intercorse.

---

## 6. Applicazione Android — macro blocchi funzionali

L'app gira su un telefono Android dedicato, fisso e sempre in carica. Non è un'app consumer — è un **appliance software** con microfono, CPU, connettività WiFi e accesso alle API di rete.

### 6.1 Foreground Service

Su Android il meccanismo corretto per garantire l'esecuzione continua in background è il **Foreground Service** con notifica persistente. Non è un workaround — è il pattern ufficiale Android per applicazioni che devono rimanere attive (navigazione, riproduzione musicale, fitness tracking). La notifica persistente mostra lo stato corrente del sistema ed è obbligatoria per policy Android. Su dispositivi con aggressive politiche di battery optimization (Xiaomi, Samsung) è necessario disabilitare manualmente l'ottimizzazione batteria per questa app — su un telefono dedicato sempre in carica non è un problema rilevante.

### 6.2 Audio Capture

Apre `AudioRecord` sulla sorgente microfono esterno (quando il cavo è collegato, Android instrada automaticamente l'ingresso jack come sorgente microfono). Campiona a **16kHz mono** — risoluzione sufficiente per il rilevamento pubblicitario, con impatto CPU minimo. Produce buffer circolari da circa 100ms verso il Feature Extractor.

### 6.3 Feature Extractor

Su ogni buffer audio calcola il vettore di caratteristiche numeriche che descrive il segnale:

- **RMS / LUFS** — loudness istantaneo e integrato
- **Spettro FFT** — distribuzione dell'energia nelle bande di frequenza
- **Zero Crossing Rate (ZCR)** — indicatore di contenuto percussivo e voiced/unvoiced
- **MFCC** — Mel-Frequency Cepstral Coefficients, rappresentazione compatta del timbro

Output: un vettore numerico ogni 100ms, pronto per il Classificatore.

### 6.4 Classificatore

Riceve il vettore di feature e produce uno **score di confidenza** compreso tra 0 e 1 che rappresenta la probabilità che il frame corrente sia pubblicità. Può essere implementato a due livelli di complessità:

- **Soglie euristiche** — regole su loudness e spettro, parametrizzabili, funzionano subito senza training
- **Modello TFLite** — rete neurale leggera addestrata offline su campioni etichettati, più robusto su casi limite

I due approcci sono intercambiabili a parità di interfaccia. Si parte con le soglie euristiche e si affina con ML se necessario.

### 6.5 Anti-Jitter

Il blocco più critico del sistema. Riceve lo score raw dal Classificatore e decide quando emettere effettivamente un evento verso il dispatcher. Implementa quattro meccanismi:

- **Debounce temporale** — emette `ADV_ON` solo se lo score supera la soglia per almeno N secondi consecutivi
- **Hysteresis** — la soglia per tornare a `ADV_OFF` è più bassa di quella per entrare in `ADV_ON`, evitando oscillazioni
- **Confidence window** — media mobile dello score su una finestra temporale, smussa variazioni impulsive
- **Lockout** — periodo minimo tra due eventi consecutivi dello stesso tipo, evita switching rapidi

Tutti i parametri sono configurabili dall'utente. Un cambio di scena sonora improvviso (fine brano, jingle di stacco) non genera un evento se non persiste con i pattern caratteristici della pubblicità.

### 6.6 Action Dispatcher

Riceve esclusivamente `ADV_ON` e `ADV_OFF`. Non conosce il Classificatore. Esegue in parallelo le azioni abilitate verso i target configurati:

- **Yamaha YXC** — chiamate HTTP dirette all'amplificatore
- **Home Assistant** — publish MQTT su topic configurato, o chiamata REST webhook
- **Notifica locale** — push notification sul telefono con timestamp e durata stimata
- **Log** — scrittura su file locale per statistiche e debug

### 6.7 State Manager

Mantiene lo stato persistente della sessione corrente:

- Volume precedente da ripristinare al termine della pubblicità
- Stato corrente del sistema (NORMAL / ADV)
- Timestamp dell'ultimo evento
- Statistiche sessione — numero blocchi rilevati, minuti totali silenziati

### 6.8 Diagramma dei blocchi

```
┌─────────────────────────────────────────────────────────┐
│                    FOREGROUND SERVICE                    │
│                                                         │
│  ┌─────────────┐   ┌──────────────┐   ┌─────────────┐  │
│  │   AUDIO     │   │   FEATURE    │   │ CLASSIFI-   │  │
│  │   CAPTURE   │──▶│   EXTRACTOR  │──▶│ CATORE      │  │
│  │             │   │              │   │             │  │
│  │ AudioRecord │   │ RMS / LUFS   │   │ Soglie      │  │
│  │ jack 16kHz  │   │ FFT spettro  │   │ adattive    │  │
│  │ buffer 100ms│   │ ZCR          │   │ TFLite lite │  │
│  └─────────────┘   │ MFCC         │   └──────┬──────┘  │
│                    └──────────────┘          │         │
│                                              ▼         │
│                                    ┌─────────────────┐ │
│                                    │   ANTI-JITTER   │ │
│                                    │                 │ │
│                                    │ Debounce        │ │
│                                    │ Hysteresis      │ │
│                                    │ Confidence win  │ │
│                                    │ Lockout         │ │
│                                    └────────┬────────┘ │
└─────────────────────────────────────────────┼──────────┘
                                              │
                                    ADV_ON / ADV_OFF
                                              │
                      ┌───────────────────────┼──────────────────┐
                      ▼                       ▼                  ▼
             ┌──────────────┐      ┌────────────────┐   ┌──────────────┐
             │    YAMAHA    │      │ HOME ASSISTANT │   │NOTIFICATION  │
             │    ACTION    │      │    ACTION      │   │   ACTION     │
             │              │      │                │   │              │
             │ HTTP GET     │      │ MQTT publish   │   │ Push locale  │
             │ setMute      │      │ REST webhook   │   │ Log eventi   │
             │ setVolume    │      │ entity update  │   │ Statistiche  │
             │ getStatus    │      │                │   │              │
             └──────┬───────┘      └───────┬────────┘   └──────────────┘
                    │                      │
                    └──────────┬───────────┘
                               │
                   ┌───────────▼───────────┐
                   │     STATE MANAGER     │
                   │                       │
                   │ volume_precedente     │
                   │ stato_corrente        │
                   │ ultimo_evento         │
                   │ statistiche sessione  │
                   └───────────────────────┘
```

---

## 7. Integrazione con Home Assistant

Pubblicando gli eventi `ADV_ON` / `ADV_OFF` verso Home Assistant via MQTT o webhook, la rilevazione della pubblicità diventa un **evento semantico dell'ecosistema domotico**. Questo apre scenari che vanno oltre il semplice mute:

- Abbassare le luci del salotto durante la pubblicità
- Avviare una playlist di attesa su un secondo dispositivo
- Loggare su dashboard il tempo totale di pubblicità per emittente
- Inibire il rilevamento in base a condizioni della casa (ospiti presenti, orario notturno)
- Ricevere comandi dall'esterno per modificare sensibilità o modalità operativa

La direzione è bidirezionale: Home Assistant può anche **comandare l'app**, modificando soglie, attivando modalità silenziosa (solo notifica, niente mute), o disabilitando il servizio in determinate condizioni.

---

## 8. UI dell'applicazione

L'interfaccia utente è intenzionalmente minimale — il telefono è un appliance, non uno strumento di uso quotidiano.

- **Toggle principale** — avvia/ferma il Foreground Service
- **Indicatore di stato** — NORMALE / PUBBLICITÀ con indicazione visiva prominente
- **Configurazione target** — IP Yamaha, broker MQTT, URL webhook HA
- **Parametri Anti-Jitter** — soglie, debounce, hysteresis, lockout
- **Statistiche sessione** — eventi rilevati, minuti silenziati, uptime
- **Modalità debug** — visualizzazione in tempo reale delle feature audio e dello score del classificatore

---

## 9. Flusso operativo completo

```
1. Telefono collegato via cavo all'uscita cuffie Yamaha
2. App avviata → Foreground Service attivo → notifica persistente
3. Audio Capture legge segnale dal jack in continuo
4. Feature Extractor calcola vettore ogni 100ms
5. Classificatore produce score 0-1
6. Anti-Jitter accumula confidenza

   [pubblicità inizia]

7. Score supera soglia per N secondi → Anti-Jitter emette ADV_ON
8. State Manager salva volume corrente via getStatus
9. Action Dispatcher chiama setMute true su Yamaha
10. Action Dispatcher pubblica ADV_ON su MQTT → Home Assistant reagisce
11. Notifica push sul telefono

   [pubblicità finisce]

12. Score scende sotto soglia hysteresis per M secondi → ADV_OFF
13. Action Dispatcher chiama setMute false su Yamaha
14. State Manager ripristina volume precedente via setVolume
15. Notifica push con durata del blocco pubblicitario
```

---

## 10. Considerazioni finali

Il sistema non richiede modifiche all'impianto HiFi esistente, non inserisce elementi nel percorso del segnale audio, non dipende da connessioni a internet, non richiede abbonamenti a servizi esterni. Funziona interamente sulla rete locale.

La complessità è concentrata nel solo Classificatore e nel modulo Anti-Jitter — tutto il resto è infrastruttura standard. Il punto di forza dell'architettura è che ogni componente può essere migliorato, sostituito o esteso indipendentemente dagli altri, mantenendo stabile il contratto sugli eventi `ADV_ON` / `ADV_OFF`.

---

*Documento generato nel contesto di una sessione di progettazione architetturale — marzo 2026*
