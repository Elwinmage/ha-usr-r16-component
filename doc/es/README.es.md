# USR-R16 para Home Assistant 🔌
> <a href="https://elwinmage.github.io/elwintech/es/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> Forma parte de [**ElwinTech**](https://elwinmage.github.io/elwintech/es/) — toda la casa en Home Assistant, con su vista 3D animada: edificio, agua, acuario, mantenimiento e infraestructura.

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

**Idiomas disponibles:**
[<img src="https://flagcdn.com/48x36/fr.png" width="24" height="18" alt="Français" />](../fr/README.fr.md)
[<img src="https://flagcdn.com/48x36/gb.png" width="24" height="18" alt="English" />](../../README.md)
[<img src="https://flagcdn.com/48x36/es.png" width="24" height="18" alt="Español" />](README.es.md)
[<img src="https://flagcdn.com/48x36/de.png" width="24" height="18" alt="Deutsch" />](../de/README.de.md)
[<img src="https://flagcdn.com/48x36/pl.png" width="24" height="18" alt="Polski" />](../pl/README.pl.md)
[<img src="https://flagcdn.com/48x36/pt.png" width="24" height="18" alt="Português" />](../pt/README.pt.md)
[<img src="https://flagcdn.com/48x36/it.png" width="24" height="18" alt="Italiano" />](../it/README.it.md)
[<img src="https://flagcdn.com/48x36/nl.png" width="24" height="18" alt="Nederlands" />](../nl/README.nl.md)

---

Una integración personalizada de Home Assistant para el **USR-R16** — una placa de relés TCP de 16 canales fabricada por [USR IOT](https://www.usr.cn/).

Es un fork de [blindlight86/HA_USR-R16](https://github.com/blindlight86/HA_USR-R16), reescrito como una verdadera integración basada en entradas de configuración, compatible con las versiones modernas de Home Assistant.

> La interfaz de la integración existe en inglés y en francés. Los nombres de opciones y de campos se citan aquí en inglés, tal como aparecen.

---

## Características

- **16 interruptores de relé** expuestos como entidades `switch` individuales
- **Detección automática** de los USR-R16 en la red local (difusión UDP + escaneo TCP)
- Conexión **local push** por TCP — sin dependencia de la nube
- **Reconexión** automática si se pierde la conexión
- Mecanismo de **keep-alive** para mantener el enlace TCP
- Configuración desde la interfaz, mediante el **flujo de configuración** de Home Assistant
- Compatible con HACS

---

## Requisitos

| Requisito | Versión |
|---|---|
| Home Assistant | ≥ 2022.7.5 |

---

## Instalación

### Mediante HACS (recomendado)

1. Abra **HACS** en su Home Assistant.
2. Vaya a **Integrations** → pulse el menú de tres puntos → **Custom repositories**.
3. Añada `https://github.com/Elwinmage/ha-usr-r16-component` como **Integration**.
4. Busque **USR-R16** y pulse **Download**.
5. Reinicie Home Assistant.

---

## Configuración

1. Vaya a **Configuración → Dispositivos y servicios → Añadir integración**.
2. Busque **USR r16**.
3. Elija un método de configuración:

### Detección automática (recomendado)

Seleccione **Auto-discover** para dejar que la integración escanee su red local automáticamente.

La integración usa dos métodos complementarios:

- **Difusión UDP** (puerto 1901) — envía el paquete de descubrimiento propietario de USR; los dispositivos responden con su IP y su nombre. Rápida (~3 s), pero algunos conmutadores gestionables o routers pueden bloquearla.
- **Escaneo de puertos TCP** (puerto 8899) — sondea en paralelo cada equipo de su subred como alternativa, por si la difusión UDP está filtrada.

Cuando termina el escaneo, se muestra la lista de dispositivos detectados. Los dispositivos **ya configurados** aparecen en la lista, pero marcados como tales, y no pueden volver a seleccionarse. Seleccione el dispositivo que quiere añadir, confirme la contraseña y pulse **Enviar**.

Si no se encuentra ningún dispositivo nuevo, el flujo pasa automáticamente a la introducción manual.

### Manual

Seleccione **Manual** para introducir directamente los datos de conexión:

| Campo | Descripción | Por defecto |
|---|---|---|
| **Host** | Dirección IP del USR-R16 | *(obligatorio)* |
| **Port** | Puerto TCP del dispositivo | `8899` |
| **Password** | Contraseña del dispositivo | `admin` |

Pulse **Enviar**. Home Assistant intentará conectarse y validar las credenciales.

Una vez añadido, se crean automáticamente **16 entidades switch**, llamadas de `usr_r16_1` a `usr_r16_16`, que corresponden a los 16 canales de relé.

---

## Dispositivo

El **USR-R16** es un controlador de 16 relés que se comunica por TCP. Se usa habitualmente en instalaciones domóticas para controlar luces, bombas u otros equipos.

- **Protocolo**: TCP (local push)
- **Puerto por defecto**: 8899
- **Contraseña por defecto**: `admin`
- **Canales**: 16 relés controlables de forma independiente

---

## Entidades

Cada canal de relé se expone como una entidad `switch` que admite las siguientes acciones:

| Acción | Descripción |
|---|---|
| `turn_on` | Cierra el relé (ON) |
| `turn_off` | Abre el relé (OFF) |
| `toggle` | Invierte el estado del relé |

La disponibilidad se sigue en tiempo real: las entidades pasan a **no disponibles** si cae la conexión TCP, y se recuperan automáticamente al reconectar.

---

## Detalles técnicos

- **Tipo de conexión**: local push (basado en eventos, sin sondeo)
- **Descubrimiento — puerto de difusión UDP**: 1901
- **Descubrimiento — puerto del escaneo TCP**: 8899
- **Intervalo de reconexión**: 10 segundos
- **Intervalo de keep-alive**: 3 segundos
- **Tiempo de espera de conexión**: 10 segundos
- **Importación YAML**: las entradas antiguas de `configuration.yaml` se migran automáticamente a entradas de configuración

---

## Solución de problemas

**No se encuentra ningún dispositivo en la detección automática**
- Compruebe que el USR-R16 está encendido y conectado a la misma red que Home Assistant.
- Si su red usa VLAN o un conmutador gestionable, la difusión UDP puede estar bloqueada — use la entrada **Manual** e introduzca directamente la dirección IP.
- Pruebe a aumentar el tiempo de espera del escaneo si su red es lenta.

**No se puede conectar**
- Verifique la dirección IP y el puerto de su USR-R16.
- Asegúrese de que el dispositivo es accesible desde el equipo de Home Assistant (pruebe `ping` o `telnet <host> 8899`).
- Compruebe que la contraseña es correcta (por defecto: `admin`).

**Dispositivo ya configurado**
- Cada combinación host/puerto solo puede añadirse una vez. Si el dispositivo aparece atenuado en la lista de detección, ya está configurado. Elimine la entrada existente antes de volver a añadirlo.

**Entidades no disponibles tras un reinicio**
- La integración se reconecta automáticamente. Espere unos segundos; si el problema persiste, compruebe la conectividad de red con el dispositivo.

---

## Enlaces

- **Repositorio**: [github.com/Elwinmage/ha-usr-r16-component](https://github.com/Elwinmage/ha-usr-r16-component)
- **Seguimiento de incidencias**: [github.com/Elwinmage/ha-usr-r16-component/issues](https://github.com/Elwinmage/ha-usr-r16-component/issues)
- **Fork original**: [github.com/blindlight86/HA_USR-R16](https://github.com/blindlight86/HA_USR-R16)

---

## Licencia

Este proyecto se distribuye bajo la [licencia MIT](../../LICENSE).

[buymecoffee]: https://paypal.me/Elwinmage
[buymecoffeebadge]: https://img.shields.io/badge/buy%20me%20a%20coffee-donate-yellow.svg?style=flat-square
