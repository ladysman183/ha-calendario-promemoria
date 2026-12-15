# 📆 Calendario e Promemoria interattivo per Home Assistant

<p align="center"><img src="calendario.gif" width="520" alt="Calendario animato per Home Assistant"></p>

**Un calendario da toccare, non solo da guardare.** Quattro card per la dashboard di Home Assistant: tocchi la card e si apre un popup con il mese, tocchi un giorno e vedi gli eventi, da lì **aggiungi, modifichi ed elimini** senza uscire. Puoi farti avvisare su **Telegram** 1 ora, 1 giorno o 2 giorni prima.

![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2024.8%2B-41BDF5?logo=homeassistant&logoColor=white)
![HACS](https://img.shields.io/badge/HACS-button--card%20%7C%20mushroom%20%7C%20card__mod%20%7C%20browser__mod-orange)
![Licenza MIT](https://img.shields.io/badge/licenza-MIT-green)

---

## 📸 Anteprima

> Le immagini usano eventi di esempio.

### 📌 Bacheca di sughero
| La card | Il popup del mese | Il giorno |
|:---:|:---:|:---:|
| <img src="./bacheca-card.png" width="260"> | <img src="./bacheca-popup.png" width="260"> | <img src="./bacheca-giorno.png" width="260"> |

### 🕒 Quadrante (A)
<img src="./quadrante-popup.png" width="640">

### 📋 Agenda (B)
<img src="./agenda-popup.png" width="360">

### 🔥 Griglia mensile (C)
<img src="./griglia-popup.png" width="640">

---

## ✨ Le 4 card

| File | Stile | Come si presenta |
|---|---|---|
| [`01-bacheca-sughero.yaml`](./cards/01-bacheca-sughero.yaml) | 📌 Bacheca di sughero | Polaroid con il prossimo impegno, foto più piccole per i successivi, post-it per i giorni. Diventa rosso e dondola quando manca meno di un'ora |
| [`02-quadrante-A.yaml`](./cards/02-quadrante-A.yaml) | 🕒 Quadrante | Anello del mese con un puntino per ogni giorno, e i prossimi eventi a fianco |
| [`03-agenda-timeline-B.yaml`](./cards/03-agenda-timeline-B.yaml) | 📋 Agenda | Striscia dei 7 giorni e linea del tempo dei prossimi 14 giorni |
| [`04-griglia-mensile-C.yaml`](./cards/04-griglia-mensile-C.yaml) | 🔥 Griglia | Mese intero a griglia: più eventi ha un giorno, più si accende |

Tutte funzionano allo stesso modo: **tocca la card → popup → tocca un giorno → ✏️ modifica, 🗑️ elimina (con conferma) o ＋ aggiungi**.

---

## 🧰 Cosa serve

Da **HACS**:
- [button-card](https://github.com/custom-cards/button-card)
- [Mushroom](https://github.com/piitaya/lovelace-mushroom)
- [card-mod](https://github.com/thomasloven/lovelace-card-mod)
- [browser_mod](https://github.com/thomasloven/hass-browser_mod)

In Home Assistant:
- L'integrazione **Calendario locale**, con calendario chiamato **Calendario** (diventa `calendar.calendario`)
- Un aiutante **Contatore** chiamato **Calendario refresh** (diventa `counter.calendario_refresh`)
- Lo script **Crea promemoria** (`script.crea_promemoria`)
- Facoltativo: un bot **Telegram** per gli avvisi

---

## 🚀 Installazione passo passo

### 1️⃣ Installa le 4 integrazioni da HACS
**HACS → Frontend → Esplora** e scarica button-card, Mushroom e card-mod. browser_mod si trova in **HACS → Integrazioni**. Dopo browser_mod **riavvia Home Assistant** e poi aggiungi l'integrazione da *Impostazioni → Dispositivi e servizi*.

### 2️⃣ Crea il calendario
**Impostazioni → Dispositivi e servizi → Aggiungi integrazione → Calendario locale.**
Come nome scrivi **Calendario**. Deve nascere l'entità `calendar.calendario`.

### 3️⃣ Crea il contatore
**Impostazioni → Dispositivi e servizi → Aiutanti → Crea aiutante → Contatore.**
Nome: **Calendario refresh**. Deve nascere `counter.calendario_refresh`.
Serve alle card per aggiornarsi subito dopo ogni modifica.

### 4️⃣ Crea lo script
**Impostazioni → Automazioni e scene → Script → Aggiungi script → ⋮ → Modifica in YAML.**
Incolla il contenuto di [`setup/script_crea_promemoria.yaml`](./setup/script_crea_promemoria.yaml) e salva. L'entità deve chiamarsi `script.crea_promemoria`.

> Se hai già uno script con quel nome e funziona, tienilo. Quello del repo è un esempio che crea l'evento nel calendario e scrive nella descrizione i tag `[avvisa:60]`, `[avvisa:1440]`, `[avvisa:2880]`.

### 5️⃣ (Facoltativo) Avvisi su Telegram
1. Configura l'integrazione **Telegram bot** di Home Assistant.
2. **Automazioni → Crea automazione → ⋮ → Modifica in YAML**, incolla [`setup/automation_telegram.yaml`](./setup/automation_telegram.yaml).
3. Sostituisci `-100XXXXXXXXXX` con l'ID della tua chat o del tuo gruppo e salva.

### 6️⃣ Aggiungi la card alla dashboard
**Dashboard → ✏️ Modifica → Aggiungi scheda → Manuale.**
Cancella quello che c'è, incolla **tutto** il contenuto di uno dei file in [`cards/`](./cards) e salva.

Se i nomi delle entità nel tuo Home Assistant sono diversi, cerca e sostituisci nel file `calendar.calendario`, `counter.calendario_refresh` e `script.crea_promemoria`.

---

## 🔔 Come funzionano gli avvisi
Quando crei un evento scegli **Avvisami**: 1 ora prima, 1 giorno prima, 2 giorni prima (anche più di uno). La scelta viene salvata nella descrizione dell'evento e l'automazione Telegram manda il messaggio solo se il tag corrispondente c'è.

## ✏️ Come funziona la modifica
Il calendario locale non permette di modificare un evento da questo tipo di popup. Per questo, quando premi **Salva modifica**, la card crea il nuovo evento e, appena lo vede comparire, **elimina quello vecchio**. Se premi Annulla non cambia nulla.

---

## ❓ Problemi frequenti

**Dice "Manca l'helper counter.calendario_refresh".** Non hai creato il contatore (passo 3) o ha un nome diverso.

**Il calendario resta vuoto.** Controlla che esista `calendar.calendario` in *Strumenti per sviluppatori → Stati*.

**Salva non fa niente.** Manca `script.crea_promemoria` (passo 4), oppure browser_mod non è installato.

**Toccando un campo del popup si attivava quello sotto.** Era un difetto delle versioni precedenti: il tocco veniva letto anche dai popup sottostanti. In questa versione ogni tocco vale solo per il popup in primo piano. Se lo vedi ancora, cancella la cache del browser e ricarica.

**La card è tagliata o stretta.** La Bacheca si adatta anche a colonne strette (~280 px). Se vuoi più spazio, allarga la sezione nella dashboard.

**Dopo l'incolla non cambia niente.** Ricarica la pagina (Cmd+R / Ctrl+R) o svuota la cache.

---

## 🔗 Altri progetti
- 🗑️ [Card raccolta differenziata](https://github.com/ladysman183/ha-card-spazzatura)
- ⏰ [Ulanzi TC001 / AWTRIX NG + Home Assistant](https://github.com/ladysman183/ulanzi-awtrix-ng-home-assistant)
- 💧 [Contatore acqua smart](https://github.com/ladysman183/contatore-acqua-smart)
- 🌡️ [Card temperature di casa](https://github.com/ladysman183/ha-card-temperature)
- 📬 [Cassetta della posta smart](https://github.com/ladysman183/ha-card-posta)

---

💬 **Domande?** Apri una [Issue](https://github.com/ladysman183/ha-calendario-promemoria/issues) oppure scrivimi su [TikTok](https://www.tiktok.com/@ladysman183) · [YouTube](https://www.youtube.com/@ladysman183) · [Tutti i link](https://linktr.ee/ladysman183)

📄 Licenza [MIT](./LICENSE): puoi usarlo, modificarlo e condividerlo liberamente.
