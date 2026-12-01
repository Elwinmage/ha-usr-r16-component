# USR-R16 voor Home Assistant 🔌
> <a href="https://elwinmage.github.io/elwintech/nl/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> Onderdeel van [**ElwinTech**](https://elwinmage.github.io/elwintech/nl/) — het hele huis in Home Assistant, met zijn geanimeerde 3D-weergave: gebouw, water, aquarium, onderhoud en infrastructuur.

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

**Beschikbare talen:**
[<img src="https://flagcdn.com/48x36/fr.png" width="24" height="18" alt="Français" />](../fr/README.fr.md)
[<img src="https://flagcdn.com/48x36/gb.png" width="24" height="18" alt="English" />](../../README.md)
[<img src="https://flagcdn.com/48x36/es.png" width="24" height="18" alt="Español" />](../es/README.es.md)
[<img src="https://flagcdn.com/48x36/de.png" width="24" height="18" alt="Deutsch" />](../de/README.de.md)
[<img src="https://flagcdn.com/48x36/pl.png" width="24" height="18" alt="Polski" />](../pl/README.pl.md)
[<img src="https://flagcdn.com/48x36/pt.png" width="24" height="18" alt="Português" />](../pt/README.pt.md)
[<img src="https://flagcdn.com/48x36/it.png" width="24" height="18" alt="Italiano" />](../it/README.it.md)
[<img src="https://flagcdn.com/48x36/nl.png" width="24" height="18" alt="Nederlands" />](README.nl.md)

---

Een aangepaste Home Assistant-integratie voor de **USR-R16** — een TCP-relaiskaart met 16 kanalen van [USR IOT](https://www.usr.cn/).

Het is een fork van [blindlight86/HA_USR-R16](https://github.com/blindlight86/HA_USR-R16), herschreven als een echte integratie op basis van configuratie-items, compatibel met moderne versies van Home Assistant.

> De interface van de integratie bestaat in het Engels en het Frans. De namen van opties en velden staan hier in het Engels, zoals ze verschijnen.

---

## Functies

- **16 relaisschakelaars**, beschikbaar als afzonderlijke `switch`-entiteiten
- **Automatische detectie** van USR-R16-apparaten op het lokale netwerk (UDP-broadcast + TCP-scan)
- **Local push**-verbinding via TCP — geen afhankelijkheid van de cloud
- Automatisch **opnieuw verbinden** bij verbindingsverlies
- **Keep-alive**-mechanisme om de TCP-verbinding in stand te houden
- Configuratie via de interface, met de **configuratiestroom** van Home Assistant
- Compatibel met HACS

---

## Vereisten

| Vereiste | Versie |
|---|---|
| Home Assistant | ≥ 2022.7.5 |

---

## Installatie

### Via HACS (aanbevolen)

1. Open **HACS** in je Home Assistant.
2. Ga naar **Integrations** → klik op het menu met de drie puntjes → **Custom repositories**.
3. Voeg `https://github.com/Elwinmage/ha-usr-r16-component` toe als **Integration**.
4. Zoek naar **USR-R16** en klik op **Download**.
5. Herstart Home Assistant.

---

## Configuratie

1. Ga naar **Instellingen → Apparaten en diensten → Integratie toevoegen**.
2. Zoek naar **USR r16**.
3. Kies een installatiemethode:

### Automatische detectie (aanbevolen)

Kies **Auto-discover** om de integratie je lokale netwerk automatisch te laten scannen.

De integratie gebruikt twee methoden die elkaar aanvullen:

- **UDP-broadcast** (poort 1901) — verstuurt het eigen detectiepakket van USR; de apparaten antwoorden met hun IP en hun naam. Snel (~3 s), maar kan door sommige beheerde switches of routers worden geblokkeerd.
- **TCP-poortscan** (poort 8899) — tast als terugval elke host van je subnet parallel af, voor het geval de UDP-broadcast wordt gefilterd.

Na de scan verschijnt de lijst met gevonden apparaten. Apparaten die **al geconfigureerd** zijn, staan in de lijst maar zijn als zodanig gemarkeerd en kunnen niet opnieuw worden gekozen. Selecteer het apparaat dat je wilt toevoegen, bevestig het wachtwoord en klik op **Verzenden**.

Wordt er geen nieuw apparaat gevonden, dan schakelt de stroom automatisch over op handmatige invoer.

### Handmatig

Kies **Manual** om de verbindingsgegevens rechtstreeks in te voeren:

| Veld | Beschrijving | Standaard |
|---|---|---|
| **Host** | IP-adres van de USR-R16 | *(verplicht)* |
| **Port** | TCP-poort van het apparaat | `8899` |
| **Password** | Wachtwoord van het apparaat | `admin` |

Klik op **Verzenden**. Home Assistant probeert verbinding te maken en de inloggegevens te controleren.

Na het toevoegen worden automatisch **16 switch-entiteiten** aangemaakt, met de namen `usr_r16_1` tot en met `usr_r16_16`, voor de 16 relaiskanalen.

---

## Apparaat

De **USR-R16** is een relaiscontroller met 16 kanalen die via TCP communiceert. Hij wordt vaak gebruikt in domotica-opstellingen om verlichting, pompen of andere apparatuur te schakelen.

- **Protocol**: TCP (local push)
- **Standaardpoort**: 8899
- **Standaardwachtwoord**: `admin`
- **Kanalen**: 16 onafhankelijk te schakelen relais

---

## Entiteiten

Elk relaiskanaal is beschikbaar als een `switch`-entiteit die de volgende acties ondersteunt:

| Actie | Beschrijving |
|---|---|
| `turn_on` | Sluit het relais (ON) |
| `turn_off` | Opent het relais (OFF) |
| `toggle` | Keert de toestand van het relais om |

De beschikbaarheid wordt in realtime gevolgd: de entiteiten worden **niet beschikbaar** als de TCP-verbinding wegvalt, en herstellen automatisch zodra er opnieuw verbinding is.

---

## Technische details

- **Verbindingstype**: local push (gebeurtenisgestuurd, geen polling)
- **Detectie — poort van de UDP-broadcast**: 1901
- **Detectie — poort van de TCP-scan**: 8899
- **Interval voor opnieuw verbinden**: 10 seconden
- **Keep-alive-interval**: 3 seconden
- **Time-out van de verbinding**: 10 seconden
- **YAML-import**: oude items uit `configuration.yaml` worden automatisch omgezet naar configuratie-items

---

## Problemen oplossen

**Geen apparaat gevonden bij de automatische detectie**
- Controleer of de USR-R16 aan staat en met hetzelfde netwerk als Home Assistant is verbonden.
- Gebruikt je netwerk VLAN's of een beheerde switch, dan kan de UDP-broadcast geblokkeerd zijn — gebruik in dat geval de invoer **Manual** en vul het IP-adres rechtstreeks in.
- Probeer de time-out van de scan te verhogen als je netwerk traag is.

**Kan geen verbinding maken**
- Controleer het IP-adres en de poort van je USR-R16.
- Zorg dat het apparaat bereikbaar is vanaf de Home Assistant-host (probeer `ping` of `telnet <host> 8899`).
- Controleer of het wachtwoord klopt (standaard: `admin`).

**Apparaat al geconfigureerd**
- Elke combinatie van host en poort kan maar één keer worden toegevoegd. Staat het apparaat grijs in de detectielijst, dan is het al geconfigureerd. Verwijder het bestaande item voordat je het opnieuw toevoegt.

**Entiteiten niet beschikbaar na een herstart**
- De integratie maakt automatisch opnieuw verbinding. Wacht een paar seconden; blijft het probleem, controleer dan de netwerkverbinding met het apparaat.

---

## Links

- **Repository**: [github.com/Elwinmage/ha-usr-r16-component](https://github.com/Elwinmage/ha-usr-r16-component)
- **Issuetracker**: [github.com/Elwinmage/ha-usr-r16-component/issues](https://github.com/Elwinmage/ha-usr-r16-component/issues)
- **Oorspronkelijke fork**: [github.com/blindlight86/HA_USR-R16](https://github.com/blindlight86/HA_USR-R16)

---

## Licentie

Dit project valt onder de [MIT-licentie](../../LICENSE).

[buymecoffee]: https://paypal.me/Elwinmage
[buymecoffeebadge]: https://img.shields.io/badge/buy%20me%20a%20coffee-donate-yellow.svg?style=flat-square
