# USR-R16 dla Home Assistant 🔌
> <a href="https://elwinmage.github.io/elwintech/pl/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> Część [**ElwinTech**](https://elwinmage.github.io/elwintech/pl/) — cały dom w Home Assistant, z animowanym widokiem 3D: budynek, woda, akwarium, konserwacja i infrastruktura.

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

**Dostępne języki:**
[<img src="https://flagcdn.com/48x36/fr.png" width="24" height="18" alt="Français" />](../fr/README.fr.md)
[<img src="https://flagcdn.com/48x36/gb.png" width="24" height="18" alt="English" />](../../README.md)
[<img src="https://flagcdn.com/48x36/es.png" width="24" height="18" alt="Español" />](../es/README.es.md)
[<img src="https://flagcdn.com/48x36/de.png" width="24" height="18" alt="Deutsch" />](../de/README.de.md)
[<img src="https://flagcdn.com/48x36/pl.png" width="24" height="18" alt="Polski" />](README.pl.md)
[<img src="https://flagcdn.com/48x36/pt.png" width="24" height="18" alt="Português" />](../pt/README.pt.md)
[<img src="https://flagcdn.com/48x36/it.png" width="24" height="18" alt="Italiano" />](../it/README.it.md)
[<img src="https://flagcdn.com/48x36/nl.png" width="24" height="18" alt="Nederlands" />](../nl/README.nl.md)

---

Niestandardowa integracja Home Assistant dla **USR-R16** — 16-kanałowej płytki przekaźników TCP produkowanej przez [USR IOT](https://www.usr.cn/).

To fork projektu [blindlight86/HA_USR-R16](https://github.com/blindlight86/HA_USR-R16), napisany od nowa jako pełnoprawna integracja oparta na wpisach konfiguracji, zgodna z nowymi wersjami Home Assistant.

> Interfejs integracji jest dostępny po angielsku i po francusku. Nazwy opcji i pól są tu podane po angielsku, tak jak się wyświetlają.

---

## Funkcje

- **16 przełączników przekaźników** udostępnionych jako osobne encje `switch`
- **Automatyczne wykrywanie** urządzeń USR-R16 w sieci lokalnej (rozgłoszenie UDP + skanowanie TCP)
- Połączenie **local push** przez TCP — bez zależności od chmury
- Automatyczne **ponowne łączenie** po utracie połączenia
- Mechanizm **keep-alive** podtrzymujący połączenie TCP
- Konfiguracja z poziomu interfejsu, przez **kreator konfiguracji** Home Assistant
- Zgodność z HACS

---

## Wymagania

| Wymaganie | Wersja |
|---|---|
| Home Assistant | ≥ 2022.7.5 |

---

## Instalacja

### Przez HACS (zalecane)

1. Otwórz **HACS** w swoim Home Assistant.
2. Przejdź do **Integrations** → kliknij menu z trzema kropkami → **Custom repositories**.
3. Dodaj `https://github.com/Elwinmage/ha-usr-r16-component` jako **Integration**.
4. Wyszukaj **USR-R16** i kliknij **Download**.
5. Uruchom ponownie Home Assistant.

---

## Konfiguracja

1. Przejdź do **Ustawienia → Urządzenia oraz usługi → Dodaj integrację**.
2. Wyszukaj **USR r16**.
3. Wybierz sposób konfiguracji:

### Automatyczne wykrywanie (zalecane)

Wybierz **Auto-discover**, aby integracja sama przeskanowała Twoją sieć lokalną.

Integracja używa dwóch uzupełniających się metod:

- **Rozgłoszenie UDP** (port 1901) — wysyła firmowy pakiet wykrywania USR; urządzenia odpowiadają swoim IP i nazwą. Szybkie (~3 s), ale bywa blokowane przez niektóre przełączniki zarządzalne lub routery.
- **Skanowanie portów TCP** (port 8899) — awaryjnie sprawdza równolegle każdy host w Twojej podsieci, na wypadek gdyby rozgłoszenie UDP było filtrowane.

Po zakończeniu skanowania pojawia się lista wykrytych urządzeń. Urządzenia **już skonfigurowane** są na liście, ale oznaczone jako takie, i nie można ich wybrać ponownie. Wybierz urządzenie, które chcesz dodać, potwierdź hasło i kliknij **Zatwierdź**.

Jeśli nie zostanie znalezione żadne nowe urządzenie, kreator automatycznie przechodzi do ręcznego wprowadzania.

### Ręcznie

Wybierz **Manual**, aby wprowadzić dane połączenia bezpośrednio:

| Pole | Opis | Domyślnie |
|---|---|---|
| **Host** | Adres IP urządzenia USR-R16 | *(wymagane)* |
| **Port** | Port TCP urządzenia | `8899` |
| **Password** | Hasło urządzenia | `admin` |

Kliknij **Zatwierdź**. Home Assistant spróbuje się połączyć i sprawdzić dane logowania.

Po dodaniu automatycznie powstaje **16 encji switch**, o nazwach od `usr_r16_1` do `usr_r16_16`, odpowiadających 16 kanałom przekaźników.

---

## Urządzenie

**USR-R16** to 16-kanałowy sterownik przekaźników komunikujący się przez TCP. Jest często używany w automatyce domowej do sterowania oświetleniem, pompami lub innymi urządzeniami.

- **Protokół**: TCP (local push)
- **Port domyślny**: 8899
- **Hasło domyślne**: `admin`
- **Kanały**: 16 niezależnie sterowanych przekaźników

---

## Encje

Każdy kanał przekaźnika jest udostępniony jako encja `switch` obsługująca następujące akcje:

| Akcja | Opis |
|---|---|
| `turn_on` | Zamyka przekaźnik (ON) |
| `turn_off` | Otwiera przekaźnik (OFF) |
| `toggle` | Przełącza stan przekaźnika |

Dostępność jest śledzona na bieżąco: encje stają się **niedostępne**, gdy połączenie TCP zostanie zerwane, i wracają automatycznie po ponownym połączeniu.

---

## Szczegóły techniczne

- **Typ połączenia**: local push (sterowane zdarzeniami, bez odpytywania)
- **Wykrywanie — port rozgłoszenia UDP**: 1901
- **Wykrywanie — port skanowania TCP**: 8899
- **Odstęp ponownego łączenia**: 10 sekund
- **Odstęp keep-alive**: 3 sekundy
- **Limit czasu połączenia**: 10 sekund
- **Import YAML**: stare wpisy z `configuration.yaml` są automatycznie migrowane do wpisów konfiguracji

---

## Rozwiązywanie problemów

**Nie znaleziono żadnego urządzenia podczas automatycznego wykrywania**
- Upewnij się, że USR-R16 jest włączony i podłączony do tej samej sieci co Home Assistant.
- Jeśli Twoja sieć używa VLAN-ów lub przełącznika zarządzalnego, rozgłoszenie UDP może być blokowane — użyj wtedy trybu **Manual** i wpisz adres IP bezpośrednio.
- Spróbuj zwiększyć limit czasu skanowania, jeśli sieć jest wolna.

**Nie można się połączyć**
- Sprawdź adres IP i port swojego USR-R16.
- Upewnij się, że urządzenie jest osiągalne z hosta Home Assistant (spróbuj `ping` lub `telnet <host> 8899`).
- Sprawdź, czy hasło jest poprawne (domyślnie: `admin`).

**Urządzenie już skonfigurowane**
- Każdą parę host/port można dodać tylko raz. Jeśli urządzenie jest wyszarzone na liście wykrywania, jest już skonfigurowane. Usuń istniejący wpis, zanim dodasz je ponownie.

**Encje niedostępne po restarcie**
- Integracja łączy się ponownie automatycznie. Odczekaj kilka sekund; jeśli problem nie ustąpi, sprawdź połączenie sieciowe z urządzeniem.

---

## Linki

- **Repozytorium**: [github.com/Elwinmage/ha-usr-r16-component](https://github.com/Elwinmage/ha-usr-r16-component)
- **Zgłoszenia**: [github.com/Elwinmage/ha-usr-r16-component/issues](https://github.com/Elwinmage/ha-usr-r16-component/issues)
- **Pierwotny fork**: [github.com/blindlight86/HA_USR-R16](https://github.com/blindlight86/HA_USR-R16)

---

## Licencja

Ten projekt jest udostępniany na [licencji MIT](../../LICENSE).

[buymecoffee]: https://paypal.me/Elwinmage
[buymecoffeebadge]: https://img.shields.io/badge/buy%20me%20a%20coffee-donate-yellow.svg?style=flat-square
