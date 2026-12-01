# USR-R16 für Home Assistant 🔌
> <a href="https://elwinmage.github.io/elwintech/de/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> Teil von [**ElwinTech**](https://elwinmage.github.io/elwintech/de/) — das ganze Haus in Home Assistant, mit seiner animierten 3D-Ansicht: Gebäude, Wasser, Aquarium, Wartung und Infrastruktur.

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

**Verfügbare Sprachen:**
[<img src="https://flagcdn.com/48x36/fr.png" width="24" height="18" alt="Français" />](../fr/README.fr.md)
[<img src="https://flagcdn.com/48x36/gb.png" width="24" height="18" alt="English" />](../../README.md)
[<img src="https://flagcdn.com/48x36/es.png" width="24" height="18" alt="Español" />](../es/README.es.md)
[<img src="https://flagcdn.com/48x36/de.png" width="24" height="18" alt="Deutsch" />](README.de.md)
[<img src="https://flagcdn.com/48x36/pl.png" width="24" height="18" alt="Polski" />](../pl/README.pl.md)
[<img src="https://flagcdn.com/48x36/pt.png" width="24" height="18" alt="Português" />](../pt/README.pt.md)
[<img src="https://flagcdn.com/48x36/it.png" width="24" height="18" alt="Italiano" />](../it/README.it.md)
[<img src="https://flagcdn.com/48x36/nl.png" width="24" height="18" alt="Nederlands" />](../nl/README.nl.md)

---

Eine benutzerdefinierte Home-Assistant-Integration für das **USR-R16** — eine TCP-Relaiskarte mit 16 Kanälen von [USR IOT](https://www.usr.cn/).

Sie ist ein Fork von [blindlight86/HA_USR-R16](https://github.com/blindlight86/HA_USR-R16), neu geschrieben als echte Integration auf Basis von Konfigurationseinträgen, kompatibel mit aktuellen Home-Assistant-Versionen.

> Die Oberfläche der Integration gibt es auf Englisch und Französisch. Options- und Feldnamen stehen hier auf Englisch, so wie sie angezeigt werden.

---

## Funktionen

- **16 Relaisschalter**, als einzelne `switch`-Entitäten bereitgestellt
- **Automatische Erkennung** der USR-R16 im lokalen Netzwerk (UDP-Broadcast + TCP-Scan)
- **Local-Push**-Verbindung über TCP — keine Cloud-Abhängigkeit
- Automatische **Wiederverbindung** bei Verbindungsverlust
- **Keep-alive**-Mechanismus, der die TCP-Verbindung aufrechterhält
- Konfiguration über die Oberfläche, mit dem **Konfigurationsablauf** von Home Assistant
- HACS-kompatibel

---

## Voraussetzungen

| Voraussetzung | Version |
|---|---|
| Home Assistant | ≥ 2022.7.5 |

---

## Installation

### Über HACS (empfohlen)

1. Öffnen Sie **HACS** in Ihrem Home Assistant.
2. Gehen Sie zu **Integrations** → klicken Sie auf das Drei-Punkte-Menü → **Custom repositories**.
3. Fügen Sie `https://github.com/Elwinmage/ha-usr-r16-component` als **Integration** hinzu.
4. Suchen Sie nach **USR-R16** und klicken Sie auf **Download**.
5. Starten Sie Home Assistant neu.

---

## Konfiguration

1. Gehen Sie zu **Einstellungen → Geräte & Dienste → Integration hinzufügen**.
2. Suchen Sie nach **USR r16**.
3. Wählen Sie eine Einrichtungsmethode:

### Automatische Erkennung (empfohlen)

Wählen Sie **Auto-discover**, damit die Integration Ihr lokales Netzwerk automatisch durchsucht.

Die Integration nutzt zwei sich ergänzende Methoden:

- **UDP-Broadcast** (Port 1901) — sendet das proprietäre Erkennungspaket von USR; die Geräte antworten mit ihrer IP und ihrem Namen. Schnell (~3 s), kann aber von manchen verwalteten Switches oder Routern blockiert werden.
- **TCP-Portscan** (Port 8899) — prüft als Ausweichlösung parallel jeden Host Ihres Subnetzes, falls der UDP-Broadcast gefiltert wird.

Nach dem Scan wird die Liste der gefundenen Geräte angezeigt. **Bereits konfigurierte** Geräte erscheinen in der Liste, sind aber entsprechend gekennzeichnet und lassen sich nicht erneut auswählen. Wählen Sie das Gerät, das Sie hinzufügen möchten, bestätigen Sie das Passwort und klicken Sie auf **Absenden**.

Wird kein neues Gerät gefunden, wechselt der Ablauf automatisch zur manuellen Eingabe.

### Manuell

Wählen Sie **Manual**, um die Verbindungsdaten direkt einzugeben:

| Feld | Beschreibung | Standard |
|---|---|---|
| **Host** | IP-Adresse des USR-R16 | *(erforderlich)* |
| **Port** | TCP-Port des Geräts | `8899` |
| **Password** | Passwort des Geräts | `admin` |

Klicken Sie auf **Absenden**. Home Assistant versucht, sich zu verbinden und die Zugangsdaten zu prüfen.

Nach dem Hinzufügen werden automatisch **16 switch-Entitäten** angelegt, benannt von `usr_r16_1` bis `usr_r16_16`, entsprechend den 16 Relaiskanälen.

---

## Gerät

Das **USR-R16** ist ein Relaiscontroller mit 16 Kanälen, der über TCP kommuniziert. Es wird häufig in der Hausautomation eingesetzt, um Beleuchtung, Pumpen oder andere Geräte zu schalten.

- **Protokoll**: TCP (Local Push)
- **Standardport**: 8899
- **Standardpasswort**: `admin`
- **Kanäle**: 16 unabhängig schaltbare Relais

---

## Entitäten

Jeder Relaiskanal wird als `switch`-Entität bereitgestellt, die folgende Aktionen unterstützt:

| Aktion | Beschreibung |
|---|---|
| `turn_on` | Schließt das Relais (ON) |
| `turn_off` | Öffnet das Relais (OFF) |
| `toggle` | Schaltet den Zustand des Relais um |

Die Verfügbarkeit wird in Echtzeit verfolgt: Die Entitäten werden **nicht verfügbar**, wenn die TCP-Verbindung abbricht, und erholen sich automatisch nach der Wiederverbindung.

---

## Technische Details

- **Verbindungsart**: Local Push (ereignisgesteuert, kein Polling)
- **Erkennung — UDP-Broadcast-Port**: 1901
- **Erkennung — Port des TCP-Scans**: 8899
- **Wiederverbindungsintervall**: 10 Sekunden
- **Keep-alive-Intervall**: 3 Sekunden
- **Verbindungs-Timeout**: 10 Sekunden
- **YAML-Import**: Alte Einträge aus `configuration.yaml` werden automatisch in Konfigurationseinträge migriert

---

## Fehlerbehebung

**Bei der automatischen Erkennung wird kein Gerät gefunden**
- Stellen Sie sicher, dass das USR-R16 eingeschaltet und mit demselben Netzwerk wie Home Assistant verbunden ist.
- Nutzt Ihr Netzwerk VLANs oder einen verwalteten Switch, kann der UDP-Broadcast blockiert sein — verwenden Sie stattdessen die Eingabe **Manual** und geben Sie die IP-Adresse direkt ein.
- Erhöhen Sie versuchsweise das Scan-Timeout, wenn Ihr Netzwerk langsam ist.

**Verbindung nicht möglich**
- Prüfen Sie die IP-Adresse und den Port Ihres USR-R16.
- Stellen Sie sicher, dass das Gerät vom Home-Assistant-Host aus erreichbar ist (versuchen Sie `ping` oder `telnet <host> 8899`).
- Prüfen Sie, ob das Passwort stimmt (Standard: `admin`).

**Gerät bereits konfiguriert**
- Jede Kombination aus Host und Port kann nur einmal hinzugefügt werden. Erscheint das Gerät in der Erkennungsliste ausgegraut, ist es bereits konfiguriert. Entfernen Sie den vorhandenen Eintrag, bevor Sie es erneut hinzufügen.

**Entitäten nach einem Neustart nicht verfügbar**
- Die Integration verbindet sich automatisch neu. Warten Sie einige Sekunden; besteht das Problem weiter, prüfen Sie die Netzwerkverbindung zum Gerät.

---

## Links

- **Repository**: [github.com/Elwinmage/ha-usr-r16-component](https://github.com/Elwinmage/ha-usr-r16-component)
- **Issue-Tracker**: [github.com/Elwinmage/ha-usr-r16-component/issues](https://github.com/Elwinmage/ha-usr-r16-component/issues)
- **Ursprünglicher Fork**: [github.com/blindlight86/HA_USR-R16](https://github.com/blindlight86/HA_USR-R16)

---

## Lizenz

Dieses Projekt steht unter der [MIT-Lizenz](../../LICENSE).

[buymecoffee]: https://paypal.me/Elwinmage
[buymecoffeebadge]: https://img.shields.io/badge/buy%20me%20a%20coffee-donate-yellow.svg?style=flat-square
