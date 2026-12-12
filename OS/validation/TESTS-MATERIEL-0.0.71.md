# Validation GENESIS 0.0.71 — G071-R1
Date : 12 décembre 2026. Support : Lenovo Neo 50q / i5-13420H. Tous les résultats matériels de 0.0.71 sont à renseigner.

## A. Régression (non destructive)
- Démarrage UEFI ; écran 0.0.71 ; ALT+C AZERTY ; VERSION G071-R1.
- TASK RUN 10 : 317 diagnostics ; décompte lisible (001/317 à 317/317) ; zéro échec attendu dans un environnement conforme.
- Relever OK / ALERTE / ECHEC / IGNORE ; ne pas transformer les fixtures absentes en succès.
- ESC puis TEST SSDCREATE : 15/15 OK attendus ; ne touche pas le SSD.
- ESC ; TASK RUN 7 teste la partition FS 2 en lecture seule (fixtures facultatives).

## B. Première écriture réelle — uniquement SSD de test dédié et sauvegardé
Ne pas tester sur un SSD Windows ou contenant des données utiles. Ne jamais formater pour forcer le test.
1. NVME INIT ; FS SCAN ; FS LIST ; confirmer la partition FS 2, GENESISDATA.
2. FS UNMOUNT si nécessaire. FS MOUNT 2.
3. FS CREATEPLAN BONJOUR ; écran d'attente, examen intégral des deux FAT. Plan attendu : nom du fichier, numéro de série, code de confirmation, ECRITURES 0.
4. Vérifier l'identité affichée. Saisir immédiatement FS CREATE suivi du code affiché (9 chiffres). Ne pas couper l'alimentation. L'opération écrit réellement sur le SSD.
5. Attendre le résultat. Attendu : GENWRITE.TXT CREE | FLUSH / RELECTURE OK | ECRITURES 73 | OCTETS 7.
6. FS CAT /GENWRITE.TXT (BONJOUR) ; FS STAT /GENWRITE.TXT (7 octets) ; FS VERIFY /GENWRITE.TXT (1 cluster).
7. FS UNMOUNT ; REBOOT. ALT+C ; NVME INIT ; FS SCAN ; FS MOUNT 2 ; FS CAT /GENWRITE.TXT. Attendu : BONJOUR.
8. FS CREATEPLAN AUTRE : refus attendu (fichier déjà créé). Ne pas confirmer ni formater.

Si refus : relever le message et ne pas contourner. Exigence : GENESISDATA initiale issue du formateur natif, sans aucun fichier tiers. Si arrêt incertain, aucune répétition, inspection hors ligne et restauration éventuellement. Les tables FAT sont mises à jour sans journal transactionnel : une coupure peut laisser une FAT sale ou incohérente.

## Retour à transmettre
- Démarrage / version / clavier :
- TASK RUN 10 : OK ___ | ALERTE ___ | ECHEC ___ | IGNORE ___
- Compteur 001/317 → 317/317 :
- TEST SSDCREATE : ___ / 15
- FS CREATEPLAN : ___ (ne pas transmettre les données privées)
- FS CREATE : ___
- FS CAT / STAT / VERIFY :
- Relecture après redémarrage :
- Refus de deuxième création :
