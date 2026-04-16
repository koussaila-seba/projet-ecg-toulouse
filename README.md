# Projet Capteur ECG

Conception d'une carte électronique pour l'acquisition, l'amplification 
et le filtrage de signaux cardiaques, réalisée dans le cadre de la 
Licence 2 EEA à l'Université Toulouse III – Paul Sabatier (2024-2025).

## Objectifs
- Capter un signal ECG via des électrodes
- Amplifier le signal avec un amplificateur d'instrumentation
- Filtrer le bruit secteur 50 Hz et les hautes fréquences
- Valider la chaîne complète sur oscilloscope

## Architecture
- **Amplificateur d'instrumentation** : AD620 (gain ajustable)
- **Réjecteur 50 Hz** : filtre coupe-bande actif
- **Filtre passe-bas** : topologie Sallen-Key (fc ≈ 100 Hz)
- **Amplificateur de sortie** : non-inverseur

## Outils utilisés
- Simulation : LTspice
- Conception PCB : KiCad
- Validation : oscilloscope, multimètre

## Contenu du dépôt
- `/simulation` — fichiers LTspice (.asc)
- `/pcb` — projet KiCad (schéma + routage)
- `/docs` — compte-rendu PDF, schéma bloc
- `/photos` — photos du PCB assemblé et mesures oscilloscope

## Résultats
Signal ECG clair obtenu après filtrage, avec rejet efficace du 50 Hz.
Voir `/docs/compte-rendu.pdf` pour l'analyse complète.

## Auteur
Koussaila SEBA — L3 EEA, Université Claude Bernard Lyon 1  
[LinkedIn](https://linkedin.com/in/koussaila-seba)
