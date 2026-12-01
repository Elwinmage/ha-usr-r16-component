# USR-R16 per Home Assistant 🔌
> <a href="https://elwinmage.github.io/elwintech/it/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> Fa parte di [**ElwinTech**](https://elwinmage.github.io/elwintech/it/) — tutta la casa in Home Assistant, con la sua vista 3D animata: edificio, acqua, acquario, manutenzione e infrastruttura.

<p align="center">
  <img src="../../custom_components/usr_r16/brand/logo.png" width="50%"/>
</p>
<p align="center">
  <img src="../../doc/img/card.png" width="50%"/>
</p>

[![HACS Badge](https://img.shields.io/badge/HACS-Default-41BDF5.svg?style=flat-square)](https://github.com/hacs/default)
[![IoT Class](https://img.shields.io/badge/IoT%20Class-Local%20Push-green?style=flat-square)](https://developers.home-assistant.io/docs/architecture_index/#branding)
![Installations](https://img.shields.io/badge/dynamic/json?label=Active%20Installs&query=estimated&url=https%3A%2F%2Fraw.githubusercontent.com%2FElwinmage%2Fha-usr-r16-component%2Fmain%2Fbadges%2Fstats.json&color=CE1126&logo=home-assistant)
[![GH-release](https://img.shields.io/github/v/release/Elwinmage/ha-usr-r16-component.svg?style=flat-square)](https://github.com/Elwinmage/ha-usr-r16-component/releases)

[![Ruff Status](https://github.com/Elwinmage/ha-usr-r16-component/actions/workflows/main.yml/badge.svg)](https://github.com/Elwinmage/ha-usr-r16-component/actions/workflows/main.yml)
[![HA & HACS Validation](https://github.com/Elwinmage/ha-usr-r16-component/actions/workflows/hass_and_hacs.yml/badge.svg)](https://github.com/Elwinmage/ha-usr-r16-component/actions/workflows/hass_and_hacs.yml)
[![Coverage](https://raw.githubusercontent.com/Elwinmage/ha-usr-r16-component/main/badges/coverage.svg)](https://app.codecov.io/gh/Elwinmage/ha-usr-r16-component)
[![GH-code-size](https://img.shields.io/github/languages/code-size/Elwinmage/ha-usr-r16-component.svg?color=red&style=flat-square)](https://github.com/Elwinmage/ha-usr-r16-component)

[![BuyMeCoffee][buymecoffeebadge]][buymecoffee]

**Lingue disponibili:**
[<img src="https://flagcdn.com/48x36/fr.png" width="24" height="18" alt="Français" />](../fr/README.fr.md)
[<img src="https://flagcdn.com/48x36/gb.png" width="24" height="18" alt="English" />](../../README.md)
[<img src="https://flagcdn.com/48x36/es.png" width="24" height="18" alt="Español" />](../es/README.es.md)
[<img src="https://flagcdn.com/48x36/de.png" width="24" height="18" alt="Deutsch" />](../de/README.de.md)
[<img src="https://flagcdn.com/48x36/pl.png" width="24" height="18" alt="Polski" />](../pl/README.pl.md)
[<img src="https://flagcdn.com/48x36/pt.png" width="24" height="18" alt="Português" />](../pt/README.pt.md)
[<img src="https://flagcdn.com/48x36/it.png" width="24" height="18" alt="Italiano" />](README.it.md)
[<img src="https://flagcdn.com/48x36/nl.png" width="24" height="18" alt="Nederlands" />](../nl/README.nl.md)

---

Un'integrazione personalizzata per Home Assistant dedicata all'**USR-R16** — una scheda relè TCP a 16 canali prodotta da [USR IOT](https://www.usr.cn/).

È un fork di [blindlight86/HA_USR-R16](https://github.com/blindlight86/HA_USR-R16), riscritto come vera integrazione basata su voci di configurazione, compatibile con le versioni moderne di Home Assistant.

> L'interfaccia dell'integrazione esiste in inglese e in francese. I nomi delle opzioni e dei campi sono citati qui in inglese, così come compaiono.

---

## Funzionalità

- **16 interruttori relè** esposti come singole entità `switch`
- **Rilevamento automatico** degli USR-R16 sulla rete locale (broadcast UDP + scansione TCP)
- Connessione **local push** via TCP — nessuna dipendenza dal cloud
- **Riconnessione** automatica in caso di perdita della connessione
- Meccanismo di **keep-alive** per mantenere il collegamento TCP
- Configurazione dall'interfaccia, tramite il **flusso di configurazione** di Home Assistant
- Compatibile con HACS

---

## Requisiti

| Requisito | Versione |
|---|---|
| Home Assistant | ≥ 2022.7.5 |

---

## Installazione

### Tramite HACS (consigliato)

1. Aprire **HACS** nel proprio Home Assistant.
2. Andare su **Integrations** → fare clic sul menu a tre punti → **Custom repositories**.
3. Aggiungere `https://github.com/Elwinmage/ha-usr-r16-component` come **Integration**.
4. Cercare **USR-R16** e fare clic su **Download**.
5. Riavviare Home Assistant.

---

## Configurazione

1. Andare su **Impostazioni → Dispositivi e servizi → Aggiungi integrazione**.
2. Cercare **USR r16**.
3. Scegliere un metodo di configurazione:

### Rilevamento automatico (consigliato)

Selezionare **Auto-discover** per lasciare che l'integrazione esamini automaticamente la rete locale.

L'integrazione usa due metodi complementari:

- **Broadcast UDP** (porta 1901) — invia il pacchetto di rilevamento proprietario di USR; i dispositivi rispondono con il loro IP e il loro nome. Rapido (~3 s), ma può essere bloccato da alcuni switch gestiti o router.
- **Scansione delle porte TCP** (porta 8899) — sonda in parallelo ogni host della sottorete come ripiego, nel caso in cui il broadcast UDP sia filtrato.

Al termine della scansione viene mostrato l'elenco dei dispositivi rilevati. I dispositivi **già configurati** compaiono nell'elenco ma sono contrassegnati come tali e non possono essere selezionati di nuovo. Selezionare il dispositivo da aggiungere, confermare la password e fare clic su **Invia**.

Se non viene trovato alcun nuovo dispositivo, il flusso passa automaticamente all'inserimento manuale.

### Manuale

Selezionare **Manual** per inserire direttamente i dati di connessione:

| Campo | Descrizione | Predefinito |
|---|---|---|
| **Host** | Indirizzo IP dell'USR-R16 | *(obbligatorio)* |
| **Port** | Porta TCP del dispositivo | `8899` |
| **Password** | Password del dispositivo | `admin` |

Fare clic su **Invia**. Home Assistant prova a connettersi e a convalidare le credenziali.

Una volta aggiunto, vengono create automaticamente **16 entità switch**, chiamate da `usr_r16_1` a `usr_r16_16`, corrispondenti ai 16 canali relè.

---

## Dispositivo

L'**USR-R16** è un controller a 16 relè che comunica via TCP. È usato comunemente negli impianti domotici per comandare luci, pompe o altre apparecchiature.

- **Protocollo**: TCP (local push)
- **Porta predefinita**: 8899
- **Password predefinita**: `admin`
- **Canali**: 16 relè comandabili in modo indipendente

---

## Entità

Ogni canale relè è esposto come entità `switch` che supporta le azioni seguenti:

| Azione | Descrizione |
|---|---|
| `turn_on` | Chiude il relè (ON) |
| `turn_off` | Apre il relè (OFF) |
| `toggle` | Inverte lo stato del relè |

La disponibilità è seguita in tempo reale: le entità diventano **non disponibili** se la connessione TCP cade, e si ripristinano automaticamente alla riconnessione.

---

## Dettagli tecnici

- **Tipo di connessione**: local push (guidata dagli eventi, senza polling)
- **Rilevamento — porta del broadcast UDP**: 1901
- **Rilevamento — porta della scansione TCP**: 8899
- **Intervallo di riconnessione**: 10 secondi
- **Intervallo di keep-alive**: 3 secondi
- **Timeout di connessione**: 10 secondi
- **Importazione YAML**: le vecchie voci di `configuration.yaml` vengono migrate automaticamente in voci di configurazione

---

## Risoluzione dei problemi

**Nessun dispositivo trovato durante il rilevamento automatico**
- Verificare che l'USR-R16 sia acceso e collegato alla stessa rete di Home Assistant.
- Se la rete usa VLAN o uno switch gestito, il broadcast UDP può essere bloccato — usare l'inserimento **Manual** e indicare direttamente l'indirizzo IP.
- Provare ad aumentare il timeout della scansione se la rete è lenta.

**Impossibile connettersi**
- Verificare l'indirizzo IP e la porta dell'USR-R16.
- Assicurarsi che il dispositivo sia raggiungibile dall'host di Home Assistant (provare `ping` o `telnet <host> 8899`).
- Controllare che la password sia corretta (predefinita: `admin`).

**Dispositivo già configurato**
- Ogni combinazione host/porta può essere aggiunta una sola volta. Se il dispositivo appare disattivato nell'elenco di rilevamento, è già configurato. Rimuovere la voce esistente prima di aggiungerlo di nuovo.

**Entità non disponibili dopo un riavvio**
- L'integrazione si riconnette automaticamente. Attendere qualche secondo; se il problema persiste, controllare la connettività di rete verso il dispositivo.

---

## Link

- **Repository**: [github.com/Elwinmage/ha-usr-r16-component](https://github.com/Elwinmage/ha-usr-r16-component)
- **Segnalazioni**: [github.com/Elwinmage/ha-usr-r16-component/issues](https://github.com/Elwinmage/ha-usr-r16-component/issues)
- **Fork originale**: [github.com/blindlight86/HA_USR-R16](https://github.com/blindlight86/HA_USR-R16)

---

## Licenza

Questo progetto è distribuito con [licenza MIT](../../LICENSE).

[buymecoffee]: https://paypal.me/Elwinmage
[buymecoffeebadge]: https://img.shields.io/badge/buy%20me%20a%20coffee-donate-yellow.svg?style=flat-square
