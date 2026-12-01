# USR-R16 pour Home Assistant 🔌
> <a href="https://elwinmage.github.io/elwintech/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> Fait partie d'[**ElwinTech**](https://elwinmage.github.io/elwintech/) — toute la maison dans Home Assistant, avec sa vue 3D animée : bâtiment, eau, aquarium, entretien et infrastructure.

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

**Langues disponibles :**
[<img src="https://flagcdn.com/48x36/fr.png" width="24" height="18" alt="Français" />](README.fr.md)
[<img src="https://flagcdn.com/48x36/gb.png" width="24" height="18" alt="English" />](../../README.md)
[<img src="https://flagcdn.com/48x36/es.png" width="24" height="18" alt="Español" />](../es/README.es.md)
[<img src="https://flagcdn.com/48x36/de.png" width="24" height="18" alt="Deutsch" />](../de/README.de.md)
[<img src="https://flagcdn.com/48x36/pl.png" width="24" height="18" alt="Polski" />](../pl/README.pl.md)
[<img src="https://flagcdn.com/48x36/pt.png" width="24" height="18" alt="Português" />](../pt/README.pt.md)
[<img src="https://flagcdn.com/48x36/it.png" width="24" height="18" alt="Italiano" />](../it/README.it.md)
[<img src="https://flagcdn.com/48x36/nl.png" width="24" height="18" alt="Nederlands" />](../nl/README.nl.md)

---

Une intégration personnalisée Home Assistant pour le **USR-R16** — une carte relais TCP à 16 voies fabriquée par [USR IOT](https://www.usr.cn/).

C'est un fork de [blindlight86/HA_USR-R16](https://github.com/blindlight86/HA_USR-R16), réécrit en véritable intégration à entrées de configuration, compatible avec les versions récentes de Home Assistant.

---

## Fonctionnalités

- **16 interrupteurs de relais** exposés comme entités `switch` individuelles
- **Détection automatique** des USR-R16 sur le réseau local (diffusion UDP + balayage TCP)
- Connexion **locale en push** par TCP — aucune dépendance au cloud
- **Reconnexion** automatique en cas de perte de connexion
- Mécanisme de **keep-alive** pour maintenir le lien TCP
- Configuration par l'interface, via le **flux de configuration** de Home Assistant
- Compatible HACS

---

## Prérequis

| Prérequis | Version |
|---|---|
| Home Assistant | ≥ 2022.7.5 |

---

## Installation

### Via HACS (recommandé)

1. Ouvrez **HACS** dans votre Home Assistant.
2. Allez dans **Intégrations** → cliquez sur le menu à trois points → **Dépôts personnalisés**.
3. Ajoutez `https://github.com/Elwinmage/ha-usr-r16-component` comme **Intégration**.
4. Cherchez **USR-R16** et cliquez sur **Télécharger**.
5. Redémarrez Home Assistant.

---

## Configuration

1. Allez dans **Paramètres → Appareils et services → Ajouter une intégration**.
2. Cherchez **USR r16**.
3. Choisissez une méthode d'ajout :

### Détection automatique (recommandé)

Choisissez **Détection automatique** pour laisser l'intégration balayer votre réseau local.

L'intégration utilise deux méthodes complémentaires :

- **Diffusion UDP** (port 1901) — envoie le paquet de découverte propriétaire d'USR ; les appareils répondent avec leur IP et leur nom. Rapide (~3 s), mais peut être bloquée par certains commutateurs administrables ou routeurs.
- **Balayage de port TCP** (port 8899) — sonde en parallèle chaque hôte de votre sous-réseau en solution de repli, au cas où la diffusion UDP serait filtrée.

Une fois le balayage terminé, la liste des appareils détectés s'affiche. Les appareils **déjà configurés** apparaissent dans la liste mais sont signalés comme tels et ne peuvent pas être choisis de nouveau. Sélectionnez l'appareil à ajouter, confirmez le mot de passe et cliquez sur **Valider**.

Si aucun nouvel appareil n'est trouvé, le flux bascule automatiquement sur la saisie manuelle.

### Saisie manuelle

Choisissez **Saisie manuelle** pour entrer directement les paramètres de connexion :

| Champ | Description | Défaut |
|---|---|---|
| **Hôte** | Adresse IP du USR-R16 | *(obligatoire)* |
| **Port** | Port TCP de l'appareil | `8899` |
| **Mot de passe** | Mot de passe de l'appareil | `admin` |

Cliquez sur **Valider**. Home Assistant tente de se connecter et vérifie les identifiants.

Une fois l'appareil ajouté, **16 entités switch** sont créées automatiquement, nommées de `usr_r16_1` à `usr_r16_16`, pour les 16 voies de relais.

---

## Appareil

Le **USR-R16** est un contrôleur à 16 relais qui communique en TCP. Il est couramment utilisé en domotique pour piloter des éclairages, des pompes ou d'autres équipements.

- **Protocole** : TCP (push local)
- **Port par défaut** : 8899
- **Mot de passe par défaut** : `admin`
- **Voies** : 16 relais pilotables indépendamment

---

## Entités

Chaque voie de relais est exposée comme une entité `switch` qui accepte les actions suivantes :

| Action | Description |
|---|---|
| `turn_on` | Ferme le relais (ON) |
| `turn_off` | Ouvre le relais (OFF) |
| `toggle` | Inverse l'état du relais |

La disponibilité est suivie en temps réel : les entités deviennent **indisponibles** si la connexion TCP tombe, et reviennent automatiquement à la reconnexion.

---

## Détails techniques

- **Type de connexion** : push local (piloté par les événements, sans interrogation)
- **Découverte — port de diffusion UDP** : 1901
- **Découverte — port du balayage TCP** : 8899
- **Intervalle de reconnexion** : 10 secondes
- **Intervalle de keep-alive** : 3 secondes
- **Délai de connexion** : 10 secondes
- **Import YAML** : les anciennes entrées de `configuration.yaml` sont migrées automatiquement en entrées de configuration

---

## Dépannage

**Aucun appareil trouvé pendant la détection automatique**
- Vérifiez que le USR-R16 est sous tension et relié au même réseau que Home Assistant.
- Si votre réseau utilise des VLAN ou un commutateur administrable, la diffusion UDP peut être bloquée — passez par la **Saisie manuelle** et entrez directement l'adresse IP.
- Essayez d'augmenter le délai du balayage si votre réseau est lent.

**Connexion impossible**
- Vérifiez l'adresse IP et le port de votre USR-R16.
- Assurez-vous que l'appareil est joignable depuis l'hôte Home Assistant (essayez `ping` ou `telnet <host> 8899`).
- Vérifiez que le mot de passe est correct (par défaut : `admin`).

**Appareil déjà configuré**
- Chaque couple hôte/port ne peut être ajouté qu'une fois. Si l'appareil apparaît grisé dans la liste de détection, il est déjà configuré. Supprimez l'entrée existante avant de l'ajouter de nouveau.

**Entités indisponibles après un redémarrage**
- L'intégration se reconnecte automatiquement. Patientez quelques secondes ; si le problème persiste, vérifiez la connectivité réseau vers l'appareil.

---

## Liens

- **Dépôt** : [github.com/Elwinmage/ha-usr-r16-component](https://github.com/Elwinmage/ha-usr-r16-component)
- **Suivi des tickets** : [github.com/Elwinmage/ha-usr-r16-component/issues](https://github.com/Elwinmage/ha-usr-r16-component/issues)
- **Fork d'origine** : [github.com/blindlight86/HA_USR-R16](https://github.com/blindlight86/HA_USR-R16)

---

## Licence

Ce projet est distribué sous [licence MIT](../../LICENSE).

[buymecoffee]: https://paypal.me/Elwinmage
[buymecoffeebadge]: https://img.shields.io/badge/buy%20me%20a%20coffee-donate-yellow.svg?style=flat-square
