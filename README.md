# Voiture électrique : charge en heures creuses

Blueprint Home Assistant. *Charge your EV during off-peak hours only.*

- Lance la charge au début des heures creuses et l'arrête à la fin
- Coupe une charge démarrée en heures pleines (sauf batterie faible ou charge forcée)
- Lance la charge si la voiture est branchée pendant les heures creuses
- Notification facultative

> **Version non testée** dans cette forme de blueprint : la logique vient d'automatisations utilisées à la maison. Retours bienvenus.

## Installation

[![Importer le blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fsebninja31%2Fcharge-heures-creuses%2Fblob%2Fmain%2Fcharge_heures_creuses.yaml)

Ou copier `charge_heures_creuses.yaml` dans `/config/blueprints/automation/`.

## Ce qu'il faut

Un capteur « en charge », un capteur « branchée », le niveau de batterie, et de quoi démarrer et arrêter la charge (bouton, prise ou borne).

Exemple de notification :

```yaml
action: notify.mobile_app_mon_telephone
data:
  title: Charge voiture
  message: "{{ message }}"
```

## Licence

MIT
