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

Réglages : heure, mises à jour et intégrations exclues (par exemple `zha`), sauvegarde, destinataires `notify.*`, et un interrupteur (`input_boolean`) « redémarrage requis » à créer avant pour le redémarrage du Marketplace.

Home Assistant 2024.10 ou plus récent. Testé sur Home Assistant OS avec HA 2026.12.

## Installation à la main

Copier le fichier dans `/config/blueprints/automation/velarys/`, puis créer l'automatisation depuis Paramètres > Automatisations et scènes > Blueprints.
