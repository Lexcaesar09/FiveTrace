<div align="center">

### 👇 SCROLL DOWN FOR ENGLISH 👇

# FiveTrace

### Trova le backdoor nelle risorse FiveM prima di caricarle sul server.

Static security analysis for FiveM resources.

[Italiano](#italiano) · [English](#english)

</div>

---

## Italiano

### Cos'è FiveTrace

FiveTrace è uno strumento di sicurezza creato per trovare backdoor, codice
malevolo e comportamenti nascosti nelle risorse FiveM.

Una risorsa può sembrare un normale lavoro, garage, inventario, sistema di
chat, mappa o interfaccia. Al suo interno, però, possono essere state aggiunte
poche righe capaci di scaricare altro codice, rubare dati, aprire un accesso
remoto o infettare altre risorse del server, causando i soliti sintomi: Interruzioni del gameplay, teletrasporto dei player, jumpscare, musica o animazioni che partono, etc etc.

FiveTrace controlla l'intera cartella prima dell'installazione e trasforma il
risultato in un report semplice da leggere, oltre che fornire una copia ripulita delle risorse caricate.

### Cosa cerca

FiveTrace controlla se una risorsa fa qualcosa che non dovrebbe fare. Cerca:

- backdoor;
- accessi nascosti al server;
- furto di dati e informazioni;
- modifiche non autorizzate;
- file pericolosi camuffati da contenuti innocui;
- problemi che potrebbero essere sfruttati dai giocatori.

Non serve conoscere il codice: FiveTrace indica direttamente quale file
richiede attenzione, spiega il rischio con parole semplici e suggerisce cosa
fare, oltre che restituire una copia pulita di tutte le risorse.

### Come funziona

1. L'utente carica la cartella della risorsa in formato ZIP.
2. FiveTrace identifica tutti i file presenti.
3. FiveTrace analizza a fondo ogni singolo file.
5. FiveTrace individua e cataloga tutte le backdoor individuate
6. FiveTrace termina, ti restituisce lo zip delle risorse pulite e un report dell'accaduto.
L'analisi è completamente statica: FiveTrace non avvia FXServer, non apre la
risorsa e non esegue Lua, JavaScript, programmi o payload trovati nei file. La
logica di rilevamento lavora sul server e non viene esposta nel browser.

### Panel e famiglie monitorate

FiveTrace studia comportamenti, tecniche e indicatori pubblicamente associati
a panel e campagne che hanno interessato l'ecosistema FiveM, inclusi:

- **Cipher Panel**
- **BLUM Panel**
- **Warden Panel**
- **GFX Panel**
- **FiveHub Panel campaign**
- **Dark Utilities**
- **KVacDoor**
- **KMarket-Sniper**
- **VaczDoor**
- **Kercher Panel**
- **Zalgo-Dev**
- **Sterom Panel**
- **Pulse Panel**,

### Il report

Per ogni elemento rilevato, FiveTrace mostra:

- file interessato;
- comportamento osservato;
- motivo della segnalazione;
- affidabilità della prova;
- possibile famiglia collegata, quando supportata;
- intervento consigliato.
- fornisce copia pulita in automatico di tutte le risorse


Per maggiori informazioni e liberare il proprio server da backdoor, entra nel Discord e apri un ticket di consulenza:

https://discord.gg/zsz8ASRE9T
---

## English

### What is FiveTrace?

FiveTrace is a security tool designed to find backdoors, malicious code, and
hidden behavior in FiveM resources.

A resource may look like an ordinary job, garage, inventory, chat system, map,
or interface. However, just a few added lines can download more code, steal
data, open remote access, or infect other server resources, causing familiar
symptoms such as gameplay interruptions, players being teleported, jumpscares,
or music and animations starting unexpectedly.

FiveTrace checks the entire folder before installation, turns the results into
an easy-to-read report, and provides a cleaned copy of the uploaded resources.

### What does it look for?

FiveTrace checks whether a resource does something it should not do. It looks
for:

- backdoors;
- hidden access to the server;
- data and information theft;
- unauthorized changes;
- dangerous files disguised as harmless content;
- weaknesses that players could exploit.

No coding knowledge is required. FiveTrace identifies the file that needs
attention, explains the risk in plain language, recommends what to do, and
returns a clean copy of all resources.

### How does it work?

1. The user uploads the resource folder as a ZIP archive.
2. FiveTrace identifies every file it contains.
3. FiveTrace thoroughly analyzes each individual file.
4. FiveTrace finds and catalogs every detected backdoor.
5. FiveTrace returns a ZIP containing the cleaned resources and a report explaining what happened.

The analysis is entirely static. FiveTrace does not start FXServer, open the
resource, or execute Lua, JavaScript, programs, or payloads found in the files.
Detection logic runs on the server and is not exposed in the browser.

### Monitored panels and families

FiveTrace studies behavior, techniques, and public indicators associated with
panels and campaigns that have affected the FiveM ecosystem, including:

- **Cipher Panel**
- **BLUM Panel**
- **Warden Panel**
- **GFX Panel**
- **FiveHub Panel campaign**
- **Dark Utilities**
- **KVacDoor**
- **KMarket-Sniper**
- **VaczDoor**
- **Kercher Panel**
- **Zalgo-Dev**
- **Sterom Panel**
- **Pulse Panel**

### The report

For every detected element, FiveTrace shows:

- affected file;
- observed behavior;
- reason for the finding;
- evidence confidence;
- possible related family, when supported;
- recommended action;
- an automatically cleaned copy of all resources.

For more information or help removing backdoors from your server, join the
Discord server and open a consultation ticket:

https://discord.gg/zsz8ASRE9T
