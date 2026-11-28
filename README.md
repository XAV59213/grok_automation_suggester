# 🌌 Grok : Générateur de suggestions, scripts, scènes et automatisation

![Logo](https://raw.githubusercontent.com/XAV59213/grok_automation_suggester/main/images/Grok-Logo-Text-512x256.png)

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://hacs.xyz) [![Release](https://img.shields.io/github/v/release/XAV59213/grok_automation_suggester?label=release)](https://github.com/XAV59213/grok_automation_suggester/releases/latest) [![Hassfest](https://img.shields.io/github/actions/workflow/status/XAV59213/grok_automation_suggester/hassfest.yml?branch=main&label=Hassfest&logo=github)](https://github.com/XAV59213/grok_automation_suggester/actions/workflows/hassfest.yml) [![HACS validation](https://img.shields.io/github/actions/workflow/status/XAV59213/grok_automation_suggester/validate-hacs.yaml?branch=main&label=HACS%20validation&logo=github)](https://github.com/XAV59213/grok_automation_suggester/actions/workflows/validate-hacs.yaml) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![Downloads](https://img.shields.io/github/downloads/XAV59213/grok_automation_suggester/total.svg?label=Downloads)](https://github.com/XAV59213/grok_automation_suggester/releases) [![Version](https://img.shields.io/github/v/release/XAV59213/grok_automation_suggester?label=VERSION&color=blue)](https://github.com/XAV59213/grok_automation_suggester/releases/latest) [![Home Assistant](https://img.shields.io/badge/HOME%20ASSISTANT-%3E%3D2024.6.0-41BDF5.svg)](https://www.home-assistant.io) [![GitHub Stars](https://img.shields.io/github/stars/XAV59213/grok_automation_suggester?style=social)](https://github.com/XAV59213/grok_automation_suggester/stargazers)

[![Discuter sur Forum Domotique](docs/badges/forum-domotique-badge-40.svg)](https://forumdomotique.com/forums/topic/192-%F0%9F%A7%A0-grok-automation-suggester-des-id%C3%A9es-dautomatisations-ia-directement-dans-home-assistant/)

[![Buy Me A Coffee](https://img.buymeacoffee.com/button-api/?text=xav59213&emoji=&slug=xav59213&button_colour=5F7FFF&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/xav59213)

## Via HACS (recommandé)

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=XAV59213&repository=grok_automation_suggester&category=integration)

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=grok_automation_suggester)


---

## 🚀 Présentation

**Grok Automation Suggester** est une intégration Home Assistant propulsée par l’IA **Grok** de **xAI**, conçue pour générer automatiquement des suggestions d’automatisations **intelligentes** et **fun**. Inspirée par *Le Guide du voyageur galactique* et *JARVIS*, elle transforme votre maison connectée en vaisseau spatial intelligent 🛸.

---

## ✨ Fonctionnalités

- 🤖 **Suggestions IA** : Génère des automations en fonction de vos entités, zones et appareils.
- 🌌 **Style Grok** : Prompts humoristiques et vibe intergalactique.
- 🔔 **Notifications persistantes** dans Home Assistant.
- 📊 **Capteurs intégrés** :  
  - `sensor.grok_automation_suggestions`  
  - `sensor.grok_automation_status`
- ⚙️ **Configuration simple** via l’UI de Home Assistant.
- 💬 **Prompt personnalisé** pour guider les suggestions.

---

## 🛠️ Installation

### 📦 Via HACS

1. Ajoutez ce dépôt comme **Custom Repository** :  
   `https://github.com/XAV59213/grok_automation_suggester`
2. Recherchez **Grok Automation Suggester** et installez.
3. Redémarrez Home Assistant.

### 📁 Manuelle

1. Copiez le dossier `custom_components/grok_automation_suggester/` dans votre répertoire `custom_components/`.
2. Redémarrez Home Assistant.

---

## ⚙️ Configuration

1. Allez dans **Paramètres > Appareils & Services > Ajouter une intégration**.
2. Sélectionnez **Grok Automation Suggester**.
3. Entrez votre **clé API Grok** (à obtenir sur [https://console.x.ai](https://console.x.ai)).
4. Configurez les options : modèle, nombre max de tokens, etc.

---

## 🚧 Utilisation

### 🔧 Service : `grok_automation_suggester.generate_suggestions`

- `all_entities` *(bool)* : Analyse toutes les entités ou seulement les nouvelles.
- `custom_prompt` *(string, optionnel)* : Exemple — *"Crée des automatisations pour économiser l’énergie"*.

### 🧠 Automatisation d'exemple

Fichier : `grok_new_entity_automation.yaml`  
> Déclenche une suggestion quand une nouvelle entité est détectée.

### 🛰️ Capteurs disponibles

- `sensor.grok_automation_suggestions` : Contenu des suggestions.
- `sensor.grok_automation_status` : État de connexion à l’API Grok.

---

## 🔑 Obtenir une clé API

Inscrivez-vous sur [https://console.x.ai](https://console.x.ai) pour obtenir une clé d’API gratuite (ou premium).

---

## 🧪 Exemple de suggestion

> *Yo, j’ai scanné ton salon et trouvé `light.living_room_lamp` et `sensor.motion_living_room`... Voici une idée pour rendre ton salon plus cool :*

```yaml
- id: living_room_motion_light
  alias: Allumer la lampe du salon sur détection de mouvement
  description: Active la lampe quand quelqu’un entre dans le salon, mais seulement le soir.
  trigger:
    - platform: state
      entity_id: sensor.motion_living_room
      to: "on"
  condition:
    - condition: sun
      after: sunset
  action:
    - service: light.turn_on
      target:
        entity_id: light.living_room_lamp
      data:
        brightness_pct: 80
```
    Prêt à transformer ton salon en cockpit spatial ? 🚀

🤝 Contribuer

    Forkez le dépôt : https://github.com/XAV59213/grok_automation_suggester

    Apportez vos modifications.

    Soumettez une Pull Request.

    Signalez bugs & idées via les Issues.

Pour tester localement, placez le code dans custom_components/grok_automation_suggester/ puis redémarrez Home Assistant.

## 🌐 Plus de contenus

Guides, tests produits et actualités Home Assistant sur ma vitrine : [Forum Domotique – vitrine de XAV59213](https://xav59213.github.io/forumdomotique/)

Fiche de l'intégration sur la vitrine : [Grok Automation Suggester](https://xav59213.github.io/forumdomotique/sujets/192-grok-automation-suggester-des-idees-dautomatisations-ia-directement-dans-home-as/messages.html)

🙏 Remerciements

    Basé sur le projet original ai_automation_suggester

    Propulsé par xAI

    À vos automatisations, et que la force intergalactique soit avec vous ! 😎
