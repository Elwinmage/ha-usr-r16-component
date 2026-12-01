# USR-R16 para o Home Assistant 🔌
> <a href="https://elwinmage.github.io/elwintech/pt/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> Faz parte do [**ElwinTech**](https://elwinmage.github.io/elwintech/pt/) — toda a casa no Home Assistant, com a sua vista 3D animada: edifício, água, aquário, manutenção e infraestrutura.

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

**Idiomas disponíveis:**
[<img src="https://flagcdn.com/48x36/fr.png" width="24" height="18" alt="Français" />](../fr/README.fr.md)
[<img src="https://flagcdn.com/48x36/gb.png" width="24" height="18" alt="English" />](../../README.md)
[<img src="https://flagcdn.com/48x36/es.png" width="24" height="18" alt="Español" />](../es/README.es.md)
[<img src="https://flagcdn.com/48x36/de.png" width="24" height="18" alt="Deutsch" />](../de/README.de.md)
[<img src="https://flagcdn.com/48x36/pl.png" width="24" height="18" alt="Polski" />](../pl/README.pl.md)
[<img src="https://flagcdn.com/48x36/pt.png" width="24" height="18" alt="Português" />](README.pt.md)
[<img src="https://flagcdn.com/48x36/it.png" width="24" height="18" alt="Italiano" />](../it/README.it.md)
[<img src="https://flagcdn.com/48x36/nl.png" width="24" height="18" alt="Nederlands" />](../nl/README.nl.md)

---

Uma integração personalizada do Home Assistant para o **USR-R16** — uma placa de relés TCP de 16 canais fabricada pela [USR IOT](https://www.usr.cn/).

É um fork de [blindlight86/HA_USR-R16](https://github.com/blindlight86/HA_USR-R16), reescrito como uma verdadeira integração baseada em entradas de configuração, compatível com as versões modernas do Home Assistant.

> A interface da integração existe em inglês e em francês. Os nomes das opções e dos campos são citados aqui em inglês, tal como aparecem.

---

## Funcionalidades

- **16 interruptores de relé** expostos como entidades `switch` individuais
- **Deteção automática** dos USR-R16 na rede local (difusão UDP + varrimento TCP)
- Ligação **local push** por TCP — sem dependência da cloud
- **Religação** automática em caso de perda de ligação
- Mecanismo de **keep-alive** para manter a ligação TCP
- Configuração pela interface, através do **fluxo de configuração** do Home Assistant
- Compatível com HACS

---

## Requisitos

| Requisito | Versão |
|---|---|
| Home Assistant | ≥ 2022.7.5 |

---

## Instalação

### Via HACS (recomendado)

1. Abra o **HACS** no seu Home Assistant.
2. Vá a **Integrations** → clique no menu de três pontos → **Custom repositories**.
3. Adicione `https://github.com/Elwinmage/ha-usr-r16-component` como **Integration**.
4. Procure **USR-R16** e clique em **Download**.
5. Reinicie o Home Assistant.

---

## Configuração

1. Vá a **Configuração → Dispositivos & serviços → Adicionar integração**.
2. Procure **USR r16**.
3. Escolha um método de configuração:

### Deteção automática (recomendado)

Selecione **Auto-discover** para deixar a integração analisar automaticamente a sua rede local.

A integração usa dois métodos complementares:

- **Difusão UDP** (porta 1901) — envia o pacote de descoberta proprietário da USR; os dispositivos respondem com o seu IP e o seu nome. Rápida (~3 s), mas pode ser bloqueada por alguns switches geridos ou routers.
- **Varrimento de portas TCP** (porta 8899) — sonda em paralelo cada máquina da sua sub-rede como alternativa, caso a difusão UDP esteja filtrada.

Terminado o varrimento, é mostrada a lista dos dispositivos detetados. Os dispositivos **já configurados** aparecem na lista, mas assinalados como tal, e não podem ser selecionados de novo. Selecione o dispositivo que quer adicionar, confirme a palavra-passe e clique em **Submeter**.

Se não for encontrado nenhum dispositivo novo, o fluxo passa automaticamente para a introdução manual.

### Manual

Selecione **Manual** para introduzir diretamente os dados de ligação:

| Campo | Descrição | Predefinição |
|---|---|---|
| **Host** | Endereço IP do USR-R16 | *(obrigatório)* |
| **Port** | Porta TCP do dispositivo | `8899` |
| **Password** | Palavra-passe do dispositivo | `admin` |

Clique em **Submeter**. O Home Assistant tenta ligar-se e validar as credenciais.

Depois de adicionado, são criadas automaticamente **16 entidades switch**, com nomes de `usr_r16_1` a `usr_r16_16`, correspondentes aos 16 canais de relé.

---

## Dispositivo

O **USR-R16** é um controlador de 16 relés que comunica por TCP. É habitualmente usado em instalações de domótica para comandar luzes, bombas ou outros equipamentos.

- **Protocolo**: TCP (local push)
- **Porta predefinida**: 8899
- **Palavra-passe predefinida**: `admin`
- **Canais**: 16 relés comandáveis de forma independente

---

## Entidades

Cada canal de relé é exposto como uma entidade `switch` que suporta as seguintes ações:

| Ação | Descrição |
|---|---|
| `turn_on` | Fecha o relé (ON) |
| `turn_off` | Abre o relé (OFF) |
| `toggle` | Inverte o estado do relé |

A disponibilidade é acompanhada em tempo real: as entidades ficam **indisponíveis** se a ligação TCP cair, e recuperam automaticamente quando a ligação é restabelecida.

---

## Detalhes técnicos

- **Tipo de ligação**: local push (orientado a eventos, sem polling)
- **Descoberta — porta da difusão UDP**: 1901
- **Descoberta — porta do varrimento TCP**: 8899
- **Intervalo de religação**: 10 segundos
- **Intervalo de keep-alive**: 3 segundos
- **Tempo-limite de ligação**: 10 segundos
- **Importação YAML**: as entradas antigas de `configuration.yaml` são migradas automaticamente para entradas de configuração

---

## Resolução de problemas

**Nenhum dispositivo encontrado na deteção automática**
- Confirme que o USR-R16 está ligado à corrente e à mesma rede que o Home Assistant.
- Se a sua rede usar VLAN ou um switch gerido, a difusão UDP pode estar bloqueada — use a entrada **Manual** e introduza diretamente o endereço IP.
- Experimente aumentar o tempo-limite do varrimento se a sua rede for lenta.

**Não é possível ligar**
- Verifique o endereço IP e a porta do seu USR-R16.
- Certifique-se de que o dispositivo é alcançável a partir da máquina do Home Assistant (experimente `ping` ou `telnet <host> 8899`).
- Verifique se a palavra-passe está correta (predefinição: `admin`).

**Dispositivo já configurado**
- Cada combinação host/porta só pode ser adicionada uma vez. Se o dispositivo aparecer a cinzento na lista de deteção, já está configurado. Remova a entrada existente antes de o adicionar de novo.

**Entidades indisponíveis após um reinício**
- A integração volta a ligar-se automaticamente. Aguarde alguns segundos; se o problema persistir, verifique a conectividade de rede com o dispositivo.

---

## Ligações

- **Repositório**: [github.com/Elwinmage/ha-usr-r16-component](https://github.com/Elwinmage/ha-usr-r16-component)
- **Registo de problemas**: [github.com/Elwinmage/ha-usr-r16-component/issues](https://github.com/Elwinmage/ha-usr-r16-component/issues)
- **Fork original**: [github.com/blindlight86/HA_USR-R16](https://github.com/blindlight86/HA_USR-R16)

---

## Licença

Este projeto é distribuído sob a [licença MIT](../../LICENSE).

[buymecoffee]: https://paypal.me/Elwinmage
[buymecoffeebadge]: https://img.shields.io/badge/buy%20me%20a%20coffee-donate-yellow.svg?style=flat-square
