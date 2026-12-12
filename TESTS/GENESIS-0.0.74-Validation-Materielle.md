# Validation physique — GENESIS 0.0.74 G074-R1
Prérequis : SSD de test dédié, sauvegardé, déjà initialisé ; ne pas formater.
1. Mettre à jour la clé : EFI/, TESTS.GTS, FATLAB.IMG (conserver la copie existante si identique). Démarrer, VERSION : 0.0.74 G074-R1.
2. ALT+C, TASK RUN 10 : 356 diagnostics, noter les compteurs. Aucun WRITE physique ; alertes fixtures absentes possibles.
3. ALT+E, GENESISDATA, ouvrir le dossier déjà créé. N, nom FIC (choisir un nom encore absent), Entrée : FIC.TXT ; texte BONJOUR1, Entrée. Vérifier l'apparition du code 9 chiffres, confirmer, relire le fichier. Si aucun code, photographier le message exact et NE PAS insister.
4. E sur FIC.TXT, Ctrl+A, saisir GENESIS, Entrée, vérifier code, confirmer, relire. Redémarrer, relire le nouveau texte ET GENWRITE.TXT (BONJOUR1 historique). Si écriture incertaine après confirmation : STOP, inspecter hors ligne.
5. Console : saisir VERSIONX, gauche puis Suppr, Entrée : VERSION. Vérifier Home/End, Insert, Retour arrière, Ctrl+A. PARTITION HELP puis PARTITIONS HELP.
6. CTRL+ALT+SUPPR, vérifier le menu. Verrouiller avec un PIN temporaire de six chiffres saisi deux fois. Vérifier que ALT+C/ALT+E ne déverrouillent pas ; saisir le PIN correct + Entrée.
7. CTRL+ALT+SUPPR, redémarrage, confirmer. Extinction : choix via UEFI, redémarrer, sélectionner la console UEFI et SHUTDOWN. Pas d'extinction native.
