# 333 Bot Discord

<div align="center">

```
██████╗ ██████╗ ██████╗
╚════██╗╚════██╗╚════██╗
 █████╔╝ █████╔╝ █████╔╝
 ╚═══██╗ ╚═══██╗ ╚═══██╗
██████╔╝██████╔╝██████╔╝
╚═════╝ ╚═════╝ ╚═════╝
```

**Bot Discord modulare con slash command, log eventi e sistema plugin**

![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?style=flat-square&logo=node.js&logoColor=white)
![discord.js](https://img.shields.io/badge/discord.js-v14-5865F2?style=flat-square&logo=discord&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

*Gab333WT • Telegram [@trucidarle](https://t.me/trucidarle)*

</div>

---

## Struttura del progetto

```
333-bot-discord/
├── index.js                  # Entry point, avvio bot e banner
├── package.json
├── config/
│   ├── token.js              # TOKEN e CLIENT_ID Discord
│   └── config.js             # Prefix, Owner, Admin, Log channel
├── src/
│   ├── main.request.js       # Loader plugin + gestione eventi
│   ├── deploy-commands.js    # Registrazione slash command su Discord
│   └── logger.js             # Logger colorato + file giornaliero
├── plugins/
│   ├── info.js               # Informazioni bot
│   ├── serverinfo.js         # Informazioni server
│   ├── ban.js                # Ban utenti
│   └── mute.js               # Mute / Unmute utenti
└── logs/
    └── YYYY-MM-DD.log        # Log giornalieri (auto-generati)
```

---

## Prerequisiti

- [Node.js](https://nodejs.org/) v18 o superiore
- Un bot Discord creato su [Discord Developer Portal](https://discord.com/developers/applications)
- Privileged Intents abilitati: **Server Members Intent** e **Message Content Intent**

---

## Installazione

**1. Clona il repository**

```bash
git clone https://github.com/GabWT333/333-bot-discord
cd 333-bot-discord
```

**2. Installa le dipendenze**

```bash
npm install
```

**3. Configura il token**

Apri `config/token.js` e inserisci le tue credenziali:

```js
module.exports = {
    TOKEN: "il-tuo-token-qui",
    CLIENT_ID: "id-del-tuo-bot",
};
```

**4. Configura il bot**

Apri `config/config.js`:

```js
module.exports = {
    PREFIX: "!",                        // Prefisso per i comandi testuali
    OWNER_ID: "tuo-id-discord",         // ID dell'owner del bot
    ADMIN_IDS: ["id-admin-1", "id-2"],  // ID degli admin
    LOG_CHANNEL_ID: "id-canale-log",    // Canale dove inviare i log (opzionale)
};
```

**5. Avvia il bot**

```bash
npm start
```

All'avvio vedrai il banner **333 Bot Discord** e gli slash command verranno registrati automaticamente su Discord.

---

## Comandi disponibili

Ogni comando è disponibile sia come **prefix** (`!comando`) che come **slash** (`/comando`).

### Generali

| Comando | Prefix | Slash | Descrizione |
|---------|--------|-------|-------------|
| Info bot | `!info` | `/info` | Mostra latenza, uptime, server e versione |
| Info server | `!serverinfo` | `/serverinfo` | Dettagli sul server corrente |

### Moderazione

> Richiedono il ruolo Admin o Owner configurato in `config.js`

| Comando | Prefix | Slash | Descrizione |
|---------|--------|-------|-------------|
| Ban | `!ban @utente [ragione]` | `/ban` | Banna un utente dal server |
| Mute | `!mute @utente <durata> [ragione]` | `/mute` | Applica un timeout all'utente |
| Unmute | `!unmute @utente` | `/unmute` | Rimuove il timeout dall'utente |

**Formato durata mute:** `10s` · `5m` · `2h` · `1d` (massimo 28 giorni)

---

## Sistema di log

Il logger scrive sia in console (con colori ANSI) che su file giornaliero in `/logs/`.

| Tipo | Colore | Quando viene usato |
|------|--------|--------------------|
| `[INFO]` | 🟢 Verde | Avvio, eventi generali |
| `[WARN]` | 🟡 Giallo | Uscita membri, leave server |
| `[ERROR]` | 🔴 Rosso | Errori interni, eccezioni |
| `[MSG]` | 🟣 Magenta | Lettura messaggi |
| `[CMD]` | ⚪ Bianco | Comandi prefix eseguiti |
| `[SLASH]` | 🔵 Blu | Slash command eseguiti |

Se `LOG_CHANNEL_ID` è configurato, il bot invia embed nel canale Discord per: messaggi, join/leave server, join/leave membri.

---

## Sistema plugin

Ogni plugin è un file `.js` nella cartella `plugins/` che esporta:

```js
module.exports = {
    prefixCommands: [
        {
            name: "nomecomando",
            aliases: ["alias1", "alias2"],   // opzionale
            execute({ client, message, args, isOwner, isAdmin, sendLog }) {
                // logica comando
            },
        }
    ],
    slashCommands: [
        {
            data: new SlashCommandBuilder()
                .setName("nomecomando")
                .setDescription("Descrizione"),
            async execute({ client, interaction, isOwner, isAdmin, sendLog }) {
                // logica slash
            },
        }
    ],
};
```

Il bot carica e registra tutto in automatico all'avvio. **Non è necessario modificare** `index.js` o `main.request.js` per aggiungere nuovi comandi.

---

## Permessi bot consigliati

Nel Developer Portal, sotto **OAuth2 → URL Generator**, seleziona:

- `bot` + `applications.commands`

Permessi bot necessari:

- `Send Messages` · `Embed Links` · `Read Message History`
- `Ban Members` · `Moderate Members` · `Kick Members`
- `View Audit Log`

---

## Variabili d'ambiente (alternativa)

In alternativa a `config/token.js`, puoi usare un file `.env`:

```env
TOKEN=il-tuo-token
CLIENT_ID=id-del-bot
```

E modificare `config/token.js` in:

```js
require("dotenv").config();
module.exports = {
    TOKEN: process.env.TOKEN,
    CLIENT_ID: process.env.CLIENT_ID,
};
```

Ricordati di installare `dotenv`:

```bash
npm install dotenv
```

---

## Dipendenze

| Pacchetto | Versione | Uso |
|-----------|----------|-----|
| `discord.js` | ^14.15.3 | Libreria principale Discord |

---

<div align="center">

**333 Bot Discord** — Gab333WT · [Telegram @trucidarle](https://t.me/trucidarle)

</div>
