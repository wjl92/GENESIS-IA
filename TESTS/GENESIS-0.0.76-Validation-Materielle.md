# Validation physique — GENESIS 0.0.76 G076-R1
SSD dédié, sauvegardé, déjà initialisé. Ne pas formater.
1. USB : EFI/, TESTS.GTS, FATLAB.IMG (identique à la 0.0.74). VERSION : 0.0.76 G076-R1.
2. ALT+C, TASK RUN 10 : 368 diagnostics, noter tous les compteurs.
3. PIN HELP et PIN STATUS. PIN SET, saisir 000000 si initial, nouveau PIN de six chiffres choisi, confirmation.
4. PIN SET : ancien 000000 (si premier usage), nouveau PIN choisi, répéter, puis saisir le code de confirmation SSD affiché. Vérifier PIN STATUS = SSD PERSISTANT. Verrouiller/déverrouiller deux fois, REBOOT, vérifier PIN STATUS et utiliser le même PIN. Tester PIN CHANGE avec l’ancien PIN, remplacer, confirmer, redémarrer et vérifier le nouveau. Ne pas modifier GENPIN.TXT manuellement ni démarrer une version ancienne pour valider.
5. Super gauche ; menu, ESC. Super droite ; menu, ESC. CTRL+ALT+Suppr dédiée puis CTRL+ALT+Suppr pavé numérique ; menu. Tester verrou et absence de contournement ALT+C/ALT+E/Super/ESC. Ne pas épuiser trois essais sauf test volontaire.
6. ALT+E, GENESISDATA, relire les fichiers précédents ; nouveau TXT et code selon 0.0.74. Aucun formatage.
7. Si écriture incertaine : STOP, pas de nouvel essai ni formatage ; inspection hors ligne. Les résultats hôte ne constituent pas une validation Lenovo.
