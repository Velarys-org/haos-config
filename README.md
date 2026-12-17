# Velarys - configuration Home Assistant

Blueprints Home Assistant utilisés par [Velarys](https://velarys.fr) dans ses installations.
Un blueprint porte la logique ; les réglages (heures, exclusions, destinataires) restent propres à chaque installation.

## Blueprints

### Mises à jour automatiques

[![Importer le blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FVelarys-org%2Fhaos-config%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fvelarys%2Fmises_a_jour_auto.yaml)

`blueprints/automation/velarys/mises_a_jour_auto.yaml`. Installe chaque nuit les mises à jour disponibles, dans cet ordre :

1. Marketplace et appareils (tout ce qui n'est pas une app) ;
2. apps, avec une sauvegarde avant chacune ;
3. OS puis Core, quand plus aucune automatisation ni aucun script ne tourne. Les versions `.0` du Core sont sautées. Si le Marketplace demande un redémarrage et que le Core n'a pas bougé, Home Assistant redémarre.

Les notifications séparent ce qui est installé de ce qui ne l'est pas. Un **contrôle du matin** (7 h par défaut) liste ce qui était disponible avant le passage et n'est toujours pas installé, quelle qu'en soit la cause (échec, passage interrompu, Home Assistant éteint).

Réglages : heure du passage et du contrôle, mises à jour et intégrations exclues (par exemple `zha`), sauvegarde, destinataires `notify.*`, et un interrupteur (`input_boolean`) « redémarrage requis » à créer avant pour le redémarrage du Marketplace.

Home Assistant 2024.10 ou plus récent. Testé sur Home Assistant OS avec HA 2026.12.

### Piles faibles

[![Importer le blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FVelarys-org%2Fhaos-config%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fvelarys%2Fpiles_faibles.yaml)

`blueprints/automation/velarys/piles_faibles.yaml`. Surveille toutes les piles de la maison, sans les déclarer une par une : chaque capteur de batterie (en pourcentage ou en simple signal « pile faible ») est pris en compte, y compris ceux ajoutés plus tard. Chaque jour à l'heure choisie :

- les piles **critiques** sont signalées tous les jours, jusqu'au changement ;
- les piles **faibles** et les capteurs à pile **injoignables** (souvent une pile morte) sont regroupés dans un récapitulatif, les jours choisis seulement.

Un seul message par passage, rien quand tout va bien. La notification persistante dans Home Assistant disparaît d'elle-même quand plus rien n'est à signaler.

Réglages : heure, jours du récapitulatif, seuils (30 % et 10 % par défaut), délai avant de signaler un capteur injoignable, intégrations et capteurs exclus (`mobile_app` par défaut), destinataires `notify.*`.

### Nouvel appareil détecté

[![Importer le blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FVelarys-org%2Fhaos-config%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fvelarys%2Fnouvel_appareil.yaml)

`blueprints/automation/velarys/nouvel_appareil.yaml`. Prévient dès qu'un nouvel appareil apparaît : par défaut tout nouveau traceur (`device_tracker`), c'est-à-dire un téléphone, un ordinateur ou un objet qui rejoint le réseau ou passe à portée en Bluetooth. Utile pour repérer un appareil inconnu sur le Wi-Fi. Le message donne la source (réseau, Bluetooth...) et, quand l'intégration les fournit, l'adresse IP, l'adresse MAC et le nom d'hôte.

Il faut une intégration qui découvre les appareils : Nmap Tracker, celle de la box ou du routeur (UniFi, Fritz!Box...), ou iBeacon. En option, l'entité est activée si l'intégration l'a créée désactivée (cas de Nmap Tracker), ce qui demande l'intégration [Spook](https://spook.boo).

Réglages : types d'entités surveillés, intégrations ignorées, destinataires `notify.*`, notification persistante.

Les deux blueprints : Home Assistant 2024.10 ou plus récent, testés avec HA 2026.12.

## Installation à la main

Copier le fichier dans `/config/blueprints/automation/velarys/`, puis créer l'automatisation depuis Paramètres > Automatisations et scènes > Blueprints.
